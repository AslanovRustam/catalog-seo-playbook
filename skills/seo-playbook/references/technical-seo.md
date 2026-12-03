# Technical SEO for any website

How hosts, URLs, locales, metadata, indexing controls, sitemaps, structured data, status codes, caching,
linking and speed must behave on any site (landing, corporate, local, blog, SaaS, catalog) so that search
engines index the right pages. Rules are framework-agnostic; code comes from a production multilingual site
and is labelled by stack. Catalogs/e-commerce (price titles, Product/Offer, facets, pagination canonical,
listing caches): see `catalog-and-ecommerce.md`. Per-site-type priorities: `site-types.md`.

## Contents
1. Canonical host and URL hygiene
2. URLs and slugs
3. Redirects and site migrations
4. Rendering: content in the initial HTML
5. Locales: canonical, hreflang, x-default
6. Metadata, headings and Open Graph
7. Indexing controls: noindex vs robots.txt vs canonical
8. robots.txt and closing the staging domain
9. Sitemap
10. Structured data (JSON-LD)
11. 404 and soft-404
12. Tracking and junk parameters
13. Caching: ISR, ETag/304
14. Internal linking and SSR navigation
15. Images, speed and Core Web Vitals
16. Search Console, Bing Webmaster Tools, IndexNow
17. Launch checklist for the production domain
18. How to verify

---

## 1. Canonical host and URL hygiene

Every page must have exactly one address that answers 200; every variant 301s to it.

- **https only**, `http://` → 301; add HSTS once https is stable. **Pick www or non-www**, 301 the other —
  at the proxy/CDN level, not in app code that may not run for every path.
- **Trailing slash: one convention site-wide**, the other form 301s. Canonical, sitemap, hreflang and
  internal links use the same form — a mismatch is a redirect on every crawl.
- **Lowercase paths:** `/Services` → 301 `/services` (decoding pitfall: section 12).
- **301 (or 308), never 302/307** for permanent moves: temporary redirects keep the old URL in the index.
  **No chains:** `http://www.example.com/a` reaches `https://example.com/a` in one hop.
- Canonical, sitemap `<loc>`, hreflang and `og:url` are absolute and use the final host.

## 2. URLs and slugs

- **Readable, stable, keyword-bearing slugs.** For entities that can be renamed, append the id:
  `/{section}/{transliterated-name}-{id}`. The id gives uniqueness and stability; the name keeps keywords.
  Empty name → `p-{id}`. Strip noise (price, size, stock words) from the name before slugifying.
- **Short top-level paths** (`/services`, not `/c/services`). Top-level slugs must not collide with
  reserved routes (`search`, `about`, `blog`, `api`…) — keep a reserved list and check against it.
- **A slug is stable once created.** Generate it in its final form (Latin, if that is the convention) at
  creation time; otherwise a re-import or nightly sync creates duplicates with different slugs.

Example (TypeScript):
```ts
export function entitySlug(name: string, id: number): string {
  const base = slugifyLatin(stripNameNoise(name)).slice(0, 70).replace(/-+$/, '')
  return base ? `${base}-${id}` : `p-${id}`
}
export const isStableSlug = (slug: string, id: number) =>
  /^[a-z0-9-]+$/.test(slug) && slug.endsWith(`-${id}`)
```

- Look the entity up by the id from the slug. Opened under a non-canonical section (e.g. after the tree was
  rebuilt) → permanent redirect to the canonical path.
- **Make all URL changes before indexing.** On a noindexed staging domain reslugging is free; afterwards it
  means thousands of 301s and a ranking dip. Settle slugs, section tree and naming before launch.
- Bulk reslug: batched `UPDATE … FROM (VALUES …)` in chunks of ~2000 rows, with `--dry-run`. A row-by-row
  UPDATE over 27k rows hung and left a blocking `idle in transaction` session (see `safe-rollout.md`).
- Non-ASCII slugs: some frameworks pass the slug percent-encoded (Next 16 with Turbopack does to
  `generateMetadata`) — `decodeURIComponent` in one shared resolver, inside try/catch.

## 3. Redirects and site migrations

- **Build a full 301 map old → new** before switching (crawl the old site + URLs from Search Console and
  analytics). Each old URL goes to its closest equivalent; mass redirects to `/` are treated as soft-404s.
- **One hop** — flatten chains. **Keep redirects ≥ 1 year** (Google's guidance), indefinitely if cheap.
- **Update internal links, canonical, hreflang and the sitemap** to the new URLs; never rely on redirects
  for your own links.
- Old URL schemes → 301 in middleware/proxy (`/c/x` → `/x`, `/old-locale-prefix/...` → new scheme,
  `/p/slug` → the entity's canonical address).
- Domain move: 301 every path to the same path on the new domain; verify both properties in Search Console
  and use Change of Address. Watch 404s and "Page with redirect" for weeks after. Procedure: `safe-rollout.md`.

## 4. Rendering: content in the initial HTML

- **Indexable content must be in the server response** (SSR or SSG/ISR): text, headings, links, canonical,
  meta, JSON-LD. Google renders JS later and not always; most other crawlers, AI ones included, don't run it.
- **Client-only content is at risk:** text fetched after mount, menus rendered on click, lazy-loaded tabs,
  infinite scroll without paginated URLs. Collapsed content in the HTML (`<details>`, CSS-hidden) is fine.
- Links are `<a href>`; `onClick` navigation is not a link. Check with curl/view-source, not DevTools.

## 5. Locales: canonical, hreflang, x-default

Canonical points to the page **in the current locale**. A canonical from locale B pages to locale A drops
the B version from the index — on one project this was caught by the final review, not by tests.

Example (Next.js App Router; default locale without a prefix, others under `/{locale}`):
```ts
const SITE = (process.env.SITE_URL ?? 'http://localhost:3000').replace(/\/+$/, '') // otherwise "//"
export function localizedHref(path: string, locale: Locale): string {
  const p = path.startsWith('/') ? path : `/${path}`
  if (locale === DEFAULT_LOCALE) return p
  return p === '/' ? `/${locale}` : `/${locale}${p}`
}
export function alternatesFor(path: string, locale: Locale) {
  const languages = Object.fromEntries(LOCALES.map((l) => [l, `${SITE}${localizedHref(path, l)}`]))
  return {
    canonical: `${SITE}${localizedHref(path, locale)}`,
    languages: { ...languages, 'x-default': languages[DEFAULT_LOCALE] },
  }
}
```

- hreflang must be reciprocal (every version lists all others and itself) and point to 200, indexable,
  self-canonical URLs.
- Read `SITE_URL` only through one normalizer. It is often temporary (PaaS subdomain, `http://`) —
  switching it to the production https domain is a launch checklist item.
- `og:locale` = language_TERRITORY of the market served, not of the language's home country. Example for a
  uk/ru site in Ukraine: `uk_UA` and `ru_UA` (not `ru_RU`). Facebook accepts only locales from its own
  list, so for a language outside its home market use a supported one (English for Ukraine: `en_US` or
  `en_GB`, not `en_UA`). Set `<html lang={locale}>`.
- Language switcher: the active language is a `<span aria-current>`, not a link to itself.

## 6. Metadata, headings and Open Graph

**On-page basics:**
- Unique `<title>` per page, main topic first; ~50–60 characters show before truncation (Google cuts by
  pixel width). Unique description ~120–160 characters; Google may rewrite it, less often if it is specific.
- **One stable H1 per page** describing it (not a carousel slide, not the logo); Google tolerates several,
  audits flag them. Logical H2/H3 below.
- No keyword stuffing in titles, headings, alt or text; `meta keywords` is ignored by Google.
- A unique hand-written or generated description beats a template; templates are the fallback.
- Plural forms via `Intl.PluralRules(locale)`, not `n % 10`. Volatile counters go next to the H1, not in it.
- Catalogs/e-commerce titles (prices, offer counts, brands): see `catalog-and-ecommerce.md`.

**Two Next.js gotchas:**
1. `title.template` from a layout is not applied to a page in the same segment as that layout — set the
   prefix explicitly on the home page. Serve texts supplied by an SEO agency as `title: { absolute }`,
   otherwise the site name is appended twice (`content-and-agency.md`).
2. **Segment metadata merges shallowly**: a page's own `openGraph` wipes the parent's entirely (image,
   locale, siteName). If a page sets `openGraph: { title }` only, `og:image` disappears. One base for all:

Example (Next.js App Router):
```ts
export function ogBase(locale: Locale) {
  return { type: 'website' as const, siteName: BRAND_NAME, locale: OG_LOCALE[locale],
    images: [{ url: '/og.png', width: 1200, height: 630, alt: BRAND_NAME }] }
}
export function pageMetadata({ title, description, alternates, locale, image, robots }: Args): Metadata {
  const base = ogBase(locale)
  return {
    title: { absolute: title }, description, alternates, ...(robots ? { robots } : {}),
    openGraph: { ...base, title, description, url: alternates.canonical, images: image ? [image] : base.images },
    twitter: { card: 'summary_large_image', title, description, images: [image ?? '/og.png'] },
  }
}
```

- `og:title` must be the page's title, not the site-wide default — inheriting the layout's OG block gives
  every shared link the home page title. Set `og:title`, `og:description`, `og:url` per page.
- `metadataBase: new URL(SITE_URL)` in the root layout — relative `og:image` URLs become absolute.
- Entity pages (article, service, item) use their own main image as `og:image`; `/og.png` 1200×630 is the
  fallback.
- Favicon: the file convention (`icon.svg`) conflicts with `metadata.icons` — pick one.

## 7. Indexing controls: noindex vs robots.txt vs canonical

| Tool | What it does | Use for |
|---|---|---|
| `noindex` (meta robots or `X-Robots-Tag`) | Keeps a crawled page out of the index | Pages users need but search does not |
| `robots.txt` `Disallow` | Stops crawling, **not** indexing | Saving crawl budget on infinite/useless URL spaces, private APIs |
| `rel=canonical` | Hint to consolidate duplicates into one URL | Near-duplicates and parameter variants of an indexable page |
| 301 | Replaces the URL | The old URL has no reason to exist |
| 404/410 | Removes the URL | The content is gone |

- **noindex needs the page crawlable.** Disallowing a noindex page hides the noindex; the URL can still be
  indexed from external links as a bare URL.
- Don't combine `noindex` with a canonical to another URL (conflicting signals). Pick one per URL
  type: **canonical** when the variant is the same content you want consolidated (tracking parameters,
  sort order, near-identical campaign copies); **`noindex, follow`** (self-canonical or none) when the
  variant is a distinct page you don't want indexed (filter combinations, internal search, thank-you).
  Canonical is a hint — ignored when the pages differ substantially.
- Long-lived `noindex, follow` tends to be treated as `nofollow`; don't make noindexed pages the only crawl path.

**Noindex on most sites:** thank-you/confirmation pages, internal search results, filter/sort combinations
without demand (catalogs: `catalog-and-ecommerce.md`), cart, checkout, account, login, admin, print
versions, the whole staging domain. Tracking-parameter variants get a canonical to the clean URL
instead (§12). Admin/API may also be `Disallow`ed.

## 8. robots.txt and closing the staging domain

Set the production host **explicitly** (`CANONICAL_HOST`); do not derive it from `SITE_URL`: on one
project the staging domain's `SITE_URL` pointed at the staging host, and robots invited Google to index the
copy.

Example (Next.js App Router):
```ts
// app/robots.ts — at the root of app/, NOT in a route group: Next does not match a metadata route inside a group
export default async function robots(): Promise<MetadataRoute.Robots> {
  const host = (await headers()).get('host')?.toLowerCase().split(':')[0] ?? ''
  if (host !== CANONICAL_HOST && host !== `www.${CANONICAL_HOST}`) {
    return { rules: [{ userAgent: '*', disallow: '/' }] }
  }
  return {
    // Allow with a longer prefix overrides Disallow: /api — public media lives in /api/media/
    rules: [{ userAgent: '*', allow: ['/', '/api/media/'], disallow: ['/admin', '/api'] }],
    sitemap: `${SITE}/sitemap.xml`,
  }
}
```

**Closing staging — pick by situation:**
1. **Best: HTTP basic auth** (or an IP allowlist) on every non-production host. Nothing is crawled or
   indexed, and nothing to get wrong. Use it whenever reviewers can log in.
2. **Public staging that was never indexed:** `X-Robots-Tag: noindex, nofollow` from middleware on every
   response of any non-production host **plus** `Disallow: /` from the robots code above. The Disallow
   stops crawling; the header is the backstop if a crawler fetches a page anyway.
3. **Staging URLs already in the index** (check `site:staging-host`): keep the `noindex` header but
   **remove the Disallow** until they drop out — a crawler blocked by robots.txt never sees the header,
   so blocked URLs can stay indexed as bare links. Then add the Disallow back.

Indexing opens by itself once the production domain is connected (the host check above). Lighthouse
SEO on the staging domain will be ~69 because of "blocked from indexing" — expected. Never let a staging
URL leak into production canonicals, sitemaps or hreflang.

- Strip the trailing slash from `SITE_URL` — otherwise `//sitemap.xml` and `//path` in canonicals.
- Don't block images used by the image sitemap and `og:image`, nor CSS/JS needed to render.
- Close CMS media *list* endpoints (e.g. `/api/media?limit=0`) to guests: dumping 90k records crashed the
  process on memory. Media *files* stay public. AI bots: **search** bots (OAI-SearchBot,
  Claude-SearchBot, PerplexityBot) stay allowed — blocking them removes the site from those assistants'
  answers. **Training** bots (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, CCBot) are the
  owner's licensing decision; don't change their rules silently. Matrix and effects: `ai-search.md`.

## 9. Sitemap

- `/sitemap.xml` is a `<sitemapindex>` pointing to per-type files (`pages`, `posts`, `services`,
  `images`…). Split large types further — Search Console shows indexing per file.
- Only final, indexable, 200 URLs: no redirects, noindex, empty/hidden sections or parameter variants.
- Each locale is a separate `<loc>`; skip `xhtml:link` alternates if hreflang is already in `<head>`.
- No `priority`/`changefreq` (Google ignores them). `lastmod` only if honest: the date the content changed,
  not `updated_at` that a sync bumps every night. Google stops trusting a site's dishonest lastmod.
- Non-ASCII in `<loc>` — `encodeURI` + XML escaping.
- Image sitemap: the page URL + its full-size images (≤1000 images per page).
- Build at runtime (`force-dynamic`) when data lives in a DB: during `next build` in Docker there is no DB,
  or the pool runs out. Use direct SQL for large sets (going through the ORM, the build crashed on 50k rows).
- **DB unavailable → 503 + `Retry-After`, not an empty sitemap** (an empty index reads as "no pages").

Example (TypeScript, in-process cache that does not cache failures):
```ts
let cache: { at: number; data: Promise<SitemapData> } | null = null
export function getSitemapData(): Promise<SitemapData> {
  if (cache && Date.now() - cache.at < TTL_MS) return cache.data
  const data = loadSitemapData()
  cache = { at: Date.now(), data }
  data.catch(() => { if (cache?.data === data) cache = null })  // do not cache the error
  return data
}
```

- Limits: 50 MB uncompressed / 50 000 URLs per file. Reference the index in robots.txt; submit it (section 16).

## 10. Structured data (JSON-LD)

- **Organization + WebSite** on the home page in one `@graph` with shared `@id`s (logo, `sameAs` social
  profiles, contact). **BreadcrumbList** on every inner page with breadcrumbs.
- **FAQ and HowTo rich results are gone** (FAQ for every site since May 7, 2026). `FAQPage` markup on a
  real FAQ block is optional and earns no SERP feature; no special markup is needed for AI features
  (`ai-search.md`).
- Type-specific markup (Article, LocalBusiness, SoftwareApplication…): `site-types.md`. Catalogs/e-commerce
  (Product/AggregateOffer): see `catalog-and-ecommerce.md`.
- Mark up only what is visible; absolute URLs for `image`, `url`, `logo`. No `aggregateRating`/`Review`
  unless ratings come from real people — formula-based scores are a manual-action risk.
- **Escaping is mandatory** — any user- or source-supplied string containing `</script>` becomes stored XSS
  on every page that renders it:

```ts
export const jsonLdString = (data: unknown) =>
  JSON.stringify(data).replace(/</g, '\\u003c').replace(/>/g, '\\u003e').replace(/&/g, '\\u0026')
// <script type="application/ld+json" dangerouslySetInnerHTML={{ __html: jsonLdString(ld) }} />
```

- Paid/affiliate outbound links: `rel="sponsored"` (plus `nofollow noopener`). Validate with the Rich
  Results Test and the Schema.org validator.

## 11. 404 and soft-404

A soft-404 is a "not found" page served with 200. Verify with curl **and** the body, not by how it looks.

**App Router trap:** `loading.tsx` in a dynamic segment enables streaming — the shell goes out with 200
before the page calls `notFound()`, so "Page not found" ships with status 200. **Fix:** check existence in
the segment's `layout.tsx` (outside the `loading.tsx` boundary); to avoid a double DB hit, wrap the lookup
in React `cache()` with **string** keys (`params` is a new promise each time, so caching on it never hits).
Example (Next.js App Router):
```ts
const resolveEntityKey = cache(async (locale: string, slug: string) => {
  if (!isLocale(locale)) return null
  const entity = await getEntityBySlug(decode(slug), locale)
  return entity ? { locale: locale as Locale, slug: decode(slug), entity } : null
})
// segment layout.tsx:
const r = await resolveEntityKey(locale, slug); if (!r) notFound()
```

- `generateMetadata` doesn't throw `notFound()`; for a missing entity it returns `{ title: 'Page not found',
  robots: { index: false, follow: false } }`.
- Validate the locale before any DB access (a Postgres enum column given a garbage locale yields 500).
  `notFound()` from a layout is not caught by the same segment's `not-found.tsx` — keep locale validation
  in the page; for an invalid locale the layout renders a bare shell.
- Broken %-sequences (legacy-encoded URLs from old bots) → 404 in middleware (try/catch decode), not 500.
- Empty or hidden sections and paths under a non-existent parent → 404 and out of the sitemap (a hidden
  section rendering "not found" with 200 is a soft-404). Deleted content: 404/410, or 301 to a close match.

## 12. Tracking and junk parameters

| Address | Behavior |
|---|---|
| `utm_*`, `gclid`, `gbraid`, `wbraid`, `fbclid`, `yclid`, `msclkid`, `srsltid`, `_ga`, `_gl`, `ref` | canonical to the clean URL (no `noindex` — see §7); excluded from the cache key. If such URLs still get indexed, switch them to `X-Robots-Tag: noindex, follow` and drop the cross-canonical |
| `/search?q=…` | `noindex, follow` |
| `?page=1` | 301 to the address without the parameter |
| `?page=N` beyond the last page | 404 |
| `/Services` | 301 to lowercase — compare the **decoded** path, otherwise the hex digits of `%D0`-style escapes bounce between cases in a redirect loop |

Example (TypeScript, edge-safe, no dependencies):
```ts
export const isTrackingParam = (k: string) =>
  /^(utm_|_ga$|_gl$|gclid$|gbraid$|wbraid$|fbclid$|yclid$|msclkid$|srsltid$|ref$)/i.test(k)
```

- Unknown parameters on a page that ignores them: canonical to the clean path. Catalogs/e-commerce (filters,
  sort, parameter-order normalization): see `catalog-and-ecommerce.md`.

## 13. Caching: ISR, ETag/304

Cached HTML with validators makes repeat bot fetches cheap (304) and keeps TTFB low. **Without
`generateStaticParams` a dynamic segment (e.g. `[locale]`) renders per request — `revalidate` is ignored and
HTML goes out with `no-store`** (790 ms per document, no bfcache). ISR without build-time prerendering (no
DB during `docker build`), Example (Next.js App Router):
```ts
export const revalidate = 600
export const dynamicParams = true
export function generateStaticParams() { return [] } // the first request puts the page into the cache
```

Result: `s-maxage=600, stale-while-revalidate` + ETag; a repeat bot request gets 304.

**Pitfall — ISR on a catch-all that reads `searchParams` → 500.** A catch-all `[...slug]` serving two page
types, one of which reads `searchParams`, cannot be ISR: Next throws `DYNAMIC_SERVER_USAGE`, and every page
of that type returned 500 in production (invisible locally: the empty local DB never hit that branch).
Fix: separate route groups per type, e.g. `(listing)/[section]` and `(detail)/[section]/[item]`.

- Any page reading `searchParams` is dynamic. `useSearchParams()` outside `<Suspense>` breaks prerendering
  of the whole route (classic case: a header search box). Catalogs/e-commerce listing caches: see
  `catalog-and-ecommerce.md`.
- Content-addressed static assets — `immutable`, 1 year; fonts/files without a hash in the name — a week.
- After a data rollout or a DB restore, an in-process cache (e.g. a navigation tree with a TTL) keeps
  serving stale entries — restart the service.

## 14. Internal linking and SSR navigation

- **The full navigation menu is in the server HTML**; when closed, hide it with CSS. A client-side menu
  rendered on click showed the bot 9 top sections instead of all subsections.
- Footer links all top sections; sections link to children, children to siblings. Breadcrumbs: every level
  is a link except the current one.
- Related-content blocks ("similar items", "more in this category") give deep pages inbound links; render
  them in `<Suspense>` so they don't delay the main content. Without them the crawler missed deep pages.
- Paginators expose links to every page (a window around the current page + first + last + "next"); one
  truncated to 12 links hid content. The current page is a `<span aria-current>`.
- No self-links (pagination, language switcher, breadcrumbs). FAQs and long lists — `<details>`.
- Descriptive anchors; no orphan pages (linked from somewhere, not only the sitemap). Catalogs/e-commerce
  menus and cross-links: see `catalog-and-ecommerce.md`.

## 15. Images, speed and Core Web Vitals

**Core Web Vitals** ("good" at the 75th percentile of real visits, mobile and desktop separately):
LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. Field data comes from CrUX (PageSpeed Insights, Search Console);
Lighthouse is lab data — for debugging, not what ranking uses. Full audit procedure (PSI/CrUX API,
LCP subparts, INP, CLS, third-party scripts, report format): `performance.md`.

- Convert images to WebP/AVIF on upload (e.g. WebP quality 80) + one-off conversion of old files (−66…−77%
  on one site). Keep originals a week: cached pages still reference them. Skip on-the-fly optimization on the
  server CPU if images are already pre-converted and self-hosted.
- Slot-sized images (400×400 card thumbnails, not 900×900); `width`/`height` or `aspect-ratio` against CLS.
- `alt` = what the image shows (an item's name; in a gallery "{name} – photo N"); decorative `alt=""`. Don't
  blank `alt` on content images to hide broken ones — hide them via `onError` plus an effect checking
  `img.complete && naturalWidth === 0` (`onError` misses failures before hydration).
- LCP image: `fetchPriority="high"`/`priority` + preload, never lazy; below the fold lazy; carousel slides
  after first paint.
- Self-host fonts (`@font-face`, `unicode-range`, `font-display: swap`). `next/font/google` downloads at
  build time; Google throttled the builder's IP and the build failed.
- Touch targets ≥ 24 px. No horizontal overflow on mobile (`scrollWidth === clientWidth`).
- Measure the production build (PageSpeed Insights on the live URL, or Lighthouse in incognito); dev mode
  lies (LCP 6.8 s, 700 KB of "unused" devtools JS). One site went 65 → 97 mobile Performance with: hero
  image in WebP, self-hosted fonts, right-sized thumbnails, cache headers.
- TTFB is part of LCP: a hot path through an ORM with deep relation loading took 1.1 s vs 60–70 ms with raw
  SQL. Profile server time before optimizing the front end.
- Counters shown on pages ("N articles", "M clients") come from the DB via ISR, not hardcoded in markup.

## 16. Search Console, Bing Webmaster Tools, IndexNow

- **Google Search Console:** a **Domain property** (DNS TXT) covers http/https and all subdomains. Submit
  the sitemap index; URL Inspection ("Test live URL") on each key template after launch and big changes;
  "Request indexing" only for a handful of URLs.
- Pages report reasons ("Duplicate, Google chose different canonical", "Crawled – currently not indexed",
  "Soft 404", "Page with redirect", "Blocked by robots.txt") each map to a section above.
- **Search generative AI** (Search Console → Settings): include/exclude the site from AI Overviews, AI Mode
  and Discover generative features. The only Search-side opt-out besides `nosnippet`/`noindex`;
  Google-Extended does not affect Search. Leave on "include" unless the owner decides otherwise.
- **Performance data:** the Performance report and its analysis recipes (striking distance, CTR gaps,
  cannibalization, decay, traffic drops) — `search-console-data.md`.
- **Bing Webmaster Tools:** import from Search Console, submit the same sitemap. Bing grounds Copilot and
  other assistants; its **AI Performance** report (preview since Feb 2026) shows citations and cited pages.
- **IndexNow (optional):** push changed URLs to Bing, Yandex and other participants (Google does not use
  it). Key file at the site root; send URLs on publish/update, not the whole site every deploy.

## 17. Launch checklist for the production domain

1. DNS: with a proxying DNS provider (e.g. Cloudflare), set the record to **DNS only** until the origin
   has its certificate — on one setup the proxy broke Let's Encrypt issuance on the VPS.
2. Domain in the reverse proxy/PaaS (Traefik, Dokploy, Coolify…) + TLS; verify with curl, not `nslookup`.
3. Canonical host redirects (section 1) at the proxy: `http`, www/non-www, trailing slash → one 301.
4. `SITE_URL` = production https domain → redeploy (canonical, hreflang, sitemap, OG, JSON-LD depend on it).
5. `CANONICAL_HOST` = the domain — noindex lifts on production, staging stays closed; AI search bots allowed,
   training bots as the owner decided.
6. Search Console + Bing Webmaster Tools: property, sitemap index, URL Inspection of a few page types.
7. Migrating from an old site: 301 map live and tested before DNS switches (section 3). A staging domain
   that was never indexed needs no redirect map and no Change of Address — only this checklist.
8. Paid traffic: update ad final URLs to the production domain; AdsBot ignores `User-agent: *`, so a
   staging `Disallow: /` does not stop it — name `AdsBot-Google` explicitly if it must be blocked.
9. Email on the domain: not a self-run mail server on the VPS (spam, PTR) — forwarding (e.g. Cloudflare
   Email Routing) + an SMTP relay, with SPF/DKIM/DMARC.

## 18. How to verify

- **curl status codes** on production and staging: a missing URL, uppercase path, `http://`/`www.`/trailing
  slash variants, `?page=1`, `?page=999`, `?utm_source=x`, a broken `%` sequence, old URLs (one 301 hop).
- **curl headers:** `Cache-Control`, `ETag`, 304 on `If-None-Match`, `X-Robots-Tag` (on staging and
  tracking-parameter URLs, absent on clean production URLs).
- **Body (view-source / curl, not DevTools):** Title, Description, H1, canonical, hreflang, `og:*`, JSON-LD,
  main text and navigation links — in every locale and on inner page types, not just the home page.
- robots.txt on both hosts; sitemap index and every child file open, contain only 200 URLs, no priority,
  correct encoding, unknown sitemap file → 404.
- Pages that read query parameters render different HTML for different parameters (cache-key check).
- A deploy is finished when a new header/Title shows on a specific URL; earlier probes may hit the old container.
- **Partial checks are disclosed:** a crawl stopped at N pages makes site-wide counts lower bounds — say
  so in the report (coverage table of `../assets/audit-report-template.md`).
- **Rendered vs raw:** JSON-LD or text missing from curl may still be injected by JS/GTM — confirm with the
  Rich Results Test or the rendered DOM before reporting it missing (and note that Bing and AI bots may not
  render JS).
- Rich Results Test on each JSON-LD template; PageSpeed Insights on the live URL for key templates,
  mobile and desktop, field data first (`performance.md` §2).
- **Guard tests:** metadata templates against the agency's or spec's examples, `</script>` escaping in
  JSON-LD, sitemap (all locales, no priority, %-encoding, 404 for an unknown file), the current pagination
  page is not a link, staging host returns `Disallow: /`. Before pushing, run ALL CI test suites (unit +
  component): on one project a pagination change broke component tests that were not run locally.
