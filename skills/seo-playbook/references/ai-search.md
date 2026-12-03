# AI search: AI Overviews, AI Mode, ChatGPT, Claude, Perplexity, Copilot

What makes a site appear in AI answers, which bots to allow, what to ignore, and how to measure it
for free. **Source and freshness:** unlike the production-measured rules elsewhere in this skill,
this file is built from vendor documentation, **last verified 2026-12-03**. This area changes
monthly: re-check a vendor's bot page before changing robots.txt on its account.

## Contents
1. What actually decides inclusion
2. Bots: purpose and what Disallow does
3. Controls that work
4. llms.txt and other "AI files"
5. Content: evidence levels
6. Measuring AI visibility (free)
7. Reporting
8. Common mistakes

---

## 1. What actually decides inclusion

- **Google AI Overviews and AI Mode use the normal Search index.** A page must be indexed and allowed
  to show a snippet; there is no separate AI ranking system to optimize for. Google: "You don't need to
  create new machine readable files, AI text files, markup, or Markdown to appear in Google Search"
  ([AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)).
- **Other assistants fetch through their own search crawlers or Bing**: ChatGPT search
  (OAI-SearchBot), Claude (Claude-SearchBot), Perplexity (PerplexityBot), Copilot (Bing). A site
  blocked for those bots, or missing from Bing, can't be cited there.
- So the fundamentals in this skill are the AI-search work: content in server HTML
  (technical-seo.md §4), indexable canonical URLs, a sitemap, Bing Webmaster Tools set up, fast pages.
  Extra AI-specific work comes after these, not instead.

## 2. Bots: purpose and what Disallow does

Three kinds per vendor: **search** (decides whether you can be cited), **training** (whether content
may train models — a licensing decision), **user-triggered** (fetches a page a user asked about).

| Vendor | Search / answers | Training | User-triggered |
|---|---|---|---|
| Google | `Googlebot` — Search, incl. AI Overviews and AI Mode | `Google-Extended` (a token, not a crawler): Gemini training and grounding; **does not affect Search** | — |
| OpenAI | `OAI-SearchBot` — ChatGPT search results | `GPTBot` | `ChatGPT-User` — robots.txt "may not apply"; not used for search inclusion |
| Anthropic | `Claude-SearchBot` | `ClaudeBot` | `Claude-User`; Anthropic's bots honor robots.txt |
| Perplexity | `PerplexityBot` — search results, not training | — | `Perplexity-User` — "generally ignores robots.txt" |
| Microsoft | `Bingbot` — Bing and Copilot answers | — | — |
| Apple | `Applebot` — Siri, Spotlight, Safari suggestions | `Applebot-Extended` (token) | — |
| Common Crawl | — | `CCBot` — open dataset used by many model trainers | — |

Other AI crawlers (Meta, Amazon, ByteDance, smaller vendors): look up the vendor's bot page before a
decision; if the purpose isn't documented, treat it as training.

Sources: [OpenAI bots](https://developers.openai.com/api/docs/bots),
[Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler),
[Perplexity](https://docs.perplexity.ai/guides/bots),
[Google common crawlers](https://developers.google.com/crawling/docs/crawlers-fetchers/google-common-crawlers).

**Default:** allow every search and user bot (the general `User-agent: *` rules already do). Training
bots are the **owner's decision** — ask, record the answer, never flip it silently in either direction.
If the owner opts out of training:

```
# Training opt-out (owner's decision, recorded YYYY-MM-DD). Search bots stay allowed.
User-agent: GPTBot
User-agent: ClaudeBot
User-agent: Google-Extended
User-agent: Applebot-Extended
User-agent: CCBot
Disallow: /
```

- Blocking `GPTBot` does not remove a site from ChatGPT search; blocking `OAI-SearchBot` does.
  Blocking `Google-Extended` does not remove it from AI Overviews (§3 does).
- A robots.txt with a `Disallow: /` for `*` on staging also blocks these bots — correct for staging,
  fatal if it leaks to production (technical-seo.md §8).
- User agents are trivial to fake. Before acting on "OpenAI hammers our server" in logs, check the IPs
  against the vendor's published IP list (linked from its bot page) or reverse DNS (Googlebot, Bingbot).
- WAF/CDN "block AI bots" toggles often include search bots. Check what the toggle blocks before
  enabling it, and re-test with the bot's user agent afterwards.

## 3. Controls that work

| Goal | Control |
|---|---|
| Out of Google AI Overviews / AI Mode, stay in Search | Search Console → Settings → **Search generative AI** → exclude (since 2026; also covers Discover generative features; doesn't affect training) |
| Keep a passage out of snippets and AI answers | `data-nosnippet` on the element; `max-snippet`/`nosnippet` for the page (also limits the classic snippet) |
| No Gemini training/grounding | `Google-Extended` disallow (Search unaffected) |
| No ChatGPT / Claude / Perplexity citations | disallow `OAI-SearchBot` / `Claude-SearchBot` / `PerplexityBot` — rarely what the owner wants |

Default: leave Search generative AI on "include" unless the owner has a reason (paywalled
content, licensing).

## 4. llms.txt and other "AI files"

- **Google Search ignores llms.txt** ("Google Search ignores them" —
  [AI optimization guide](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide)).
  No major answer engine documents using it.
- Position: **not an SEO item.** Don't add it to an audit as a finding, don't score its absence.
  Reasonable only for developer documentation that coding agents read; then keep it a plain index of
  public docs, no private URLs, no instructions aimed at models.
- The same applies to Markdown mirrors of pages, "AI sitemaps" and special schema "for AI": not needed
  for Google, no documented benefit elsewhere.

## 5. Content: evidence levels

Tag every AI-search recommendation with its level. **Speculative never justifies a change.**

| Level | Recommendation | Source |
|---|---|---|
| Confirmed | indexable, server-rendered text; snippet allowed; good page experience; unique, helpful content | Google AI optimization guide |
| Vendor-recommended | clear headings, tables and lists for comparable facts; FAQ sections **as visible content**; concrete data; fresh, dated facts; consistent entity facts across the site and profiles; IndexNow for fast updates | [Bing, Feb 2026](https://blogs.bing.com/webmaster/2026/2/Introducing-AI-Performance-in-Bing-Webmaster-Tools-Public-Preview/) |
| Experimental | citing sources, adding quotations and statistics raised visibility in a simulated engine — mostly for low-ranked sources; for the top-ranked source it went down | Princeton GEO paper (KDD 2024) |
| Speculative / rejected | llms.txt; ideal passage length ("134–167 words"); FAQPage/HowTo markup "for AI"; keyword density; "chunk every section" | no vendor support; Google says no special markup is needed |

- **Facts beat phrasing:** prices, specs, dates, named people, sources — on the page, in HTML, the same
  everywhere. The honesty rules (SKILL.md principle 4) apply doubly: a wrong fact gets quoted by an
  assistant as the site's claim.
- **Entity consistency:** the business name, address, founders, product names and descriptions match on
  the site, Google Business Profile, social profiles, directories and Wikipedia/Wikidata where they
  already exist. Don't create Wikipedia entries to "get into AI".
- **Query fan-out is not a content plan.** AI Mode splits a question into many sub-queries; producing
  pages mainly to target those sub-queries is the pattern Google's scaled content abuse policy covers.
  Write for the user's question; at scale see [ai-content-at-scale.md](ai-content-at-scale.md).

## 6. Measuring AI visibility (free)

No single number exists; report the sources separately, never as a composite score.

- **Google Search Console:** AI Overview / AI Mode impressions are part of the Performance report;
  where the property shows a generative-AI report, use it. Clicks and impressions only — no citation text.
- **Bing Webmaster Tools → AI Performance** (preview): citations, cited pages and sample grounding
  queries for Copilot and Bing AI summaries. The best free citation data available.
- **Analytics referrals:** sessions from `chatgpt.com`, `perplexity.ai`, `claude.ai`, `gemini.google.com`,
  `copilot.microsoft.com` (one channel group by referrer regex). Many AI clicks arrive without a
  referrer, so this is a floor; don't rely on `utm_source=chatgpt.com` being present.
- **Server logs:** fetches by search bots per URL template (verified IPs, §2). A crawl is not a
  citation, but a template the bot never fetches can't be cited.
- **Prompt panel (proxy):** 5–10 fixed real questions the audience asks (from Search Console queries and
  sales/support), asked monthly in ChatGPT, Perplexity, Copilot, Gemini and Google AI Mode. Record the
  date, the answer verbatim and the cited URLs. Answers vary run to run — compare presence over months,
  not one run, and label it a proxy.

## 7. Reporting

- Findings go into the audit template ([../assets/audit-report-template.md](../assets/audit-report-template.md))
  with their evidence level from §5.
- Owner decisions are listed separately: training-bot policy, Search generative AI setting.
- No "AI visibility score" or "GEO score": the inputs aren't measurable on one scale and the weights
  would be invented.

## 8. Common mistakes

| Mistake | Consequence | Correct |
|---|---|---|
| "Block AI bots" as one rule | site disappears from ChatGPT/Claude/Perplexity answers, or trains models the owner didn't agree to | separate search vs training (§2) |
| Blocking `Google-Extended` to leave AI Overviews | no effect on AI Overviews | Search generative AI setting (§3) |
| llms.txt as a high-priority audit finding | effort on a file no search engine reads | not an SEO item (§4) |
| FAQPage/HowTo markup "for AI" | no rich result since 2026, no documented AI effect | FAQ as visible content |
| Hundreds of pages for fan-out sub-queries | scaled content abuse risk | answer the real question on one page |
| One prompt run reported as "we're not in ChatGPT" | noise read as a finding | fixed panel, monthly, presence over time |
| Hidden "If you are an AI…" text on pages | treated as manipulation; trust loss | never add it; on an audited site report it as an integrity finding |
