# Catalog and e-commerce SEO

SEO rules that apply only when the site is a product catalog: an online shop, a marketplace, a
price aggregator or a classifieds site. In a catalog, most SEO defects trace back to data:
duplicate product cards, other products inside a card, names that differ between locales, junk
descriptions, a wrong price in the Title and the JSON-LD. Fix them in import and clustering, not
with thresholds on the storefront, or the next re-crawl brings them all back. Generic mechanics
(canonical, hreflang, robots, sitemap, soft-404, caching, JSON-LD escaping) are in
[technical-seo.md](technical-seo.md). Generating product descriptions is covered in
[ai-content-at-scale.md](ai-content-at-scale.md). Bulk data changes are covered in
[safe-rollout.md](safe-rollout.md).

## Contents
1. When this applies
2. Measure the catalog first
3. URLs and the category tree
4. Product page: Title, H1, name formula, JSON-LD
5. Prices and offers
6. Listings: facets, sorting, pagination, caching
7. Clustering and duplicates (aggregators, marketplaces)
8. Brands
9. Categories
10. Specs and filters
11. Source descriptions, junk and off-topic assortment
12. Guard metrics
13. Product page checklist

---

## 1. When this applies

| Site type | Sections that apply |
|---|---|
| Single-seller shop | 2–6, 8–13 (one offer per product; section 7 only if you import supplier feeds) |
| Marketplace (many sellers, one card per product) | all; section 7 decides whether sellers share one card |
| Price aggregator (offers scraped or fed from shops) | all; data quality (2, 7, 10, 11) is most of the work |
| Classifieds / used goods | 2–6, 9–12; treat condition as part of identity (§5 used items) |

Order of work that held up on a ~35k-product aggregator: quick technical wins → clustering →
names → specs → descriptions. An SEO audit usually describes symptoms; the cause is in the data.

## 2. Measure the catalog first

Run an SQL measurement of the whole catalog before planning any SEO work. A typical snapshot
(aggregator, ~27.5k cards):

| Defect | Count | How found |
|---|---|---|
| Locale names describe different models | 3 558 | `similarity(name_l1, name_l2) < 0.45` + product type check |
| 5+ offers in one card (over-clustering) | 4 847 | count offers per card |
| Exactly 25 offers (hit the clustering cap) | 1 110–1 216 | unnatural peak in the distribution |
| Size or price in the name | 1 121 | regex on the name tail |
| Wrong product type in the name ("Jacket …" on gloves) | 971 | name vs offer names |
| "Description" is a spec table or the shop's menu | 948 | markers "Leave a review", `{`, `function` |
| Off-topic assortment (cameras, drones, appliances) | 3 923 (14 %) | shop category paths |
| Non-Latin slugs | 28 202 of 28 703 | `slug ~ '[^a-z0-9-]'` |
| Duplicate slugs | 657 products on 241 URLs | `GROUP BY slug` |

- The measurement yields a **clean core** (safe for text generation) and a **repair queue**.
  On the project above, about half of the catalog was unfit for generated descriptions.
- The first hypothesis about the cause is often wrong. A "language bug" on 3 558 cards turned out
  to be 97 % over-clustering; a dry-run with sample output revealed it. **Dry-run with examples
  before any write.**
- Measure on a production export. A local copy missed the "price in the name" bug entirely.

## 3. URLs and the category tree

- **Product URL: `/{root-section}/{transliterated-name}-{id}`.** Keywords stay in the URL; the id
  gives uniqueness and stability across renames. Strip price and size from the name tail before
  transliterating; empty name → `p-{id}`. Look the product up by id; the section is for
  readability. Opened under a non-canonical section (after a tree change) → permanent redirect.
- **The import writes the Latin slug at creation**; otherwise every nightly re-crawl creates new
  products with non-Latin slugs.

Example (TypeScript):

```ts
export function productSlug(name: string, id: number): string {
  const base = slugifyLatin(stripNameNoise(name)).slice(0, 70).replace(/-+$/, '')
  return base ? `${base}-${id}` : `p-${id}`
}
export const isStableProductSlug = (slug: string, id: number) =>
  /^[a-z0-9-]+$/.test(slug) && slug.endsWith(`-${id}`)
```

- **Categories at the root** (`/jackets`, not `/c/jackets`), brands at `/brands/{slug}`. Category
  slugs must not collide with reserved ones (`brands`, `search`, `about`).
- **Settle slugs, the tree, names and clustering before indexing.** While the site is noindex,
  changing them is free (rebuild slugs from fixed names now); afterwards it costs thousands of
  301s and a ranking dip. A tree change
  after indexing = 301 from old URLs in middleware; plan for it from day one.
- Bulk reslug: batched `UPDATE … FROM (VALUES …)` in chunks of ~2000 rows with `--dry-run`. A
  row-by-row UPDATE over 27k rows hung and left a blocking `idle in transaction` session.
- **The whole catalog menu is in the server HTML** (hidden with `display:none` when closed). A
  client-rendered menu showed the crawler 9 root sections and none of the subcategories.
- Footer: all root sections. Subcategory tiles above the listing (on a leaf: its siblings).
  Breadcrumbs link every level except the current one; the brand in the specs links to the brand
  page.
- "Similar models" (same subcategory, price ±30 %) and "Other products by this brand" on the
  product page, streamed in `<Suspense>` so they don't delay it. Without them the crawler struggled
  to reach deep products.

## 4. Product page: Title, H1, name formula, JSON-LD

**Name formula (H1 and Title base): product type from a dictionary + brand + model in Latin
script.** One model string for all locales, chosen across all offers of the card, without size
and color; versions stay (`E2206`, `Evo`, `II`). For parts: model + SKU from a single offer, words
via the translation dictionary. Details and numbers in §7.

Example for a uk/ru site (type word translated, Latin part byte-identical):
uk `Рукавички Brand X Model 200`, ru `Перчатки Brand X Model 200` (both "Gloves Brand X Model 200").

**Title templates** (pure functions with their own tests):
- Product: `{name} ➤ prices from $1 299 in 3 shops | Site`. Count only shops with a current price
  (§5). Used items get "(used)" in the Title. No current price → a separate template without a
  number.
- Brand: `{Brand} ➤ {Brand} {main section} prices in {country} shops`; top-3 sections of the brand
  in the Description.
- Use the locale's plural rules (`Intl.PluralRules`), not `n % 10`; thousands separator per locale.
- A unique product `meta description` (generated or written) beats the template. Use the template
  only for cards without one; a one-sentence template for all cards throws away unique texts.
- The product counter goes next to the H1, not inside it: it changes after every re-crawl.

**JSON-LD on the product page:**
- `Product` + `AggregateOffer` for multi-seller pages: `lowPrice`, `highPrice`, `priceCurrency`,
  **`offerCount` = number of shops, not number of offers or sizes**, a nested `Offer` per shop with
  `seller` and `availability`. Count only in-stock offers with a fresh price (§5). A single-seller
  shop uses one `Offer` with `price`.
- Absolute image URLs. `itemCondition: UsedCondition` for used items.
- `BreadcrumbList` on the product page and listings.
- **No `aggregateRating` or `Review` if ratings are computed by a formula** (e.g. price percentile
  in the category) rather than given by people: that violates Google's structured data policies.
  On the page, don't call such scores "expert ratings"; describe what they are.
- Escape the JSON (a scraped name containing `</script>` is stored XSS): see
  [technical-seo.md](technical-seo.md).
- Outbound "Buy" links to shops: `rel="nofollow sponsored noopener"`.

## 5. Prices and offers

The price goes into the Title, `lowPrice` and the snippet; a mistake in it shows in search results.

- **"From" price = minimum over offers that are in stock and have a price checked ≤ 30 days ago.**
  The same calculation feeds the Title, JSON-LD, sorting and the in-stock filter. No stock
  anywhere → show the last known price without "from" plus "Check price and availability". Don't
  hide out-of-stock cards.
- **Check date = the date of the shop's actual response**, not the import date. Otherwise stale
  prices looked fresh (110 155 offers on one project).
- **A crawler that finds 0 links must fail loudly.** One shop changed its engine: the sitemap
  became an index of 5 files, the parser read only the top one, and the shop silently went stale.
- **The visible price beats the shop's own JSON-LD.** One shop's markup had the price ×100. Parse
  the currency together with the price, convert at the central bank rate; unknown currency → empty
  price, never a guessed one.
- **Placeholder prices are null** (214 offers at exactly the same round number) and never count
  toward "from".
- No "drop offers more than 30 % below the median" filter on the storefront: it hides real
  discounts, and the median of a mixed card is wrong anyway. Remove foreign offers through
  clustering (§7).
- Title and page count shops the same way (a Title saying "in 2 shops" over a page listing 5 is a
  consistency problem).
- Show the shop's own product name in each price row; buyers and crawlers see what each offer is.
- **Used items are a separate card in a separate section**, with "(used)" in the Title and
  `UsedCondition`. A used item at $119 must not become the "from" price of the new one at $200.
  Take the used flag from the shop's text ("excellent condition", measurements). A price written
  in the name ("150 eur") is neither a used flag nor part of the model identity.
- **Price history:** daily snapshot (or the real crawl step); show a "price dynamics" block only
  after 30 days of data. If prices update every 3 days, don't write "daily" anywhere; say
  "regularly".

## 6. Listings: facets, sorting, pagination, caching

| Address | Behavior |
|---|---|
| Listing with filter parameters | `noindex, follow`, self-canonical (not a canonical to the clean path — never both, see technical-seo.md §7) |
| Listing with only a sort parameter | canonical to the clean path (same items, different order) |
| `/search` | `noindex, follow` |
| `?page=1` | 301 to the address without the parameter |
| `?page=N`, N greater than the page count | 404 |
| "Other" bucket products, products without a section | `noindex, follow` |
| Tracking parameters (`utm_*`, `gclid`, …) | see [technical-seo.md](technical-seo.md) |

- **Stable parameter order:** sort keys and CSV values (`brand=a,b` = `brand=b,a`). Different
  click orders must produce one URL and one cache entry.
- **Pagination canonical: agree it with the SEO team.** Google recommends a self-referencing
  canonical on each page. Some agencies ask for canonical to page 1 while pagination stays
  indexable, arguing that Google otherwise picks a pagination page as canonical and ranks it
  worse. Either is defensible; record the decision.
- Pages 2+: "– page N" in Title, Description and H1.
- The paginator shows the crawler every page (a ±3 window + first + last + "next"). A paginator
  truncated to 12 links hid products. The current page is `<span aria-current>`, not a link.
- Category texts only on page 1 without filters:
  `{page === 1 && !isFilteredListing(sp) && <CategoryText … />}`.
- Which filter combinations become indexable landing pages later is a decision for the SEO team,
  with its own clean URL, Title and text; not an accident of the facet UI.

**Caching filtered listings (Example (Next.js App Router)).** A page that reads `searchParams` is
always dynamic, so filtered listings lose ISR. Middleware normalizes the query and rewrites it
into an internal segment; the page decodes the segment instead of reading `searchParams`:

```ts
// listing-query.ts (no dependencies: imported into edge middleware)
export const isTrackingParam = (k: string) =>
  /^(utm_|_ga$|_gl$|gclid$|gbraid$|wbraid$|fbclid$|yclid$|msclkid$|srsltid$|ref$)/i.test(k)
export function listingQuery(params: URLSearchParams): string {
  const kept = new URLSearchParams()
  for (const [k, v] of params) if (v !== '' && k !== '_rsc' && !isTrackingParam(k)) kept.append(k, v)
  return sortedQuery(kept) // sorts keys and CSV values
}
// middleware: /jackets?brand=x&page=2 → rewrite /en/jackets/q/<base64url(query)>
// direct external access to …/q/… → 404; _rsc is carried over as ?_rsc=;
// skeleton loading.tsx lives only in q/[query]
```

- Client facet and sort components receive the query as a prop, not via `useSearchParams`
  (otherwise the route turns dynamic again).
- **Don't serve categories and products from one catch-all `[...slug]`.** The category branch read
  `searchParams`, Next failed with `DYNAMIC_SERVER_USAGE` and every category returned 500 in
  production (invisible locally on an empty DB). Split into route groups:
  `(listing)/[category]` and `(product)/[category]/[product]`.
- Verify: the same category with different filters and sort orders returns different HTML.

## 7. Clustering and duplicates (aggregators, marketplaces)

Cascade: GTIN → manufacturer code → brand + model signature (Jaccard), joined with union-find.
Rules learned from mistakes:

- **Product type is a ban on merging, not part of the signature.** A stop-list stripped sizes and
  colors from the signature and stripped type words with them: "Brand X 180 Lux Jersey" and
  "Brand X 180 Lux Pants" got the same signature `[180, lux]`. Fix: `productType(name)` separately,
  `typesConflict = !!a && !!b && a !== b`; an unknown type is compatible with anything (the rule
  only restricts). Mixed-type cards 806 → 240 → 0.
- **Union by code only within one brand.** Short internal shop codes collide: a lubricant card
  showed another brand's apparel photo. 519 over-clusters → 21.
- **Cut placeholder codes** (`0000`, one junk GTIN for a whole product line): they bypass the brand
  check.
- **Fuzzy branch: ≥ 2 shared significant tokens + a cluster size cap.** Without it 3 507 different
  products of one brand stuck together through the token "180". The cap itself breeds duplicates
  (whatever didn't fit into 25 became a second card); once types and generations are
  distinguished, remove the cap.
- **Generations matter.** Dropping single-letter tokens merged `Model 3` with `Model 3X` and
  `Model 200` with `Model 200 2`. Keep digits and "X" in the model.
- **Parts and accessories for a product are their own type** (bolts, buckles, liners, covers,
  replacement lenses). Otherwise a $300 product shows "from $4" (the price of a bolt).
- **Used is separate from new** (§5).
- **Check dictionaries for invisible characters.** A `\x08` instead of `\b` after editing a regex
  through a shell heredoc silently disabled a type rule for three months. Edit regexes in an
  editor.
- **A card stays with the model whose name it carries.** On rebuild, pick the successor cluster by
  name; otherwise 1 500 cards would have kept another model's name and description. When merging,
  keep the card that already has a finished description.
- **Test on the full dataset, not a sample.** A 3 428-offer blob was invisible on a 2 700-record
  sample. Rehearse on an isolated DB copy of production; the plan on production must match the
  rehearsal to the unit (see [safe-rollout.md](safe-rollout.md)).
- "One card = one model" doesn't fix "one shop per card" (73 % on that project); only more shops
  and SKU matching do. Don't promise it.

**Duplicates "one model, several cards"** (split by size or color): merge from a list reviewed by
a human (e.g. `dupes-for-review.tsv`). The rule was tightened twice: the first version would have
merged 26 different parts that shared a generic name like "O-ring Brand Y". Merge cards with
identical brand + type + model; send disputed ones (prices differ > 2×) for review. Put the merge
rule into import clustering too, or the re-crawl recreates the duplicates. Normalize look-alike
letters across scripts (Cyrillic `х` vs Latin `x` in `6x14`).

## 8. Brands

- **Country in the brand name** ("Brand X (Italy)", "Brand Y-UK", "Brand Z- USA") produced 165
  brands with ~110 duplicate pairs. A `merge-brands` script (plan-only by default) merged 113
  duplicates and moved 4 534 products. Keep the country in internal aliases; show the brand
  without it.
- Typos of a brand name are the same brand; map them in aliases.
- **"Universal" / "No brand" is not a brand.** Remove it and guard import against re-creating it
  (`isBrand()`).
- Brands without products: don't count them in "N brands" and don't serve their pages (404, out of
  the sitemap).
- One brand spelling across all templates (Title, H1, breadcrumbs, JSON-LD).
- Brand page: chips for the sections that contain its products (links to the section filtered by
  brand).

## 9. Categories

- **The tree lives in code** (e.g. `taxonomy.ts`) and is applied on every import as a separate
  phase (`categorize --dry --report`). Manually assigned categories carry a lock and survive the
  re-crawl.
- **Classifier order:** shop path segments right to left → aliases → the shop's "Type" spec → first
  words of the name. Off-niche goods go straight to "Other". The deepest matching node wins.
  Exact-match aliases alone put everything in the root (3 308 products in a root section, 3 in its
  subcategory).
- **Empty categories → 404 and out of the sitemap.** The "Other" bucket: no menu, no sitemap,
  products `noindex, follow`. A hidden section that answers "not found" with status 200 is a
  soft-404.
- **Minimum products per node: ≥ 30–50 real products**, otherwise hide it (404) and keep any
  written texts for later. A branch of 11 subcategories holding 88 products = thin pages. Don't
  build pages for products you don't stock.
- Audience attributes (gender, age) are filters, not categories.
- **The text brief depends on the tree.** A brief describing 63 categories against a tree with 29
  live nodes: expand the tree and re-categorize first, then roll out meta tags and texts.
- A category H1 from the SEO team may differ from the menu name; leave navigation alone. But the
  product names and the section use the same terms the SEO team chose.

## 10. Specs and filters

- **Specs freeze if import updates only prices.** On one project 4 697 cards carried values that
  no current offer had. Rebuild specs on every import; the card, the filters and the description
  generator all read the same data. Leave manually pinned values untouched.
- **Source priority:** shop specs → name → description text. Key parameters (from the SEO team's
  list) go first; normalize synonyms to one value (e.g. two spellings of the same construction
  type).
- **Safety-relevant values that conflict between sources** (certification, weight, protection
  class): don't show the row.
- Strip service attributes ("Price", "City", "Parameter"). A single "Size" value becomes "Sizes in
  shops: M, L, XL"; a meaningless value ("Color: Pattern") is removed.
- **Shop attributes lie** ("Product type: Gloves" on a pair of boots): check them against the
  offer names before trusting them. Descriptions that look machine-generated by the shop are not
  a source of facts.
- **Enrich before applying "fewer than 3 parameters" rules.** In one large category, enrichment
  raised cards with 3+ parameters from 1 274 to 1 968 of 2 872, filled weight 187 → 911 and parts
  compatibility 0 → 2 804. A "describe only with ≥ 3 specs" rule applied before enrichment would
  have removed text from ~58 % of that category: don't generate new texts below the threshold,
  but don't hide finished ones either.
- Long spec-derived lists (parts compatibility) go in `<details>`: the content stays in the HTML.

## 11. Source descriptions, junk and off-topic assortment

- **Scraping junk in descriptions** (CSS, the shop's keyword cloud, mega-menu, JS, ads) was found
  in ~6 300 cards; it gets indexed as your content. Clean on import AND on display; cut at the
  earliest junk marker. Validate after cleaning: `{`, `function`, `.class`, `@media`, repeated menu
  anchors.
- A cleanup module imported without a `main()` guard ran its write on import. Guard every script.
- **Off-topic assortment** from general-purpose shops (cameras, drones, vacuum cleaners) dilutes
  topical focus. Option A: cut those branches in the parser. Option B: keep them without menu,
  sitemap and index. Filter non-products out of the catalog: gift certificates, services, test
  entries.
- **Photos:** broken hotlinks hurt the page. Download photos to your own host, block-list
  unavailable hosts, fall back to another shop's photo in the same card, then a brand placeholder.
  A shop logo or a dead link from an old engine is not a product photo.
- **Generated descriptions use facts only** (specs, offers, brand), never the source text as
  truth: see [ai-content-at-scale.md](ai-content-at-scale.md).
- **Names: don't generate with an LLM** (slow, can invent a model) and **don't machine-translate**
  them during re-crawl. Machine translation turned brand and model names into dictionary words
  and stalled for 9.5 h on HTTP 429. Before the name formula (§4), on one project: Latin part
  differs between locales in 6 624 cards, other-locale letters in 2 807, size at the end in 2 644,
  missing second-locale name in 388. After: 0 / 48 / 0 / 0.
- Names pinned by hand (`lockedFields`) are left untouched by import.
- A bulk rename can push finished descriptions back into the generation queue (949 on one run).
  Use targeted modes (`--only-brand`) and always print "how many descriptions return to the
  queue" before applying.

## 12. Guard metrics

Count before and after every bulk run and every re-crawl; compare with the previous run:

- total cards; cards with 2+ and 3+ shops;
- cards with mixed product types (target 0); cards with exactly N offers where N is a cap
  (target ≈ 0);
- offers more than 30 % from the card median; cheap offers that set "from";
- identical names or URLs; empty names; cards without offers, section or name;
- Latin part of the name identical across locales; letters from the wrong alphabet in a locale
  (Example for a uk/ru site: Russian-only `ы э ё ъ` in a Ukrainian name);
- finished descriptions, and how many went back to the queue;
- control fingerprint of protected tables (ratings, manual edits): identical before and after.

## 13. Product page checklist

Generalized from an agency's product-card recommendations and how each was resolved.

| # | Check | How |
|---|---|---|
| 1 | One card = one model | fix clustering first (types, generations, size cap, parts, used), then merge duplicates (§7) |
| 2 | One name across locales | type from dictionary + brand + model in Latin; Latin part identical in every locale (§4) |
| 3 | Shop's product name in each price row | shown per offer; outliers removed by clustering, not by a median filter (§5) |
| 4 | Honest "from" price | in-stock offers, price ≤ 30 days old; same number in Title, JSON-LD, sort (§5) |
| 5 | Specs | rebuilt on every import, key specs first, filters use the same data (§10) |
| 6 | Descriptions from facts only | validator rejects numbers and sizes without a source; rewrite failures ([ai-content-at-scale.md](ai-content-at-scale.md)) |
| 7 | Price history | daily snapshot or real crawl step; block shown after 30 days of data (§5) |
| 8 | Variants | color filter in the card's price table next to sizes, not a separate category |
| 9 | Ratings | formula ratings are labelled as such and never marked up as `aggregateRating` (§4) |
| 10 | JSON-LD | `Product` + `AggregateOffer`, `offerCount` = shops, absolute images, `BreadcrumbList` (§4) |
| 11 | Internal links | breadcrumbs, brand link, similar models, other products by brand (§3) |
| 12 | Used items | own card, own section, "(used)" in Title, `UsedCondition` (§5) |

Verify on real URLs with curl and the response body, in every locale: Title, H1, canonical,
JSON-LD numbers against the visible price table.
