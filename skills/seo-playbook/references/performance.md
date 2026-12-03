# PageSpeed and Core Web Vitals: measure, diagnose, recommend

How to get real speed data for a site, find what makes LCP, INP or CLS fail, and turn that into a
ranked list of fixes. Baseline rules (image formats, font hosting, caching headers, TTFB from the
ORM) are in [technical-seo.md](technical-seo.md) §13 and §15; this file is the audit procedure.
Thresholds and API fields are Google's public definitions; code examples are Next.js App Router.

## Contents
1. What counts and what doesn't
2. Getting the data: PSI API, CrUX API, Search Console, Lighthouse, RUM
3. Triage: which template, which metric, in what order
4. LCP: the four subparts
5. INP: the three phases
6. CLS: what moves
7. JavaScript and third-party scripts
8. Lighthouse findings → fix
9. The recommendations report
10. After the fix: verify
11. Common mistakes

---

## 1. What counts and what doesn't

| Metric | Good (p75) | Poor | Lab proxy |
|---|---|---|---|
| LCP — Largest Contentful Paint | ≤ 2.5 s | > 4 s | LCP |
| INP — Interaction to Next Paint | ≤ 200 ms | > 500 ms | TBT (Total Blocking Time); lab has no real interactions |
| CLS — Cumulative Layout Shift | ≤ 0.1 | > 0.25 | CLS (load only; field CLS includes scrolling and clicks) |
| TTFB (diagnostic, not a CWV) | ≤ 0.8 s | > 1.8 s | Document request latency |
| FCP (diagnostic, not a CWV) | ≤ 1.8 s | > 3 s | FCP |

- A page **passes** when all three Core Web Vitals are "good" at the 75th percentile of real
  visits over the last 28 days. Mobile and desktop are assessed separately; mobile is usually the
  one that fails and the one that matters for mobile-first indexing.
- **Field data (CrUX) is what Google uses.** The Lighthouse Performance score (0–100) is a lab
  score for debugging; it is not a ranking input. Never report "score 45 → 90" as the SEO result;
  report the field metrics.
- CWV are one part of page experience. Relevance and content dominate ranking; a speed fix will
  not lift a page that doesn't answer the query. Say this to the owner instead of promising
  ranking jumps (honesty principle).
- Lab and field disagree for real reasons: lab runs once, cold cache, emulated mid-range phone on
  slow 4G, no interactions; field includes cached repeat visits, back/forward cache, real devices,
  ads, consent banners, logged-in states. Neither is "wrong" — fix what fails in the field, use
  lab to find why.

## 2. Getting the data

Only public, production URLs. PSI and CrUX can't see staging behind basic auth, and dev builds lie
(technical-seo.md §15).

### PageSpeed Insights API — field + lab in one call

Works without a key at low quota (HTTP 429 when exceeded); with a key (Google Cloud → enable
"PageSpeed Insights API") the quota is enough for an audit. Ask the user for the key; pass it from
an env variable, never commit it.

```bash
URL="https://example.com/services/audit"
curl -s "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=$(printf %s "$URL" | jq -sRr @uri)&strategy=mobile&category=performance${PSI_KEY:+&key=$PSI_KEY}" > psi-mobile.json

# Field data (CrUX) for this URL; null → not enough traffic, use originLoadingExperience
jq '.loadingExperience | {overall: .overall_category, id,
  LCP_ms: .metrics.LARGEST_CONTENTFUL_PAINT_MS.percentile,
  INP_ms: .metrics.INTERACTION_TO_NEXT_PAINT.percentile,
  CLS:    ((.metrics.CUMULATIVE_LAYOUT_SHIFT_SCORE.percentile // null) | if . then ./100 else . end),
  TTFB_ms: .metrics.EXPERIMENTAL_TIME_TO_FIRST_BYTE.percentile}' psi-mobile.json

# Lab: score, metrics, and every finding that isn't passing
jq '.lighthouseResult | {score: (.categories.performance.score*100), lighthouse: .lighthouseVersion,
  LCP: .audits["largest-contentful-paint"].displayValue, TBT: .audits["total-blocking-time"].displayValue,
  CLS: .audits["cumulative-layout-shift"].displayValue}' psi-mobile.json
jq -r '.lighthouseResult.audits | to_entries[]
  | select(.value.score != null and .value.score < 0.9)
  | "\(.value.score)\t\(.key)\t\(.value.title)\t\(.value.displayValue // "")"' psi-mobile.json | sort -n
```

- Run `strategy=mobile` and `strategy=desktop` for each key template (home, a listing, a detail
  page, an article, pricing — whatever the site type has, site-types.md §1), not only the home page.
- `loadingExperience.id` equal to the origin means the URL had no data of its own and PSI fell
  back to the whole origin. Say so in the report.
- CLS in the API is ×100 (`CUMULATIVE_LAYOUT_SHIFT_SCORE` 12 = CLS 0.12).
- Lab numbers vary run to run by 10–20%. For a before/after comparison run 3–5 times and take the
  median; don't compare single runs.
- Audit IDs change between Lighthouse versions (newer versions group them as "insights"); select
  by `score < 0.9` as above and read `title`, not hard-coded IDs.
- No `jq` (e.g. Windows without Git Bash tools): parse the saved JSON with `node -e` or Python.

### CrUX API — field data by URL or origin, plus 25-week history

Needs an API key ("Chrome UX Report API"). Use it for many URLs, for the origin as a whole, and for
history (did the fix move the p75?).

```bash
curl -s -X POST "https://chromeuxreport.googleapis.com/v1/records:queryRecord?key=$CRUX_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"origin":"https://example.com","formFactor":"PHONE"}' \
  | jq '.record.metrics | with_entries(.value = .value.percentiles.p75)'
```

- `"url"` instead of `"origin"` for one page; 404 `NOT_FOUND` = not enough traffic.
- **Many URLs:** loop over a file of URLs × `PHONE`/`DESKTOP`, one row per pair into a CSV. Use
  the exact final URL (canonical host, real trailing-slash form, no redirect) — CrUX keys on it.
  Record `.record.collectionPeriod.lastDate`; a metric can be missing for one URL (no INP
  data) — write an empty cell, not 0. Default quota ~150 queries/minute: add a short sleep.
- `records:queryHistoryRecord` with the same body → weekly p75 series; use it to show trend.
- Besides the three CWV it returns `experimental_time_to_first_byte`,
  `largest_contentful_paint_resource_type` (image vs text) and, where available, the LCP image
  subparts (`largest_contentful_paint_image_time_to_first_byte`, `…_resource_load_delay`,
  `…_resource_load_duration`, `…_element_render_delay`) — field evidence for §4.

### Search Console — which templates fail

Experience → Core Web Vitals: URLs grouped by similar pages, per device, per metric. A group's
status is the group's p75; pages without their own data inherit it. Use it to find the failing
**template** (all product cards, all articles), then audit 2–3 URLs of that template with PSI.

### Lighthouse — local lab runs on the production build

```bash
npx lighthouse https://example.com/ --only-categories=performance --form-factor=mobile \
  --output=json --output-path=./lh-home.json --chrome-flags="--headless=new"
```

For a local check before deploy: `next build && next start`, never `next dev`. Chrome DevTools →
Performance panel shows the LCP element, long tasks and layout shifts; record an interaction there
to see INP phases.

### RUM — when field data is missing or you need the cause

CrUX gives numbers, not causes, and only for pages with enough traffic. Real-user monitoring with
the `web-vitals` attribution build reports *which* element was LCP, *which* interaction was slow and
*what* shifted.

```ts
'use client'
// app/web-vitals.tsx — render once in the root layout
import { useEffect } from 'react'
import { onLCP, onINP, onCLS } from 'web-vitals/attribution'

export function WebVitals() {
  useEffect(() => {
    const send = (m: { name: string; value: number; rating: string; attribution: unknown }) =>
      navigator.sendBeacon('/api/vitals', JSON.stringify({
        name: m.name, value: m.value, rating: m.rating, path: location.pathname,
        attribution: m.attribution, // LCP: target + subparts; INP: interactionTarget + phases; CLS: largestShiftTarget
      }))
    onLCP(send); onINP(send); onCLS(send)
  }, [])
  return null
}
```

Aggregate by path template and report p75, not averages.

## 3. Triage

1. Field status per key template, mobile first (Search Console groups → CrUX/PSI per URL).
2. Order: failing metric on the template with the most organic traffic → the same metric on other
   templates (usually one shared cause: layout, header, fonts, a third-party tag) → "needs
   improvement" metrics → lab-only findings.
3. Within a metric, fix the largest subpart/phase first (§4, §5). A 40 KB JS saving does nothing
   for an LCP that is 70% TTFB.
4. Site-wide causes first: root layout, header/menu, fonts, global CSS, tag manager, consent
   banner, chat widget. One fix moves every template.

## 4. LCP: the four subparts

LCP = TTFB + resource load delay + resource load duration + element render delay. The four add
up to the LCP of the same run; if a client's breakdown doesn't match their LCP number, it came
from another run or the LCP element changes between runs — ask for the PSI JSON. Rough healthy
split: TTFB ~40%, load delay < 10%, load duration ~40%, render delay < 10%. Lighthouse "LCP
breakdown" and the `web-vitals` attribution give the split; fix the subpart that is out of
proportion.

| Subpart | Typical causes | Fixes |
|---|---|---|
| **TTFB** | dynamic render per request, slow DB/ORM queries, no CDN, redirect chains (each hop is a full round trip), cold serverless starts | cache HTML (ISR/`s-maxage`, technical-seo.md §13); profile server time; CDN close to users; link straight to the final URL; 103 Early Hints if the host supports it |
| **Load delay** (time until the LCP resource starts downloading) | image only in CSS `background-image`, inserted by JS, `loading="lazy"`, `data-src` lazy libraries, on another origin without `preconnect`, behind a carousel script | LCP image as `<img>` in server HTML; `fetchpriority="high"` (Next `<Image priority>`/`preload`); `<link rel="preload">` for CSS backgrounds; `preconnect` to an image CDN; never lazy above the fold |
| **Load duration** | oversized file, JPEG/PNG, no `srcset`/`sizes` so phones get the desktop image, no compression, slow host | WebP/AVIF, `sizes` matching the layout, slot-sized files, image CDN or pre-converted files (technical-seo.md §15) |
| **Render delay** (downloaded but not painted) | render-blocking CSS/JS in `<head>`, web font hiding text (text LCP), client-side rendering or hydration before content shows, A/B-test anti-flicker snippet hiding `<body>`, cookie banner becoming the LCP element | inline critical CSS / smaller global CSS, `defer`/`async` scripts, `font-display: swap`, server-render the LCP content, remove anti-flicker hiding, render the banner small and fixed so it isn't the largest element |

Hero from a CSS background to a discoverable, prioritized image (Next.js):

```tsx
// components/Hero.tsx — Server Component; the parent has position: relative and a fixed aspect-ratio
import Image from 'next/image'

export function Hero({ src, alt }: { src: string; alt: string }) {
  return (
    <div style={{ position: 'relative', aspectRatio: '16 / 9' }}>
      <Image src={src} alt={alt} fill priority sizes="100vw" style={{ objectFit: 'cover' }} />
    </div>
  )
}
```

`priority` emits the preload and `fetchpriority="high"` and disables lazy loading (newer Next.js
versions also accept `preload`). If the image must stay in CSS, preload it with
`<link rel="preload" as="image" imagesrcset="…" imagesizes="…" fetchpriority="high">` or
`ReactDOM.preload()`.

- Text LCP (an H1 or paragraph) has no load subparts: TTFB + render delay only. Fix fonts and
  blocking resources, not images.
- A hero video: the `poster` image is the LCP candidate — treat it as the LCP image.
- An LCP element that differs between lab and field (e.g. cookie banner in the field, hero in the
  lab) is common; take the field one from RUM or CrUX resource type.

## 5. INP: the three phases

INP = the slowest interactions (≈ p98 per visit) from click/tap/key to the next frame. Each
interaction = input delay + processing time + presentation delay.

| Phase | Typical causes | Fixes |
|---|---|---|
| **Input delay** (main thread busy when the user taps) | hydration of a large page, third-party scripts executing, timers/polling, long tasks right after load | less JS on the page (§7); third parties after interaction/idle; split long tasks; React: Server Components by default, `"use client"` only at interactive leaves |
| **Processing** (event handlers run) | one handler does everything (filter + fetch + analytics + re-render of a big list), synchronous `localStorage`/JSON on big data, forced reflow (read layout after write) | paint the visible response first, then yield and do the rest; `startTransition`/`useDeferredValue` for non-urgent updates; debounce text input; memoize so a filter click doesn't re-render the whole tree; batch DOM reads before writes |
| **Presentation delay** (rendering the next frame) | very large DOM (thousands of nodes: mega-menus, long lists, hidden tabs), expensive CSS (big `box-shadow`/`filter` areas), layout of the whole page | virtualize long lists; `content-visibility: auto` on off-screen sections; keep the DOM small; avoid animating layout properties |

Yielding to the main thread inside a handler:

```ts
// Let the browser paint the click response before the heavy part runs
export const yieldToMain = (): Promise<void> =>
  (globalThis as any).scheduler?.yield
    ? (globalThis as any).scheduler.yield()
    : new Promise((resolve) => setTimeout(resolve, 0))

async function onFilterClick(value: string) {
  setActive(value)          // visible feedback first
  await yieldToMain()
  applyFilter(value)        // heavy work in a later task
  track('filter', value)    // analytics never blocks the paint
}
```

- Server-rendered menus are an SEO requirement (technical-seo.md §14) and a DOM-size cost. Keep
  the menu in HTML and make it cheap: a Server Component (not hydrated; open/close by CSS or a tiny
  client toggle), plain `ul > li > a`, no repeated inline SVG, closed panels `display: none`, and
  one copy — a desktop mega-menu plus a mobile drawer often render the same links twice. How deep
  the menu goes is an information-architecture decision for the SEO owner, not a speed fix; if
  depth is cut, deeper categories must stay linked from their parents and breadcrumbs (crawl
  before and after, no orphans).
- Catalog filters: whether a filter click is a URL navigation or client state decides both the
  INP fix and indexing (`catalog-and-ecommerce.md` §6). Either way, show the selected state at
  once and update the grid in a transition.
- Lab has no INP. Use TBT as a load-time proxy, then reproduce the slow interaction found by RUM
  in DevTools Performance (with CPU 4× throttling).

## 6. CLS: what moves

| Cause | Fix |
|---|---|
| Images, video, iframes without dimensions | `width`/`height` or `aspect-ratio` on every one |
| Ads, embeds, review/map widgets injected later | reserve the slot with `min-height` sized to the usual creative; never collapse an empty slot after load |
| Banners inserted above content (cookie, promo, "app available") | overlay with `position: fixed` (bottom), or reserve their space in server HTML |
| Web font swap changes text size | self-hosted font + fallback metrics (`size-adjust`, `ascent-override`); `next/font` does this automatically; preload the main font file |
| Client-only parts that change height after hydration (auth-dependent header, geo/currency switch, "recently viewed") | render a placeholder of the final size on the server, or the same markup server- and client-side |
| Animations of `top`/`left`/`height`/`margin` | animate `transform`/`opacity` only |
| Skeletons smaller than the content they stand for | skeleton = final size |

- Field CLS includes shifts during scrolling and after clicks (infinite lists, accordions that
  push content). Lab CLS sees only load; use RUM `largestShiftTarget` for the rest.
- Back/forward cache restores pages instantly and with no shifts — keep pages bfcache-eligible:
  no `unload` listeners, no `Cache-Control: no-store` on HTML (technical-seo.md §13), close open
  connections (WebSocket) on `pagehide`. Lighthouse reports failures as "Page prevented
  back/forward cache restoration".

## 7. JavaScript and third-party scripts

**Inventory first:** list every third-party tag (tag manager and everything inside it, analytics,
pixels, chat, A/B testing, heatmaps, consent, reviews, maps, video). For each: who needs it, on
which pages, can it wait until interaction or idle. Tags nobody can name an owner for get removed.

- Load order: content → consent banner (small) → analytics after consent → everything else on
  idle or on interaction. Next.js: `<Script strategy="afterInteractive">` for analytics,
  `"lazyOnload"` for chat and widgets; never `beforeInteractive` for marketing tags.
- **Facades:** chat widgets and YouTube/Vimeo embeds as a static button/thumbnail that loads the
  real thing on click (saves hundreds of KB to MBs on every page). Maps: static image + link, or
  the iframe with `loading="lazy"` below the fold.
- **A/B testing anti-flicker** (hide the page until the test script answers) adds its timeout to
  LCP for every visitor: test server-side (variant assigned in middleware, kept in a cookie) or
  remove the hiding snippet. Meanwhile load the tool and its snippet only on pages with a running
  test.
- Tag manager: limit triggers to the pages that need each tag; one container, not one per vendor.

**Own bundle:**
- Server Components / server-rendered HTML by default; client components at the leaves. A
  `"use client"` at a layout ships the whole subtree as JS.
- `dynamic(() => import(...))` for heavy interactive parts below the fold or behind a click
  (galleries, comparison tables, rich editors, charts).
- Remove legacy polyfills and transpilation for old browsers (modern `browserslist`), duplicate
  libraries (two date or icon libraries), whole-library imports (`lodash`, icon packs).
- Check with a bundle analyzer (`@next/bundle-analyzer`); compare the first-load JS per route
  before and after.
- Text resources compressed (Brotli or gzip), served over HTTP/2+, hashed assets `immutable`.

## 8. Lighthouse findings → fix

Titles as shown in recent Lighthouse/PSI ("insights"); older versions use the names in brackets.

| Finding | Metric | Fix (section) |
|---|---|---|
| LCP breakdown | LCP | fix the largest subpart (§4) |
| LCP request discovery [Preload LCP image; Largest Contentful Paint image was lazily loaded] | LCP | LCP image in HTML, `fetchpriority="high"`, not lazy (§4) |
| Document request latency [Reduce initial server response time; Avoid multiple page redirects; Enable text compression] | LCP, FCP | cache HTML, fix redirects, compress (§4, technical-seo.md §13) |
| Render blocking requests [Eliminate render-blocking resources] | LCP, FCP | critical CSS, `defer` scripts, fewer/smaller stylesheets (§4) |
| Network dependency tree [Avoid chaining critical requests] | LCP | preload/preconnect what the chain waits for; flatten CSS→font→image chains |
| Improve image delivery [Properly size images; Serve images in next-gen formats; Efficiently encode images] | LCP | WebP/AVIF, `sizes`, slot-sized files (§4) |
| Font display [Ensure text remains visible during webfont load] | LCP, CLS | `font-display: swap`, self-host, fallback metrics (§6) |
| Use efficient cache lifetimes [Serve static assets with an efficient cache policy] | repeat-visit LCP | `immutable` for hashed assets (technical-seo.md §13) |
| Layout shift culprits [Avoid large layout shifts; Image elements do not have explicit width and height] | CLS | §6 |
| Reduce unused JavaScript; Legacy JavaScript; Duplicated JavaScript | INP (TBT), LCP | §7 own bundle |
| Minimize main-thread work; Reduce JavaScript execution time; Avoid long main-thread tasks | INP (TBT) | §5 input delay, §7 |
| 3rd parties [Reduce the impact of third-party code] | INP, LCP | §7 inventory, facades |
| Forced reflow | INP | batch layout reads before writes (§5) |
| Optimize DOM size [Avoid an excessive DOM size] | INP, CLS | §5 presentation delay |
| Page prevented back/forward cache restoration | field LCP, CLS | §6 bfcache |

## 9. The recommendations report

When asked for a speed audit or recommendations, the output is this, in this order:

1. **Field status** — one table: template × device × LCP / INP / CLS p75 with "good / needs
   improvement / poor", the source (URL-level CrUX, origin fallback, Search Console group, RUM)
   and the date. If there is no field data, say so and mark everything after it as lab-based.
2. **Ranked fixes** — one table, most impact first:

   | # | Template(s) | Metric | Evidence | Cause | Fix | Effort | Check |
   |---|---|---|---|---|---|---|---|
   | 1 | all | LCP mobile 3.4 s | LCP breakdown: load delay 1.6 s; hero is a CSS background | LCP image not discoverable | `<Image priority>` in `components/Hero.tsx` instead of `background-image` | S | PSI lab LCP; CrUX p75 in 28 days |

   Evidence = a measured value (finding + number), not a general tip. A cause the client only
   described ("filter click re-renders the grid") is marked "reported, to confirm" with the
   measurement that confirms it. Fix = a concrete change
   (file/component/setting when the code is available). Effort S/M/L.
3. **Not worth doing now** — lab findings that don't affect a failing field metric, with one line why.
4. **What not to expect** — field data needs up to 28 days to reflect a fix; CWV is a minor
   ranking signal next to relevance.

## 10. After the fix: verify

- Lab right after deploy: PSI/Lighthouse on the same URLs, 3–5 runs, median vs the baseline median.
- Field: CrUX p75 is a 28-day rolling window — the full effect shows after ~4 weeks;
  `queryHistoryRecord` shows the trend weekly. RUM shows it within days.
- Search Console → Core Web Vitals → the issue → "Validate fix" starts a 28-day monitoring of the
  group.
- Confirm the fix reached production (a header or asset hash on the live URL) before measuring;
  a cached CDN or old container gives "no effect" (technical-seo.md §18).

## 11. Common mistakes

| Mistake | Consequence | Correct |
|---|---|---|
| Reporting the Lighthouse score as the outcome | 90+ in the lab, field still "poor"; Search Console unchanged | report field p75 per template |
| Measuring `next dev` or localhost | phantom LCP and "unused JS" from dev tooling | production build on the live URL |
| Comparing single lab runs | ±20% noise reads as a win or a regression | median of 3–5 runs |
| Auditing only the home page | the failing template (cards, articles) is never seen | one URL per template, mobile + desktop |
| Generic tip list ("use a CDN, minify JS") | nothing tied to a measured cause; owner can't prioritize | evidence → cause → fix, ranked (§9) |
| `loading="lazy"` on every image, including the hero | LCP waits for layout + scroll check | eager + `fetchpriority="high"` for the LCP image |
| Chat/YouTube embedded directly | hundreds of KB of JS on every visit, INP and LCP worse | facade, load on click |
| Anti-flicker snippet from an A/B tool | page hidden for its timeout on every visit | server-side tests or no hiding |
| Removing server-rendered content or the menu to "speed up" | pages lose indexable text and links | keep content in HTML; cut JS, not content |
| Promising rankings from a speed fix | broken trust when positions don't move | CWV is a tie-breaker; say so |
