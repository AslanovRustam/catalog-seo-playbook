# {{CONTENT_TYPE}} generation rules (contract template)

> Template: copy to `docs/content-style-{{CONTENT_TYPE}}.md` in your project, replace every
> `{{PLACEHOLDER}}`, delete what does not apply. One contract per content type (product, category,
> service, location page). Contract version = `prompt_version` in the DB: bump it on every rule
> change, otherwise old texts cannot be told apart from new ones. Pipeline:
> [../references/ai-content-at-scale.md](../references/ai-content-at-scale.md).

Contract for the `body` and `meta_description` fields of `{{CONTENT_TYPE}}` pages on `{{SITE_NAME}}`,
locales `{{LOCALES}}`. Version `{{PROMPT_VERSION}}`.

## Input

One JSON record per entity from the queue export:

| field | what it is |
|---|---|
| `id` | entity id — return unchanged |
| `name_{{locale}}` | entity name in each locale |
| `parent` | brand / category / service group / region |
| `witness` | the strongest evidence of what the entity is (product: names in source offers; service: service record; location: verified address and listing data) |
| `attrs` | structured facts `[{n, v}]` (specs, scope, hours, service area, assortment counts) |
| `src_{{locale}}` | cleaned source text, up to ~1200 characters |

## Fact sources — in descending order of trust

1. **`witness`, name, parent.** If locale names disagree, the one matching `witness` wins.
2. **`attrs`**, with a sanity check: ignore an attribute that contradicts the name
   ("Product type: Trousers" on a shirt).
3. **Source text**, only where it does not contradict the name. If it describes a different entity,
   ignore it ENTIRELY. Spec tables, menus, widgets are not text.

**Invent nothing.** No certificate in the data — no word about certification. No weight — no weight.
**But if a standard IS in the input** ({{EXAMPLE_STANDARD}}, e.g. "CE", "ISO 9001", "IP67"), you MUST
name it: for the reader it is a key selection factor. Exactly what is confirmed, no more, no less.
Conflicting revisions in the sources → the standard's name without the revision.

## Format

- Plain text, no HTML or markdown. Paragraphs separated by a blank line.
- Length and structure per content type (fill in; product row is measured):

| content type | structure | length |
|---|---|---|
| product | 2 paragraphs of 2–3 sentences (5–6 total); 1st: what it is and how it differs; 2nd: who it suits, how to choose | ~600–900 chars |
| category | {{from the brief: intro + selection guidance + assortment facts}} | {{N}} |
| service | {{scope, process, who it is for, what affects the price}} | {{N}} |
| location | {{local facts only: address, area served, team, hours, local cases}} | {{N}} |

- Two one-line paragraphs are a reject. Fewer than 3 sentences is a reject.
- **Locales are written independently**, not by translation. Each must read as if written by a native
  speaker. If locale names point to different variants, each locale follows its own.
- **No site name, no "compare prices", no "buy"/"order" in the body.** An identical tail on thousands
  of pages is boilerplate that lowers uniqueness.
- No prices, availability, stock, sizes in stock: they change, the text stays.
- Do not start every text the same way ("X is…" again and again). Cover similar entities in one batch
  from different angles: purpose / material or method / selection and compatibility.
- Location pages: if the only local fact is the place name, skip — that is a doorway page.

## Tone

{{TONE}} — default: conversational expert, the way someone who uses {{the product / the service}}
would explain it. A concrete everyday detail instead of an evaluative adjective:

> Good: "in a closed shoe in July your foot overheats within half an hour in the city"
> Bad: "superb ventilation provides unsurpassed comfort"

Explain **the entity's place in its lineup / among alternatives** and **who it suits**.

## meta_description

- 120–170 characters. Entity + key differentiator + short hook ({{HOOK}}, e.g. "Prices from 12 stores").
- A call to action is fine here: this is the search snippet.

## Language traps (extend from the reject logs)

{{List words the model gets wrong in your languages: calques, wrong-locale words, invented forms.}}

Example for a uk/ru site — in Ukrainian write: «спорядження» ("gear/equipment"; not «снаряження»),
«крок» ("step/pitch"; not «шаг»), «вага» ("weight"; not «вес»), «колір» ("color"; not «цвет»),
«окуляри» ("glasses"; not «очки»), «блискавка» ("zipper"), «демісезон» ("mid-season"),
«перед покупкою» ("before purchase"; not «перед замовленням» — trips the CTA filter).

## Response format

```json
[{ "id": 123,
   "{{locale_1}}": { "body": "…", "meta_description": "…" },
   "{{locale_2}}": { "body": "…", "meta_description": "…" } }]
```

If the data is not enough for an honest text of the required structure, skip the record and give the
reason in `skip-NN.json` (`{id, reason}`) instead of padding it with filler.
