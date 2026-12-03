# SEO audit report template

Fill this in, in this order, for any site audit. The speed part follows performance.md §9, the Search
Console part search-console-data.md §4, AI search ai-search.md §7. Replace `{{…}}`; delete the guidance
lines in italics. No overall score — findings are ranked, not summed.

---

# SEO audit: {{site}} — {{date}}

## 1. Scope and coverage

*What was checked, how, and what was not. Put this first: the reader must know what "no finding" means.*

| Area | Checked how | Coverage | Not checked / limits |
|---|---|---|---|
| Hosts, redirects, status codes | curl on {{N}} URLs, both hosts | {{templates}} | {{e.g. no staging access}} |
| Rendering and HTML content | curl/view-source vs rendered DOM | {{templates}} | |
| Indexing controls, robots, sitemap | {{…}} | | |
| Structured data | Rich Results Test on {{templates}} | | *JSON-LD injected by JS/GTM is invisible to curl* |
| Speed (field data) | PSI/CrUX API, mobile + desktop | {{templates}} | {{URLs without field data}} |
| Search Console data | {{Tier 0 export / Tier 1 API}}, {{property}}, {{date range}} | | {{e.g. no query × page}} |
| On-page and content | Title/H1/description per template, thin or duplicate pages | | |
| Site-type items | checklist from site-types.md (e.g. local: GBP, NAP, location pages; YMYL: authors, credentials) | | |
| AI search | bot rules, Bing AI Performance, prompt panel | | |
| Crawl | {{N}} of ~{{M}} pages | {{partial?}} | *if partial: site-wide counts are lower bounds* |

**Not measured ≠ passed.** Anything not checked appears here, not as a pass below.

## 2. Top findings (max 5)

*Ranked by impact on indexing and organic traffic. One line each, in plain language for a
non-technical reader; detail in §3. If an overall score is requested: give severity counts per area
(e.g. "Indexing: 1 Critical, 2 High") with the coverage table, and track those counts over time —
a single number would need invented weights and can hide one site-wide blocker.*

1. {{finding}} — {{one-line consequence}}
2. …

## 3. Findings

*Severity: **Critical** — blocks indexing or ranking site-wide, or states something false about the
business (wrong price, invented claim). **High** — a template or section loses indexing/traffic.
**Medium** — measurable loss on part of the site. **Low** — hygiene.*

| # | Severity | Template / URL | Finding | Evidence (command or source + date) | Cause | Fix | Where (code / CMS / server-DNS / off-site) | Effort | Depends on | Verify (check that proves it fixed, or falsifies the finding) | Recheck |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | | | | `curl -sI …` → 302, 2026-12-03 | | | | S/M/L | | | {{date}} |

*Evidence is a measured value or a quoted source, never "best practice says". A cause the client only
described is marked "reported, to confirm" with the measurement that would confirm it.*

## 4. Owner decisions needed

*Choices that are the owner's, not the auditor's — with the default and its trade-off.*

- AI training bots: allow or opt out (ai-search.md §2). Default: no change without a decision.
- {{e.g. which of two cannibalizing pages survives}}

## 5. TO CONFIRM

*Facts about the business the audit or the suggested copy depends on, not verifiable from the site:
prices, years, certifications, addresses, team, numbers. Nothing here goes live until confirmed.*

- [ ] {{fact}} — appears on {{page}}, source needed

## 6. Not worth doing now

*Findings checked and deliberately deprioritized, one line why (no effect on a failing metric, tiny
traffic, high effort for low gain).*

## 7. What not to expect

*Honest timing and limits: field speed data needs ~28 days; reindexing takes days to weeks; Search
Console data lags 2–3 days; ranking changes are not guaranteed by technical fixes; AI answers vary
run to run.*

## 8. Appendix

*Remaining findings, raw exports, commands used, list of URLs checked.*
