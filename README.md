# seo-playbook — Claude Code plugin

[![Latest version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAslanovRustam%2Fseo-playbook%2Fmain%2F.claude-plugin%2Fplugin.json&query=%24.version&label=latest%20version&color=blue)](#changelog)

A Claude Code skill that makes Claude work on SEO the way an experienced technical SEO + developer
would: with concrete defaults, checklists, verification commands and the mistakes to avoid.
It works for any kind of website — a landing page, a corporate or services site, a local
business, a blog, a SaaS site, a catalog, an e-commerce store or a marketplace.

It is built from real production work, including a ~35k-product, two-locale price aggregator with
an external SEO agency and 27k LLM-generated texts, and generalized to other site types. Code
examples use Next.js App Router; the rules are framework-agnostic.

Claude loads the skill automatically when a task is about SEO. You can also call it explicitly.

## What it covers

| Area | What Claude gets |
|---|---|
| **Site types** | What matters for a landing page, corporate site, local business, blog, SaaS site, catalog/e-commerce, multilingual site and programmatic pages: page set, URLs, what to index and noindex, structured data, content, typical mistakes, a checklist per type |
| **Technical SEO** | Canonical host, URLs and slugs, canonical + hreflang + x-default, meta and Open Graph, robots.txt and closing a staging domain, sitemaps, JSON-LD with safe escaping, 404 and soft-404, redirects, server rendering, caching, images and Core Web Vitals, Search Console setup, a domain launch checklist, and a "how to verify" section with curl checks |
| **Catalogs and e-commerce** | Measuring catalog data before SEO work, product page titles and names, Product/Offer markup, prices, facets/sorting/pagination, listing caching, duplicate products, brands, categories, specs, guard metrics |
| **Agencies and content** | Reading private Google Docs/Sheets, verifying an audit item by item, settling typical disagreements, importing a meta-tag sheet into code, writing page texts from a brief (with subagents) and checking them by script, honest wording |
| **LLM content at scale** | When generated content is safe and when it is spam, a DB-driven queue, a style contract, validators (sales phrases, invented facts, language quality, dictionary gate), model choice and cost, review, nightly runs |
| **Speed (PageSpeed / Core Web Vitals)** | Getting field and lab data (PSI API, CrUX API, Search Console, Lighthouse, RUM with `web-vitals`), triage by template, LCP subparts, INP phases, CLS causes, third-party scripts and bundle size, a Lighthouse finding → fix table, and a ranked recommendations report with evidence per fix |
| **Safe rollout** | Order for bulk changes, migrations and redesigns (jobs off → backup → deploy → dry-run → apply → verify → jobs on), post-rollout checks, environment pitfalls |
| **Template** | A style contract for generated texts, to fill in per project |

Example prompts:

- "We're launching a landing page for a dental clinic. What do we need for SEO?"
- "Audit the technical SEO of this Next.js site and fix what's broken."
- "Set up hreflang and sitemaps for our site in English and German."
- "The SEO agency sent an audit — go through it and check every item against the site."
- "We need unique descriptions for 20k products. Plan the pipeline."
- "We're moving to a new domain and new URLs. How do we not lose traffic?"
- "PageSpeed shows mobile LCP 4.1 s and INP 350 ms. What should we fix first?"

## Install

Requires Claude Code (CLI, desktop app, or the VS Code / JetBrains extension).

### Option 1 — plugin (recommended)

In Claude Code:

```
/plugin marketplace add AslanovRustam/seo-playbook
/plugin install seo-playbook@AslanovRustam
```

Or from a terminal:

```bash
claude plugin marketplace add AslanovRustam/seo-playbook
claude plugin install seo-playbook@AslanovRustam
```

Start a new session. Check with `/plugin` → Installed, or `claude plugin list`.

### Option 2 — enable it for everyone working on a project

Add this to the project's `.claude/settings.json` and commit it. Everyone who opens the project
and trusts the folder is offered the marketplace and the plugin:

```json
{
  "extraKnownMarketplaces": {
    "AslanovRustam": {
      "source": { "source": "github", "repo": "AslanovRustam/seo-playbook" }
    }
  },
  "enabledPlugins": {
    "seo-playbook@AslanovRustam": true
  }
}
```

### Option 3 — plain skill, no plugin

Copy the folder `skills/seo-playbook` into one of:

- `~/.claude/skills/` — available in all your projects;
- `<project>/.claude/skills/` — only in that project, shared with the team through git.

Don't combine this with option 1 or 2, or the same skill loads twice.

## Use

- **Automatically:** describe the task. Claude reads the skill description and loads it for
  SEO work.
- **Explicitly:** `/seo-playbook:seo-playbook` (plugin) or `/seo-playbook` (plain skill),
  optionally followed by the task.

The skill is written in English; requests in any language work.

## Update

```
/plugin marketplace update AslanovRustam
```

Then `/plugin` → update `seo-playbook`, or `claude plugin update seo-playbook@AslanovRustam`.

**Is my copy up to date?** Compare the installed version (`claude plugin list`, or `/plugin` →
Installed) with the **latest version** badge at the top of this page. If it is lower, run the
update above and start a new session.

## Layout

```
.claude-plugin/
  marketplace.json          # marketplace "AslanovRustam"
  plugin.json               # plugin "seo-playbook", version
skills/seo-playbook/
  SKILL.md                  # entry point: principles, workflow, defaults, red flags, common mistakes
  references/
    site-types.md
    technical-seo.md
    catalog-and-ecommerce.md
    content-and-agency.md
    ai-content-at-scale.md
    safe-rollout.md
    performance.md
  assets/
    content-style-contract.md
```

`SKILL.md` stays short; Claude opens a reference file only when the task needs it.

## Changelog

- **2.1.0** — PageSpeed and Core Web Vitals audit: `references/performance.md` (PSI/CrUX API,
  LCP subparts, INP phases, CLS causes, third-party scripts, finding → fix table, recommendations
  report format); speed items in every site-type checklist.
- **2.0.1** — author and marketplace name.
- **2.0.0** — universal SEO skill for any website type.

## Contributing

1. Edit files under `skills/seo-playbook/`. Keep `SKILL.md` short; details go into `references/`.
   Write lessons as rules with the measured consequence ("X caused Y; do Z"), not as stories.
2. Bump `version` in **both** `.claude-plugin/plugin.json` and `.claude-plugin/marketplace.json` —
   installed copies only update when the version changes. The README badge reads it from
   `plugin.json` on `main`; add a line to the Changelog.
3. Run `claude plugin validate .` before pushing.
4. Never commit client data: client or agency names, document links, server addresses, keys,
   personal data.

## License

MIT
