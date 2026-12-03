# Search Console data: free export, API, caveats, analysis recipes

How to get Google Search Console performance data for free, what in it misleads, and six recipes that
turn it into a short list of actions. Setup of the property itself: technical-seo.md §16.
**Source:** API mechanics from Google's documentation (verified 2026-12-03); recipes adapted from public
SEO practice, not production-measured here — thresholds are starting points, tune them per site.
**Free only:** the Search Console UI and API cost nothing. Don't route the owner's data through paid
connectors or SaaS dashboards.

## Contents
1. Getting the data
2. Caveats that change conclusions
3. Recipes
4. Output contract
5. Common mistakes

---

## 1. Getting the data

### Tier 0 — the UI export (no setup, any site)
Performance → Search results → set dates, search type and filters → **Export** (CSV, Google Sheets or
Excel). Query and page come as **separate tables** (no query × page pairs) and the tables are capped to
the top rows. Enough for a small site and a first look; "Compare" mode gives two periods side by side.
Ask the owner for the export when nothing else is set up — never for their Google password.

### Tier 1 — Search Analytics API (free, one-time setup in the owner's Google Cloud project)
1. Google Cloud console → a project → enable **Google Search Console API**.
2. Credentials, one of:
   - **OAuth as the owner:** create an OAuth client of type *Desktop app*, download `client_secret.json`, then
     ```bash
     gcloud auth application-default login --client-id-file=client_secret.json \
       --scopes=https://www.googleapis.com/auth/webmasters.readonly,https://www.googleapis.com/auth/cloud-platform
     ```
   - **Service account:** create one, add its e-mail in Search Console → Settings → Users as a
     *Restricted* user; get tokens with the `google-auth` library.
3. Keep `client_secret.json`, service-account keys and tokens outside the repo (`.gitignore` is not
   enough — they end up in backups and screenshots). Read-only scope only.

```bash
SITE='sc-domain:example.com'                       # or 'https://www.example.com/' for a URL-prefix property
ENC=$(printf %s "$SITE" | jq -sRr @uri)
TOKEN=$(gcloud auth application-default print-access-token)
start=0; : > gsc.jsonl
while :; do
  body=$(jq -nc --arg s 2026-08-01 --arg e 2026-11-28 --argjson r "$start" \
    '{startDate:$s, endDate:$e, dimensions:["query","page"], type:"web",
      dataState:"final", rowLimit:25000, startRow:$r}')
  resp=$(curl -s -X POST "https://searchconsole.googleapis.com/webmasters/v3/sites/$ENC/searchAnalytics/query" \
    -H "Authorization: Bearer $TOKEN" -H 'Content-Type: application/json' -d "$body")
  n=$(jq '.rows | length' <<<"$resp")
  [ "$n" -gt 0 ] 2>/dev/null || { jq -e '.error' <<<"$resp" >/dev/null && echo "$resp" >&2; break; }
  jq -c '.rows[]' <<<"$resp" >> gsc.jsonl          # {keys:[query,page], clicks, impressions, ctr, position}
  start=$((start + 25000))
done
```

- A 403 mentioning a quota project: `gcloud auth application-default set-quota-project <project-id>`.
- `rowLimit` max 25 000, page with `startRow`. Google returns at most ~50 000 rows per day per search
  type — for large sites pull **one day per request** and concatenate.
- `dataState: "final"` excludes fresh, still-changing data (the last ~2–3 days).
- `ctr` in the API is 0–1 (the UI shows %). `position` is the average of the topmost position.
- Get **totals with a separate request without `query`/`page` dimensions** — summed rows are smaller
  (§2, anonymized queries).
- Search Console keeps 16 months. For year-over-year history beyond that, save monthly pulls.
- **URL Inspection API** (`POST https://searchconsole.googleapis.com/v1/urlInspection/index:inspect`,
  body `{"inspectionUrl": "...", "siteUrl": "..."}`): 2 000 requests/day and 600/min per site. Inspect a
  sample per template, not the whole site.

**Hand-off:** the owner (or whoever they grant read access) exports or runs the pull; the analyst
receives the export ZIP/CSV or `gsc.jsonl` plus the property name, search type and date range used.

**What each tier supports:**

| Recipe | Tier 0 (UI export) | Tier 1 (API) |
|---|---|---|
| R1 striking distance | approximate: query table; find the ranking page by filtering that query in the UI | full (query × page) |
| R2 CTR gap | approximate: query table, two exports of consecutive periods for stability | full (weekly query × page) |
| R3 cannibalization | per query only, by hand (filter the query → Pages tab) | full |
| R4 decay | full: Pages tab in Compare mode | full |
| R5 traffic drop | full: Dates, Devices, Countries, Pages, Search appearance tabs | full |
| R6 brand split | approximate: query table + regex filter in the UI | full |

## 2. Caveats that change conclusions

- **Anonymized queries.** Rare queries are omitted from rows that include `query` — often a large share
  of clicks on long-tail sites. Share = 1 − (Σ clicks of query rows / total clicks). Any "total" computed
  by summing query rows, and any brand share, is a floor.
- **Logging error 2025-05-13 → 2026-04-27:** impressions (and therefore CTR and position) were misreported;
  clicks were not affected ([data anomalies](https://support.google.com/webmasters/answer/6211453)).
  Across that boundary compare **clicks only**.
- Check the same page for later anomalies before blaming the site for a step in the chart.
- **Average position is impression-weighted.** A page entering new low positions for new queries lowers
  its average while gaining traffic. Segment by query before reading position trends.
- **AI Overviews / AI Mode** count impressions too; a CTR drop at a stable position may be a SERP change,
  not a worse snippet (ai-search.md §6).
- Domain property vs URL-prefix: numbers differ (subdomains, protocols). State which one you used.
- Dates are in Pacific Time; daily data near the edges of a range is partial.

## 3. Recipes

Each recipe: input → rule → action. Exclude brand queries unless stated (brand regex from the owner:
name, misspellings, product names).

### R1. Striking distance — pages close to the top
- **Input:** query × page, last 3 months.
- **Rule:** average position 4–20, impressions above the site's median for such rows (small sites: ≥ 100),
  the page is the one that should rank for that query.
- **Action:** improve **the existing page** for that query: Title/H1 alignment with the query intent, a
  section that answers it, internal links from strong related pages with a descriptive anchor. Not a new
  page (that is cannibalization by design).

```bash
jq -s '[ .[] | {q:.keys[0], page:.keys[1], clicks, impressions, pos:.position}
  | select(.pos >= 4 and .pos <= 20 and .impressions >= 100) ] | sort_by(-.impressions) | .[:50]' gsc.jsonl
```

### R2. CTR gap at a stable position
- **Input:** query × page, weekly data for the last 8 weeks.
- **Rule:** position stable (weekly range ≤ 1), CTR below the **site's own** median CTR for that position
  bucket (1, 2, 3, 4–5, 6–10), computed from this site's non-brand data — no external CTR curves.
- **Upper bound** = impressions × (median CTR − actual CTR). Label it "upper bound if the snippet matched
  the site median" — **never a forecast**.
- **Action:** rewrite Title/description for the intent, check rich-result eligibility, look at the live SERP
  (AI Overview, ads, video) before blaming the snippet.

### R3. Cannibalization — several URLs for one query
- **Input:** query × page (and query × page × date for the check).
- **Rule:** a non-brand query where ≥ 2 URLs each get ≥ 20% of its impressions over the period.
  Confirm with the daily view: Google alternating between URLs is the real signal.
- **False positives:** sitelinks (home + sections on brand queries), hreflang locale versions, http/www or
  slash variants (that's a canonical-host bug — technical-seo.md §1), pages that genuinely serve different
  intents.
- **Action:** merge into one page + 301 (safe-rollout.md), or differentiate intent (Title, H1, content), and
  point internal links for that topic to one URL.

### R4. Content decay
- **Input:** page, last 3 months vs the same 3 months a year earlier (seasonality); if no history, vs the
  previous 3 months.
- **Rule:** click loss > 50% severe, 20–50% moderate; rank by **absolute** clicks lost, not percent.
  A year-ago period inside 2025-05-13…2026-04-27 → compare clicks only (§2).
- **Diagnose before acting:** position down (competition, quality, or a technical change) vs impressions
  down at the same position (demand) vs CTR down (SERP change).
- **Action, one per page:** refresh facts and dates (only with real changes — content-and-agency.md),
  consolidate with a sibling, retarget to the intent the page now gets, add internal links, or retire
  (301 to the best match, or 410).

### R5. Traffic drop diagnosis — in this order
1. **Data artifact?** Which number dropped: Search Console clicks or analytics sessions? Analytics
   only → tracking, tag or consent change. Then §2 anomalies, property switched.
2. **Date the break** on daily clicks; note the exact day. A one-day step points to a site change; a
   slide over 1–2 weeks fits an algorithm update rolling out. Compare year over year for seasonality.
3. **Manual actions and Security issues** reports in Search Console — rare, decisive, checked in a minute.
4. **Segment:** device, country, search type, page template, brand vs non-brand, search appearance.
5. **Site change on that date:** deploys, migrations, robots.txt, noindex, canonicals, status codes,
   redirects (safe-rollout.md post-checks; the Pages report).
6. **Google update** within ±14 days ([Search Status Dashboard](https://status.search.google.com/)) —
   a hypothesis to test against the segments, never proof on its own.
7. **Demand and SERP:** impressions down at a stable position → fewer searches, not a site problem;
   CTR down at a stable position → SERP features (AI Overviews, ads) took clicks.

**If a site change caused it:** fix at the source, verify with curl and URL Inspection; recovery follows
recrawling (days to weeks). **If an update is the remaining explanation:** there is no technical quick
fix. Compare the pages that lost with the pages now ranking for the same queries, then improve, merge
or retire weak pages; no rushed site-wide changes. Recovery, if any, usually shows at later updates —
say so instead of promising a date.

### R6. Brand vs non-brand
- Split clicks by the owner's brand regex. Because anonymized queries never appear in rows, the brand
  share is a floor. Report non-brand clicks as the SEO trend line; brand reflects marketing.

## 4. Output contract

Findings go into [../assets/audit-report-template.md](../assets/audit-report-template.md). For data
findings, every number carries its source:

| # | Recipe | Query / page | Evidence (metric, value, date range, property, tier) | Action | Effort | Upper bound (if any) | Verify: what and when |
|---|---|---|---|---|---|---|---|

- 5–8 actions, ranked by clicks at stake; the rest in an appendix.
- Measured numbers and estimates are visibly different; estimates say "upper bound".
- Each action names its recheck: the same query after 4–6 weeks (`dataState: final`), same filters.

## 5. Common mistakes

| Mistake | Consequence | Correct |
|---|---|---|
| Summing query rows as "total clicks" | traffic understated, brand share overstated | totals from a request without query/page |
| Comparing impressions across 2025-05-13…2026-04-27 | phantom growth or decline | compare clicks across that window |
| Reading average position of a page as one number | "position dropped" while traffic grows | segment by query |
| Creating a new page for a striking-distance query | two pages split the query | improve the ranking page (R1) |
| Promising "+N clicks" from a CTR fix | forecast presented as data | upper bound, labelled (R2) |
| Blaming a Google update because the dates match | real cause (deploy, noindex) missed | R5 order, update is a hypothesis |
| Inspecting every URL via the API | quota exhausted in a day | sample per template |
| Asking for the owner's Google login | security and trust problem | UI export, or OAuth/service account they grant |
