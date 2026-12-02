# Generating unique content with an LLM at scale

How to produce unique texts for thousands of pages with an LLM (product descriptions,
category/service/location page texts, meta descriptions), in one or several languages, without
locking data errors into search results or tripping spam policies. The numbers are measurements from
one project (a ~35k-product price aggregator, two locales, ~28k cards in the generation pool), not
estimates. Product cards are the running example; the pipeline is the same for any content type.

## Contents
1. When LLM content is fine and when it is a risk
2. Prerequisites: fix the data first
3. Storage, queue and source freeze
4. Style contract
5. Generator input: only facts
6. Validators: full list
7. Dictionary gate
8. Models, quotas, money (measured, not guessed)
9. Manual review of hard entities by subagents
10. Nightly cron
11. Pitfalls

---

## 1. When LLM content is fine and when it is a risk

- **Google judges the content, not the tool.** Its guidance rewards helpful, original content
  regardless of how it is produced. Using automation *primarily to manipulate rankings* violates the
  spam policies.
- **Scaled content abuse** (spam policy since March 2024): many pages generated mainly to rank rather
  than to help users, whether by AI, templates or people. Typical triggers: thousands of near-identical
  pages, text that adds nothing beyond the page's own data, city/service pages where only the place
  name changes (these are also **doorway pages**).
- **Generate only where there are unique facts.** An entity without enough facts for an honest text
  gets no text. A page that has no unique substance at all should not be indexed: `noindex` it, merge
  it into a parent page or canonicalize it to one. Generation does not rescue a thin page; it hides
  the thinness until a core update.
- **Low risk:** product cards with real specs, category texts built from the category's actual
  assortment, service pages with real scope/process/pricing model, location pages with real local facts
  (address, team, hours, service area, local cases), meta descriptions for pages that already have
  substance.
- **High risk:** "best X in {city}" pages with swapped place names, filler texts for empty categories
  or filter combinations, rewritten competitor text, invented reviews, specs or certifications.

## 2. Prerequisites: fix the data first

- **Data first, text second.** The pilot showed that the top entities by traffic potential were
  broken (a "Brand X camera" with 45 offers in a catalog of a different niche; an item named as a
  different product type). A text on top of a wrong name or a merged entity cements the error in the
  index. Measure data quality (see [catalog-and-ecommerce.md](catalog-and-ecommerce.md)) and carve out
  a "clean core" before the first wave. On that project only ~13k of ~28k cards qualified.
- **Do not generate on broken entities**: duplicates, entities that merge different things, names that
  differ between locales, placeholder/test records. Fix them in the data, not in the text.
- **Derive invalidation keys from reliable data.** A rule "the type parsed from the name changed →
  reset the text" wiped 158 finished descriptions; all 156 checked cases were false positives (sources
  machine-translate names; the type derived from the underlying offers had not changed). Decide
  "text is stale" only on a stable signal (structured data, ids, source records); if the signal cannot
  be determined, leave the text alone.
- **Archive finished texts by id** (input + output) outside the DB. It once restored 156 wiped texts
  without regeneration.

## 3. Storage, queue and source freeze

- Fields: `body` (localized), `meta_description` (localized), `generated_at`, `generated_model`,
  `prompt_version`. One set per content type, or a `content_type` column.
- **Queue = `WHERE generated_at IS NULL`.** The pipeline is resumable: interrupt it at any moment and
  nothing is done twice. Measure progress in the DB, not in agent reports (reports overstated growth
  1.6x — they counted overwrites).
- **Freeze the source while generating and after.** An import/re-crawl/sync of existing entities may
  change only volatile fields (price, availability, filling in missing photos). Name, text, slug,
  categories: untouched. Close every path that overwrites text: incremental import, full rebuild (make
  it refuse to run without `--force` when generated texts exist), auto-translation (skip
  `generated_at IS NOT NULL`), CMS bulk edits. See [safe-rollout.md](safe-rollout.md).
- **Priority by business value**, not by id: on an aggregator, traffic and money come from cards with
  3+ shops, then in-stock items; on other sites use impressions from Search Console, revenue or margin.
  A `--min-offers`-style filter only trims the pool; it does not prioritize.
- **Bump `prompt_version` on every rule change**, otherwise old and new texts cannot be told apart when
  regenerating.
- A generated meta description takes precedence over a template meta (e.g. from an agency sheet): apply
  the template only to entities without generated text.

## 4. Style contract

Keep the contract as a file in the repository (template:
[../assets/content-style-contract.md](../assets/content-style-contract.md)). The prompt and every
subagent reference it, and it survives sessions. Key rules, with the measured reason:

| Rule | Why |
|---|---|
| Product card: 2 paragraphs, 5–6 sentences, ~600–900 chars; min 3 sentences | 2–3 sentences is a photo caption; nothing to rank |
| Measure in sentences, not characters | 4 sentences start at ~410 chars; a 450-char floor rejected normal texts |
| Two one-line paragraphs = reject | the model takes "2 paragraphs" literally |
| Write each locale INDEPENDENTLY, not by translation | translating its own text in the same request scored 6/12 vs 9/12; languages leak |
| Body: no site name, no "compare prices"/"buy"/"order", no prices or availability | an identical tail on 27k pages kills uniqueness; prices go stale |
| Meta: 120–170 chars, entity + key differentiator + short hook | it is the snippet; a call to action helps CTR there |
| Varied openings; similar entities in one batch from different angles | otherwise internal near-duplicates (items of one product line) |
| "Conversational expert" tone, a concrete everyday detail instead of an adjective | "in a closed shoe in July your foot overheats within half an hour" beats "unsurpassed comfort" |
| Place in the lineup and "who it suits" | sources lack this; it is why people open the page |
| Facts: exactly what is in the data, no more and no less | see standards below |
| Not enough facts for an honest text → skip | filler is worse than nothing |

**Standards, certificates, codes** (CE, ISO, IP ratings, safety/industry standards): mention only if
present in the input. But add the counterweight "if present — you must name it": without it,
generators stop mentioning even confirmed standards (overcorrection). If sources give conflicting
revisions of one standard, name the standard without the revision. Dimensions, weight, prices, any
numbers without a source: reject.

**Data trust hierarchy:** name / brand / category > structured specs (with a sanity check) > the
source's free text (often about another model, or junk). The strongest witness came later (§5).

## 5. Generator input: only facts

- **Find the strongest witness of what the entity is.** On the aggregator it was `offerNames`: what the
  shops themselves call the product (`json_agg(DISTINCT left(raw_name, 90))`). More reliable than locale
  names, which go stale after rebuilds or are machine-translated, while offers are refreshed on every
  crawl. Adding it raised manual-review yield from ~67% to 89–92%. Rule: an entity is broken only if the
  witnesses themselves disagree. For services or locations the equivalent is the service record, the
  verified business listing, the price list.
- **One explicit data block per locale** ("data for the uk version / for the ru version") plus the line
  "do not carry the name or color from one block to the other". This, not prompt wording, cures locale
  mixing. Cost: nothing — still one request per entity.
- **Facts as one pooled set for all languages**: specs + texts from ALL sources. A generator that read
  only the uk source text saw nothing for 9,231 of 11,903 cards.
- **Clean source text BEFORE generation**: JS widgets, spec tables glued to "Leave a review", menus,
  CSS, ads, cookie banners. Truncate to ~1200 characters.
- **Data threshold.** An agency recommended "fewer than 3 parameters — no description". Do not
  generate new texts below the threshold; do not hide existing ones. The threshold depends on the
  entity type (2 was enough for one category). Enrich the data first: with the raw threshold, ~58% of
  one large category would have had no text.

## 6. Validators: full list

Check every record on write. The collector drops bad records itself instead of rejecting the whole
batch because of one.

1. The id exists and is still in the queue.
2. Lengths per content type (product card: body 250–2500 hard, target 600–900; meta 70–200).
3. No HTML/markdown (unless the content type allows it).
4. Text language = locale (`detectLang` by letter/script ratio). Catches the most dangerous case: a
   whole text in the wrong language. Does not catch mixtures — the dictionary gate (§7) does.
5. No site name.
6. Structure: exactly N paragraphs, ≥ M sentences.
7. **No CTA/sales phrases in the body**: prices, shop, deal, buy, order (regex per language, see the
   example below). Meta descriptions are exempt.
8. **Language quality**: calques and words from the other locale (example below).
9. **Fact gate** for standards/certificates/codes: every such token in the text must be present in the
   input. Normalize both sides: strip spaces/dots/hyphens (`ABC2205` = `ABC 22.05`), map Cyrillic→Latin
   homoglyphs (sources type `СЕ` in Cyrillic), word boundaries via lookaround
   `(?<![A-Za-z])CE(?![A-Za-z])` — otherwise "Race" or "Center" counts as a standard.
10. **Numbers, dimensions, prices without a source** in the input: reject.
11. **Repetition**: the same opening across a batch, a recurring boilerplate sentence, near-duplicate
    texts for sibling entities → send back with the complaint.
12. **Dictionary gate** (§7).
13. Meta over the limit is not a reject but `tidyMeta()`: trim at a sentence boundary, never mid-word;
    nowhere to cut → reject. Saved ~1,000 regenerations — the most profitable fix.

The validator is allowed to be dumb. A false positive is fixed by changing the word in the text, not
by loosening a rule that protects tens of thousands of pages.

### Example: language validators for a uk/ru site

- **CTA regex** (body only):
  `/(?<![а-яіїєґ])(ціни|цены)|магазин|вигідн|выгодн|придбат|купит|замов|заказ/i`
  (prices / shop / good deal / buy / order). The lookbehind is required: otherwise «оцінити» ("to
  evaluate") matches via «ціни» ("prices"). «Перед замовленням» ("before ordering") is caught by its
  stem — the contract says «перед покупкою» ("before purchase") instead.
- **Russicisms in uk, Ukrainianisms in ru**, two lists:
  - `RU_EXACT`, both word boundaries: `шаг|вес|цвет|очки` ("step", "weight", "color", "glasses") —
    otherwise «вес» matches inside «весь» ("all").
  - `RU_STEM`, left boundary only: `отверсти|прозрачн|застежк|покрыти` ("hole", "transparent",
    "fastener", "coating").
- Known false positive: «очки» in «за очки в чемпіонаті» ("points in a championship"; correct
  Ukrainian is «бали») — fix the text, keep the rule.

## 7. Dictionary gate

Catches invented words that regexes cannot (on uk/ru: «хватрасчет», «силикатный принт»,
«сонцезащитні»). A cheap model produced ~1 such defect per 8–10 texts.

**Working design:** a word passes if it is in hunspell (`nspell` + `dictionary-uk` / `dictionary-ru`,
or the dictionaries for your languages) OR in the site's own word-form corpus OR matches a stem from
the jargon whitelist OR is a productive prefix + a known word OR all its hyphenated parts are known.
Capitalized words not at sentence start are proper names — skip them (check both cases). Split the
whitelist by language (`LEXICON_ANY/UK/RU`), otherwise a ru word form passes in a uk text.

**Why both sources:** the site corpus alone fails (sources write in bureaucratese — an out-of-corpus
word was found in 1,703 of 1,706 good texts); hunspell alone does not know the **domain jargon of your
niche** (part names, slang product types, borrowed terms, brand-derived words).

**The main risk is the gate rejecting good texts.** Over its lifetime it discarded 804 finished texts
(≈4 nights of work). Symptom: subagents rewrite correct words to pass the gate, and the text loses
specificity. Procedure:
1. Run the linter over ALL finished texts and list unknown words (there were 361, nearly all living
   language: niche jargon, regional words, colloquial terms such as «каремат» "camping mat",
   «демисезон» "mid-season").
2. Living words → whitelist. Calques and typos → NOT whitelisted; fix them in the texts, including
   published ones.
3. Verify: after the expansion a run over all batches gives 0 unknown words, and known fabrications
   are still caught.
4. Modes: blocking for the cheap model at night; warn-only for manual batches
   (`--warn-unknown-words`) — careful human-like text looks more suspicious to the gate than machine
   text.

## 8. Models, quotas, money (measured, not guessed)

Take limits from the provider console, not from reviews: reviews claimed 1,500 requests/day; the real
limits were 20 and 500. Measured in 2026 on uk/ru product cards; prices change, re-measure.

| Route | Result |
|---|---|
| Claude Code subagents (subscription) | ~7.5k tokens/entity; 400–650 per session; best quality, ~690 chars; whole catalog ≈ 40 sessions |
| Gemini Flash Lite, free tier (15 RPM / 500 RPD) | ~100–230 entities/night; ~450 chars, a retelling of the specs |
| `gemini-2.5-flash-lite` via OpenRouter, paid | 18,713 entities for $9.54, ~2.3 h at 8 threads |
| Free OpenRouter models | unusable for Ukrainian: calques, Latin letters inside words, truncated output; 10/20 usable vs 32/33 |
| Claude Haiku batch (estimate) | ~$54 for 18k |
| Paid translation API (DeepL/Google) | ~$250 for 13.9M chars — dearer than generation; the free endpoint returns 429 |

- **Length is capped by the model, not by the threshold.** Asking a lite model for 5–6 sentences:
  floor 400 chars → 2.4 requests per entity; 550 → 5.5; 650 → 22, and the text gets padded with
  filler. Honest 5–6 sentences need a higher-tier model.
- **Division of labor:** the cheap model takes volume on clean data (`--clean`); hard ("dirty")
  entities go to manual review only (`--only-dirty`). Never give contradictory entities to the cheap
  model — it invents.
- **Hard spending cap** `--max-cost`: the provider returns the cost of each request; the run stops
  itself. A forecast can be wrong, the bill cannot.
- **Parse 429s:** per-minute (RPM) → pause and continue; per-day (RPD) → stop until reset. Do not run at
  the ceiling (15 RPM → use 12). Log the error response body — it says which limit was hit.

## 9. Manual review of hard entities by subagents

Pipeline: `export --only-dirty` → chunks of 10 entities → up to 20 subagents in parallel, each reading
a shared `INSTRUCTIONS.md` (short prompt, not a copy of the rules) → `dedup` → `merge` (validators +
blocking fact gate) → upload → `import --model <label>`.

- Write to the DB every 5–10 finished chunks: session limits kill agents mid-flight; the loss stays
  at one batch.
- `claimed.txt` stops two agents taking one chunk; "if `out-NN.json` is already filled — do not
  overwrite". Name temp files by chunk number and keep them in the working folder only — agents leave
  junk in the repository and clobber `.gitignore`.
- Record failures in `skip-NN.json` (`{id, reason}`), otherwise reasons get lost in reports.
- **One "cannot be described" verdict is unreliable:** a second pass with "take a fresh look"
  described 73 of 124 (59%). Reject an entity only after ≥2 independent reviews.
- Genuinely indescribable: entities that merge different things (two incompatible variants of a
  consumable — a text would put people at risk), non-entities (gift cards, placeholder services, test
  records), off-topic items. Fix them in the data, not in the text.
- Pace: 250–400 entities per 5-hour session; record 1,706 in one night with 20 agents.

## 10. Nightly cron

- Window: between the nightly backup and the data import/re-crawl, so they do not contend for the DB.
- A rejected entity gets a second round with the list of complaints; after a second failure, a
  cooldown. 7 days was too long: the pool ran dry and a night used 119 of 470 requests. A 1-day
  cooldown → 440 requests and 137 entities.
- Dry run via an explicit `--dry-run`, never `--budget 0` (0 is falsy in JS; real generation started in
  parallel with the re-crawl).
- After changing gates, rebuild the worker image and verify the code INSIDE the container (`grep` for a
  marker): the image lags behind the repository, and Docker cleanup can delete it.
- Morning summary as a file on the server: an interactive agent session does not live overnight, and
  session-bound schedulers lose jobs when the session closes.
- A drop in nightly pace after the easy pool is exhausted is exhaustion, not failure.

## 11. Pitfalls

- A greedy JSON regex breaks on trailing text after the response → count brackets, skipping strings.
- The model puts a stray `\` before a word → fix by parsing, not by regenerating.
- A retry returned only the fixed language → take the other one from the first attempt.
- try/catch inside the attempt loop, otherwise one exception eats all attempts.
- `LIMIT` in SQL before a JS filter yields empty selections → fetch with a margin.
- A mode tag (`:ru`) got glued to the model id → 404 on every request. Keep `MODEL` and `MODEL_TAG`
  separate.
- Some entities lack a locale row → on insert take the name from the other locale; wrap the write in
  try/catch.
- A heredoc in an agent's shell tool can collapse `\\` and `\n` → write scripts to a file.
- Do not change a gate based on an agent's report without reproducing the issue on real phrases.
- An invalidation rule keyed on an unreliable signal silently wipes finished texts (§2) → derive keys
  from structured data and archive outputs.
