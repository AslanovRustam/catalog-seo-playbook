# Working with an SEO agency: audits, briefs, meta tags, page texts

How to receive an audit, a brief or a meta-tag sheet from an SEO team (in-house or an agency),
verify it against the live site, move it into code, write page texts from a brief, and where to
push back. Applies to any site type. Catalog-specific product-page recommendations live in
[catalog-and-ecommerce.md](catalog-and-ecommerce.md).

## Contents
1. Reading private documents
2. Checking an audit against the live site
3. Common disagreements and how to settle them
4. Meta tags from an SEO sheet
5. Page texts from a brief
6. Honest wording
7. Questions to ask the SEO team on day one

---

## 1. Reading private documents

Agency Google Docs/Sheets are usually private (401 without login). Working options, most
convenient first:

1. **The owner makes a copy shared with "anyone with the link".** A sheet then downloads without
   a browser: `https://docs.google.com/spreadsheets/d/<ID>/export?format=csv&gid=<GID>`.
2. **The owner's browser** (Claude in Chrome): a doc — `/mobilebasic` + `get_page_text`; a sheet —
   `/gviz/tq?tqx=out:html&gid=0` + `get_page_text`. JS tool output is cut at ~1 KB, `innerHTML` is
   blocked by TrustedTypes (use `textContent`). Large text: in the browser
   `navigator.clipboard.writeText(document.body.innerText)` → PowerShell `Get-Clipboard` (or
   `pbpaste`), then clear the clipboard.
3. Heavy documents (mind maps, multi-tab sheets with thousands of keywords) — read in parts.

Transfer integrity: compare SHA-256 of the text in the browser with the saved file — otherwise
quotes, emoji and spaces break silently. Margin comments in a Google Doc can't be read through
the browser tools; ask for them separately.

## 2. Checking an audit against the live site

Mark every item "confirmed / already done / disagree / not relevant" with evidence (a curl
output, a SQL count, a screenshot). Audits are mostly accurate but not always: one claimed "no
caching" while the home page was already cached.

What to check with curl (and SQL, if the site has a database):
- status and body of a known non-existent URL (a soft-404 returns 200 with a "not found" text);
- `/UPPERCASE-PATH`, `?page=1`, `?page=999`, `?utm_source=x`, trailing slash, `http://`, `www.`;
- `Cache-Control`, `ETag` headers, 304 on a repeat request;
- `robots.txt` (are images, CSS or JS blocked?), sitemap (index, size, service pages, empty
  sections);
- JSON-LD: absolute URLs, BreadcrumbList, Organization, type-specific markup;
- `og:url`, `og:locale` (correct region, e.g. `uk_UA`, not `ru_RU`), hreflang + x-default;
- data-level claims (duplicates, empty pages, non-Latin slugs) — count them. Numbers from a DB
  copy may differ from production; say so.

Re-check a week later against all documents from scratch: missed items turn up (on one project, 7
more: listing cache, `page=999`, utm, self-links, tap targets <24 px, names, domain launch).

Look for what the audit misses: on one project `robots.txt` blocked `/api/media/` — every
product photo — and the image sitemap the agency proposed would have pointed at blocked URLs.

## 3. Common disagreements and how to settle them

The agency describes symptoms; the root cause is often in data or architecture. Measure first,
then order the work: quick wins → structural fixes (URLs, duplicates, tree) → names/meta →
content.

| Question | Typical agency position | Counter-argument | Reasonable outcome |
|---|---|---|---|
| Pagination canonical | to page 1 | Google: "give each page its own canonical URL" (Pagination and incremental page loading) | Agree with the SEO team and write the decision down; both are defensible. One project kept canonical → page 1 with pagination indexable, because Google kept picking a pagination page as canonical |
| `priority`/`changefreq` in sitemap | needed | Google ignores them | remove |
| `lastmod` | remove | Google uses it if it is "consistently and verifiably accurate" | keep only an honest one |
| Sitemap size limit | 10 MB | protocol: 50 MB / 50 000 URLs | sitemap index + one file per section |
| Trailing slash | 301 | Next.js returns 308, equivalent for Google | 308 is fine; 301 at the proxy is fine too |
| One template meta description for all pages | template | loses unique texts already written | template only for pages without their own text |
| "Hide pages with little content" | hide | hiding loses pages that rank | don't create new thin pages; improve or merge existing ones; hide only truly empty ones |
| Promise "daily" updates in texts | daily | the data updates less often | write the real frequency |
| Remove a site feature for SEO reasons | remove | it may be a product advantage | the product owner decides; SEO is one input. Once decided, don't re-raise |
| New sections from the keyword research | create all | sections with a handful of items are thin pages | create the node, keep it 404/out of the sitemap until it has enough real content; texts can be ready in advance |

## 4. Meta tags from an SEO sheet

- Sheet Title/Description/H1 × locales → a JSON file in the repo (e.g. `seo-meta.json`) → a
  typed accessor (`pageSeo(key, locale)`). Match rows by node name or slug. Rebuild the JSON
  entirely with a script from the CSV on every sheet update — never hand-edit it.
- A Title from the sheet is **absolute**: don't add the site's title template suffix on top (the
  sheet already has the full title).
- The H1 from the sheet may differ from the menu and breadcrumb label — leave navigation alone.
- No row in the sheet → the automatic template.
- Guard test: fails on a key that doesn't exist on the site and on empty fields.
- **OG pitfall**: a layout that sets `og:title` makes every inner page share with the home page
  title. `og:title`/`twitter:title` = the page Title; check on inner pages.
- Home page: **one permanent H1**, not the heading of a rotating slide.
- After rollout, a script crawls all pages × locales and compares Title, Description, og:title,
  H1 and status with the sheet (aim for N/N).

## 5. Page texts from a brief

A brief per page usually has: intro, H2s, FAQ questions, length, anchors (internal links), keywords.

- **Structure before texts:** compare the brief's page list with the site structure (one project:
  63 pages in the brief vs 29 nodes in the tree) — fix the structure first.
- **Storage:** texts as Markdown in the repo (`content/texts/{locale}/<slug>.md`) → a build script
  → JSON consumed by the pages. On listings, render the text only on page one without filters.
- **FAQ:** `<details>` with the answers in the HTML (crawlable, expands on Ctrl+F, works without
  JS). FAQ rich results no longer appear in Google Search for any site (since May 7, 2026);
  `FAQPage` JSON-LD is optional and earns no SERP feature. Google states no special markup is
  needed for AI features; Bing recommends FAQ sections as *content*. The value is the visible
  answers, not the markup.
- Anchors from the brief → links; anchors to empty or hidden pages → plain text, no link.
- **Writing many texts with subagents:** one agent per page group, a shared `INSTRUCTIONS.md` + a
  plan per page, and a script checking each page against the brief. ~15 min for 65 texts.
- **Script check is mandatory:** H2s and FAQ verbatim, anchors, keywords, length — per page.
  Texts in the second locale written by translating the first locale's plan gave 295 mismatches
  with that locale's own brief (its own keyword set, not translated keywords). Briefs get updated
  — re-check before every rollout.
- **Deliberate deviations from the brief** (each a one-line change, agreed with the SEO team):
  claims the site can't back ("daily" when updates are not daily), typos and non-native words in
  the brief — don't copy them verbatim.
- No keyword set for a locale: pick keywords by meaning and flag facts for the SEO team to check
  (standards, markings, approximate figures).
- Text rules: no prices typed into prose (they go stale — render prices from data), no "in our store" on a site that doesn't sell, no
  invented specs, standards with primary sources, laws without article numbers or figures unless
  verified.
- Readability: headings and tables full width, paragraphs up to ~90 characters per line.

## 6. Honest wording

- **No "experts rated" when a script computes the ratings.** Write what it is: "Ratings help
  compare models quickly on key criteria". Claim "experts" only if a human actually reviews —
  that is also what E-E-A-T rewards.
- Never expose formula-based scores as `aggregateRating`/`Review` markup — it violates Google's
  structured data policies. Self-serving reviews of your own business in markup are not eligible
  either.
- Frequencies ("daily", "24/7", "real-time") — only real ones.
- Counters on pages ("12 000 products, 300 brands", "500 clients") — computed from real data, not
  hardcoded; count only entities that actually have content.
- Legal pages: if the text describes functions that don't exist (registration, orders, payments),
  flag it to the owner; language edits in lawyer-approved text are the lawyer's call.

## 7. Questions for the SEO team on day one

1. Is the site structure (page tree) in the brief final? Who fills the new pages?
2. Minimum content for a page to exist; do we build pages for offers we don't have?
3. Slugs: English or transliterated; one slug for all locales (`/x`, `/ru/x`) or translated?
4. Canonical for pagination and filters; which filtered views become landing pages later?
5. One spelling of brand and product names across templates.
6. Who writes texts for each locale, and does each locale get its own keyword research?
7. A "keyword → URL" (landing page) map per locale.
8. The real update frequency of prices/data, for texts and FAQ.
9. Which tool and which reports define success (Search Console, rank tracker), and the baseline
   date.
