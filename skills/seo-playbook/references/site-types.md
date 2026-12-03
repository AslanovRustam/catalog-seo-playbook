# SEO by site type

Per site type — landing, services, local business, blog, SaaS, catalog — which pages exist,
which are indexed, which markup is worth adding and which mistakes are typical. Mechanics shared
by all types (canonical, hreflang, robots, sitemap, JSON-LD escaping, 404, speed) live in
[technical-seo.md](technical-seo.md) and [performance.md](performance.md); this file says *what* to apply per type, not *how*.

## Contents
1. Identify the site type
2. Landing page / single-page site
3. Corporate / services site
4. Local business
5. Blog / media / content site
6. SaaS / product site
7. Catalog / e-commerce / marketplace / aggregator
8. Multilingual and multi-regional (any type)
9. Programmatic pages (any type)

## 1. Identify the site type

A site is usually several types at once (services + blog, SaaS + docs + blog, local business +
catalog). Apply every matching section; on conflict, the stricter indexing rule wins.

| Signals | Type | Also read |
|---|---|---|
| One URL, sections reached by anchors, one CTA/form, mostly paid traffic | Landing (§2) | [technical-seo.md](technical-seo.md) (meta), [performance.md](performance.md) |
| "Services", "About", "Cases", "Contacts", lead forms, B2B | Corporate (§3) | [content-and-agency.md](content-and-agency.md) |
| Physical address or service area, phone, opening hours, map | Local business (§4) | §3 |
| Dated posts, authors, categories/tags, RSS | Blog / media (§5) | [ai-content-at-scale.md](ai-content-at-scale.md) if texts are generated |
| Pricing, sign-up/login, `app.` host, docs, changelog | SaaS (§6) | §5 for the blog |
| Listings with filters, product cards, prices, cart or "buy" links | Catalog (§7) | [catalog-and-ecommerce.md](catalog-and-ecommerce.md) |
| More than one language or country version | Multilingual (§8) | [technical-seo.md](technical-seo.md) (hreflang) |
| Hundreds of pages from one template + a data table | Programmatic (§9) | [ai-content-at-scale.md](ai-content-at-scale.md) |
| Any bulk change, migration, redesign | — | [safe-rollout.md](safe-rollout.md) |

Determine the type from the live site (navigation, sitemap, URL patterns, `site:` results), not
from the owner's description: "just a landing page" often has 40 indexed service pages and a blog.

## 2. Landing page / single-page site

### Page set and URLs
- One indexable URL, usually `/`. Sections are anchors (`/#pricing`); a fragment is never a
  separate page for Google and cannot rank on its own.
- SPA hash routing (`/#/about`) is one page for crawlers. Anything that must rank needs a real
  path (History API) with server-rendered HTML.
- Utility URLs: `/thank-you`, `/privacy`, `/terms`; legal pages indexable, linked from the footer.

### Indexing rules
- PPC / campaign variants (`/lp-2`, `/promo-x`): near-identical copy of the main page →
  `rel=canonical` to it; different content or offer → `noindex` (self-canonical). Never both. A/B tests: canonical from variants to the original, 302 (not 301) for
  redirect-based tests, the same content for Googlebot as for users, end the test when decided.
- `/thank-you` and any post-form page: `noindex`, out of the sitemap. Indexed, it leaks into
  search and inflates conversion stats with organic visits.

### Structured data
- `Organization` (or a `LocalBusiness` subtype, §4) + `WebSite` on `/`. Product/Service markup
  only if one product or service is really sold on the page.
- FAQ rich results: only well-known authoritative government/health sites since Aug 2023 — a
  private clinic or business should not expect them; keep the FAQ as visible HTML anyway.

### Paid traffic (Google Ads) alongside SEO
- `noindex` on campaign variants does not affect Ads: AdsBot checks landing pages regardless of
  meta robots, and ignores `User-agent: *` in robots.txt (it must be named to be blocked).
- Don't send ads to staging; switch final URLs when the production domain goes live.
- Campaign variants per locale follow the same rule and stay out of hreflang and the sitemap.
- Consent banners, chat widgets and ad tags: reserve their space (CLS) and load them after the
  main content (LCP/INP).

### Content
- One permanent H1 with the main query (not a rotating carousel slogan); section headings H2.
  All copy and contacts as HTML text, not in images or behind JS interaction.
- Core Web Vitals: LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. The hero image is usually the LCP
  element: preload, `fetchpriority="high"`, never `loading="lazy"`, sized WebP/AVIF; a video hero
  gets a poster. Reserve space for forms, cookie banners, chat widgets; load third-party scripts
  after first paint. Forms are real `<form>`/`<label>` and confirm on `/thank-you`.
- **When to become a multi-page site.** One URL ranks for one intent. Split when there are several
  services with their own demand, several cities (§4), several languages (§8), or a blog. Each new
  page gets its own H1, Title and real content. Fragments never reach the server, so old anchors
  cannot be redirected: keep a short section on the main page linking to the new page.

### Typical mistakes
- Five near-identical campaign landings, all indexable: they compete and none ranks.
- `noindex` copied from a variant template onto the main page.
- Hero carousel as LCP and as H1; a 3 MB background video.

### Checklist
- [ ] Exactly one indexable URL for the offer; variants noindex or canonical to it
- [ ] `/thank-you` noindex, not in the sitemap
- [ ] One stable H1 with the main query; Title and Description written by hand
- [ ] Hero image preloaded, not lazy; field LCP ≤ 2.5 s, CLS ≤ 0.1 on mobile
- [ ] All copy and contacts are HTML text; Organization + WebSite JSON-LD
- [ ] Decision recorded on whether demand justifies a multi-page site

## 3. Corporate / services site

### Page set and URLs
- One page per service (`/services/{service}`) and, where the offer differs, per audience or
  industry (`/industries/{industry}`). One "Services" page listing 20 items ranks for none.
- Trust pages: About, Team (names, roles, photos, profiles), Contacts, Case studies
  (`/cases/{slug}`), Reviews, legal pages (privacy, terms, imprint where the law requires it).
  No dates or IDs in service URLs — they live for years.

### Indexing rules
- Index: home, services, industries, cases, about, team, contacts, blog. Noindex: thank-you
  pages, internal search, careers filters, campaign landings (§2).
- A three-sentence service page is thin: merge it into a parent rather than noindex it.

### Structured data
- `Organization` on home/about: `@id`, `name`, `url`, `logo` (crawlable, at least 112×112 px),
  `sameAs` (official profiles), contact points. Other pages reference the same `@id`.
- `Service` on service pages (no rich result, helps understanding); `Person` on team pages;
  `BreadcrumbList` below home (not shown in mobile results since early 2025, still useful).
- No `Review`/`AggregateRating` about your own company on your own site (self-serving, §4).

### Content
- Service page: what exactly is done, for whom, process, deliverables, price range or pricing
  model, timeline, cases with numbers, FAQ, CTA. Specifics beat adjectives.
- E-E-A-T is not a single ranking factor, but its signals are concrete: named people with
  verifiable experience, real cases, a real address and legal entity, consistent data online.
- Link services ↔ cases ↔ industries both ways; blog posts link to the relevant service.
- Prices: a price range or "from" price is useful on service pages — render it from one data
  source, not typed into prose in several places (it goes stale).

**YMYL sites (medical, legal, financial, safety):** stricter trust requirements.
- Name the professionals with credentials, licence/registration numbers and photos; show who
  wrote or reviewed each piece of advice and when.
- Show the organization's licence and legal entity where the law requires it; check local rules
  on advertising these services (e.g. guarantees, before/after photos, prices) before writing copy.
- Use the specific schema.org type: `Dentist`, `MedicalClinic`, `Physician`, `LegalService`,
  `AccountingService`, `FinancialService`; `MedicalProcedure` for treatment pages is optional and
  has no rich result.
- No absolute claims ("painless", "100% result", "#1") — misleading for users, risky legally.

### Typical mistakes
- Stock photos as "the team"; cases without client, task or result.
- Service pages from one template with only the service name swapped (doorway risk, §9).
- Organization `logo` pointing to a 404 or a file blocked by robots.

### Checklist
- [ ] Each sold service has its own page with substantive content
- [ ] About, Team, Contacts, Cases exist and name real people and results
- [ ] Organization JSON-LD (logo, sameAs, one `@id`), BreadcrumbList; no self-serving reviews
- [ ] Internal links service ↔ case ↔ industry ↔ blog; thank-you and campaign pages noindex
- [ ] Field CWV good on home and service template (mobile); no hero slider/video as LCP, chat
      widget behind a facade ([performance.md](performance.md))

## 4. Local business

### Page set and URLs
- Google Business Profile (GBP) drives the local pack more than the website. Local ranking rests
  on relevance, distance, prominence. Set the primary category, hours (incl. holidays), photos,
  services, and link each profile to its location page, not to the home page.
- One page per real location (`/locations/{city}-{street}`): its own address, phone, hours, map,
  directions, parking, photos of that place, staff, local reviews.
- Service-area business without a storefront: hide the address in GBP; area pages only where you
  really serve and have something specific to say (local projects, prices, travel times).

### Indexing rules
- Index every real location page and the locations hub. City pages without a location or real
  local substance are doorway pages under Google's spam policies: do not create them; merge
  existing ones into one service-area page and 301.

### Structured data
- The most specific `LocalBusiness` subtype (`Dentist`, `AutoRepair`, `Restaurant`…) per
  location: `name`, `address`, `geo`, `telephone`, `openingHoursSpecification`, `url`, `image`,
  `priceRange`; `parentOrganization` → the Organization `@id` on the home page.
- No `Review`/`AggregateRating` for your own business on your own site (self-serving review
  snippets for LocalBusiness/Organization ignored since 2019), nor reviews copied from GBP.

### Content
- NAP (name, address, phone) identical on site, GBP, maps, directories, social — same format.
- Address and hours as text, not only in a map iframe or image (an embed helps users, not ranks).
- Ask every customer for a review; no gating (asking only happy ones) and no paid or incentivized
  reviews — both break Google's review policies. Answer reviews in GBP.

### Typical mistakes
- 200 "{service} in {city}" pages with swapped city names.
- Old address or phone left in directories after a move.
- Star ratings from Google reviews injected into the site's JSON-LD.

### Checklist
- [ ] GBP verified per location; category, hours, photos, link to the location page
- [ ] NAP identical across site, GBP and top directories
- [ ] One page per real location: unique content, address and hours as text, subtype markup
- [ ] No city doorway pages; service-area pages only with real local substance
- [ ] No self-serving or copied review markup; no review gating
- [ ] Map embed and review widgets lazy or static with a link (they dominate mobile LCP/INP on
      location pages); reserved space against CLS ([performance.md](performance.md) §6–7)

## 5. Blog / media / content site

### Page set and URLs
- Article: `/blog/{slug}`. No date in the URL unless it is a news site: dates make evergreen
  posts look stale and force redirects on updates.
- Categories: few, stable, each a hub with an intro and curated links. Tags: free-form, thin.
- Author pages (`/authors/{name}`): bio, expertise, photo, external profiles, list of articles.

### Indexing rules
- Index: articles, categories, author pages with substance. Tags: `noindex, follow` unless
  curated with enough posts; never a category and a tag with the same name.
- Pagination: pages 2+ reachable by plain links, self-canonical (mechanics in technical-seo.md).
- Date archives, attachment pages, `?replytocom`, print views, internal search: noindex or 301.

### Structured data
- `Article` / `BlogPosting` / `NewsArticle`: `headline`, `image`, `datePublished`,
  `dateModified`, `author` as `Person` with `name` and `url` to the author page (one entry per
  author), publisher as the Organization `@id`.
- `BreadcrumbList`; `VideoObject` for real embedded videos; `Recipe` for recipes. HowTo rich
  results are gone; FAQ rich results only for government/health sites.

### Content
- Freshness: change `dateModified` only on a substantive update, and show it. Bumping the date or
  the year in the Title without new content is detectable and erodes trust.
- Each article links to 2–5 relevant money/hub pages (service, product, category) with
  descriptive anchors; older related articles link to the new one.
- Merge or prune thin and overlapping posts (cannibalization) instead of publishing more.
- Third-party content (sponsored, coupons, partner sections) placed to exploit the site's
  rankings is site reputation abuse; mark paid links `rel="sponsored"`.
- Comments: moderated, links `rel="ugc nofollow"`; user-generated spam counts against the site.

### Typical mistakes
- 3 000 indexable tag pages with 1–2 posts each.
- "Updated" date refreshed by a CMS save or a nightly job.
- Author "admin" with no page; AI-written posts under an invented expert.

### Checklist
- [ ] Article/BlogPosting JSON-LD with a real author (Person + url) and honest dates
- [ ] Author pages with bio and external profiles
- [ ] Tags noindex (or curated); pagination crawlable; archives and attachments closed
- [ ] Every article links to relevant money/hub pages
- [ ] `dateModified` changes only on real edits
- [ ] Comment links `ugc nofollow`, spam moderated, sponsored content labelled
- [ ] Article template passes CWV on mobile: in-content images with `sizes`, ad and embed slots
      reserved (CLS), video embeds as facades ([performance.md](performance.md))

## 6. SaaS / product site

### Page set and URLs
- Features (`/features/{feature}`), use cases / roles / industries (`/use-cases/{case}`),
  integrations (`/integrations/{tool}`), comparisons (`/compare/{a}-vs-{b}`,
  `/alternatives/{competitor}`), pricing, docs, changelog, blog.
- Docs and blog in a subfolder (`/docs`) or subdomain (`docs.`) — Google handles both; a
  subfolder keeps one property, one sitemap set and simpler internal linking. Decide by
  infrastructure, then never move without 301s ([safe-rollout.md](safe-rollout.md)). Keep the
  app on its own host (`app.example.com`).

### Indexing rules
- Index: marketing pages, pricing, docs, changelog, integrations, comparisons.
- Noindex: login, sign-up, password reset, app routes, workspaces, invite links, checkout, public
  user-generated pages (shared boards, profiles) by default. App host: `X-Robots-Tag: noindex` on
  every response — robots.txt alone does not stop URLs known from links being indexed.
- Old docs versions: canonical to the current version, or noindex.

### Structured data
- `SoftwareApplication` (or `WebApplication`): `name`, `operatingSystem`, `applicationCategory`,
  `offers`. The software rich result also requires `aggregateRating` or `review` from real
  users; without them expect understanding, not a rich result.
- Organization on home; `BreadcrumbList` on docs; `Article` on blog and changelog posts.

### Content
- Pricing: public prices or a clear model, plans in server HTML (not a JS-only widget).
- Comparison / "alternative to X" pages: factual, dated, sourced; say where the competitor is
  better. False claims are a legal and trust risk.
- Changelog: a page per release or a dated list with anchors; feature pages link to it.
- Docs: titles match the questions users search; code samples as text.

### Typical mistakes
- `app.` host indexed: thousands of empty login-redirect URLs.
- Pricing rendered client-side; the crawler sees "Loading…".
- 50 integration pages differing only in the logo (§9).

### Checklist
- [ ] Separate pages per feature and per use case with real content
- [ ] Pricing in server HTML, indexable
- [ ] Login, sign-up, app and checkout noindex (header on the app host)
- [ ] Docs/changelog location decided; old doc versions canonical to current
- [ ] SoftwareApplication markup; ratings only from real users
- [ ] Comparison pages factual, dated and sourced
- [ ] Marketing pages ship no app bundle; chat/analytics/A-B tags load after interaction or idle,
      no anti-flicker snippet ([performance.md](performance.md) §7)

## 7. Catalog / e-commerce / marketplace / aggregator

The highest-risk type: the page count is driven by data, so data defects become SEO defects at
scale. Full treatment: [catalog-and-ecommerce.md](catalog-and-ecommerce.md).

- **Page set and URLs:** category tree, product cards, brands; facets generate near-infinite
  URLs — decide which facet combinations deserve indexable landing pages.
- **Indexing rules:** filters, sort, internal search → `noindex, follow`; empty categories 404;
  out-of-stock and discontinued products handled by one rule (keep, 301 or 410), not ad hoc.
- **Structured data:** `Product` + `Offer` (shop) or `AggregateOffer` (aggregator/marketplace),
  `BreadcrumbList`; ratings only from real reviews.
- **Content:** category texts and descriptions built from facts; names identical across locales.
- **Typical mistakes:** duplicate product cards, another product's offer inside a card, a wrong
  "from" price in Title and markup.

### Checklist
- [ ] Catalog data quality measured (duplicates, names, prices) before texts or markup
- [ ] Filter and search URLs `noindex, follow`; sort-only URLs canonical to the clean listing
- [ ] Empty categories return 404 and are out of the sitemap
- [ ] Product/Offer markup matches the visible price and availability
- [ ] URL scheme, slugs and tree fixed before the site opens for indexing
- [ ] Listing and card templates pass CWV on mobile: first row of thumbnails eager and sized,
      the rest lazy; filter UI doesn't block input (INP); gallery and offers below the fold
      loaded on demand ([performance.md](performance.md))

## 8. Multilingual and multi-regional (any type)

### Page set and URLs
- Subfolders (`/de/`): one domain, cheapest, default choice. Subdomains (`de.example.com`): more
  setup, separate properties. ccTLDs (`example.de`): strongest country signal, separate authority
  per domain, highest cost.
- One language per URL: no mixed-language pages, no cookie-switched language on one URL.
- Slugs: translated slugs read better and carry keywords; shared Latin slugs are simpler to map
  between locales. Default for small sites: one shared Latin slug per page; translated slugs when
  the SEO team asks for them or the locales have their own keyword research. Pick one per site; keep the locale mapping in data, not by string guessing.
  Default language without a prefix is fine; a prefixed duplicate of it (`/en/...`) must 301.

### Indexing rules
- Every locale version is indexable and self-canonical. **The canonical of a locale page points
  to the same locale.** On one project, canonical from the second locale to the default dropped
  that whole locale from the index; a final review caught it, tests did not.
- No automatic redirect by IP or `Accept-Language`: Googlebot crawls mostly from US IPs without
  that header and never sees the other versions. Suggest a language with a banner instead.
- hreflang on every version, reciprocal, plus `x-default` — mechanics in technical-seo.md.
- An untranslated page is not a locale page: translate it or do not link/list it in that locale.

### Structured data
- Same markup per locale, translated; `inLanguage` on articles; prices in the local currency.

### Content
- Google detects language from visible content, not from `lang` or meta tags; keep `<html lang>`
  correct anyway (accessibility, other engines). Translate Title, Description, H1, alt, menus,
  breadcrumbs and JSON-LD — not only the body.
- Unreviewed machine translation at scale is low-quality content (§9). Localize currency, units,
  phone and address formats.

### Typical mistakes
- Locale pages canonical to the default locale.
- IP redirect hiding every non-US version from Googlebot.
- hreflang pointing to redirected or noindexed URLs; missing return links.

### Checklist
- [ ] URL structure chosen and documented; one language per URL
- [ ] Each locale self-canonical to its own locale
- [ ] hreflang reciprocal with x-default; all targets 200 and indexable
- [ ] No IP/Accept-Language auto-redirects; switcher links to equivalent pages
- [ ] Meta, H1, menus, JSON-LD translated; untranslated pages not exposed in that locale

## 9. Programmatic pages (any type)

### Page set and URLs
- Template × data table: "{service} in {city}", "{tool A} + {tool B} integration",
  "{product} vs {product}". Generate only combinations with search demand and data to fill them.

### Indexing rules
- A usefulness threshold per page, checked in code before publishing: enough unique data points
  (prices, stats, listings, reviews, local facts) that the page would be worth reading if it were
  the only one. Below it → not generated, or noindex and out of the sitemap.
- Launch a sample (e.g. 50 pages), watch indexing and engagement in Search Console, then scale.
  Mass "Discovered – currently not indexed" means Google does not think the pages are worth it.

### Structured data
- Only what each page really contains; no template placeholders, no invented values.

### Content
- Google's scaled content abuse policy (spam policies, March 2024) targets many pages made mainly
  to rank rather than help — whether written by AI, humans or both. Doorway pages (near-identical
  pages funnelling to one destination) are a separate violation.
- Unique data per page is the defence; unique wording over identical data is not. Generation
  pipeline, validators, fact grounding: [ai-content-at-scale.md](ai-content-at-scale.md).
- Link pages from real hubs; pages reachable only through the sitemap rarely get indexed.

### Typical mistakes
- 10 000 city pages with only the city name swapped.
- LLM filler ("{city} is a vibrant city with…") to reach a word count.

### Checklist
- [ ] Each combination has search demand and its own data
- [ ] Usefulness threshold in code; below it — not generated or noindex
- [ ] Sample launch measured before scaling
- [ ] No placeholder or invented values in text or markup
- [ ] Pages linked from hubs, not only from the sitemap
