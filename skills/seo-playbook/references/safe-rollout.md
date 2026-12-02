# Safe rollout of SEO changes on a live site

SEO changes on a live site are often bulk changes: URL schemes, redirects, slugs, names,
merges of duplicate pages, category trees, texts, migrations to a new CMS or domain. One mistake
hits thousands of pages at once and shows up in search weeks later. This file is the rollout
order and the checks. Small sites (a landing page, a 20-page corporate site) need only the
pre-release checks and §4; the full order is for anything that touches many pages or a
database.

## Contents
1. The rule behind the order
2. Rollout order
3. Principles
4. Post-rollout checks
5. Site migrations and redesigns
6. Environment pitfalls

## 1. The rule behind the order

On one project, the repository clone that a re-crawl cron built its worker from was updated
(`git reset --hard`) just to analyze real data. The cron fired and ran new clustering rules,
never tested in that mode, on production. Result: 1 373 junk categories, 26 885 links outside the
canonical tree, some pages re-created with new ids and URLs. Restored from backup, 10 commits
reverted.

**Updating the code a scheduled job runs from = deploying to production.** Treat it that way.

## 2. Rollout order

1. **Turn off scheduled jobs** that write to the DB (imports, re-crawls, nightly generation).
   Check that nothing is running (`pgrep -af <job>`). Cron entries may live in `/etc/cron.d/`, not
   in `crontab -l` — checking only `crontab -l` once gave a false "disabled".
2. **Back up the DB** with a meaningful name (`pre-<what>_<date>.dump`) and check it is readable
   (size, number of tables).
3. **Deploy the code** (if a push to main auto-deploys, that is the deploy). Make sure main has no
   unrelated changes. Rebuild worker images manually and verify the new code **inside the
   container** (`grep` for a marker): images don't update themselves, and Docker cleanup may
   delete them.
4. **Dry-run the scripts on production data** → compare the plan with the local one down to the
   unit (e.g. "164/113/4 534 brands; 500 groups/806 duplicate pages"). Any mismatch — stop and
   investigate.
5. **Apply** — in one transaction where possible; scripts are idempotent (a re-run changes 0 rows).
6. **Recompute dependent data** in the right order (e.g. categories → attributes → ratings →
   search index → sitemap).
7. **Reset caches** (CDN, ISR, application cache — restart if needed).
8. **Verify** (§4) → **turn scheduled jobs back on**.
9. Set a checkpoint date: inspect the first scheduled run after the rollout, then Search Console
   coverage after 1–2 weeks.

## 3. Principles

- **Every bulk data fix must also live in the code that produces the data.** Otherwise the next
  import brings the old data back (names, slugs, duplicates). Merge rules → into the import;
  name cleanup → into the import; Latin slugs → at creation.
- **Apply outside the import window**, or the next import phase overwrites the fix.
- Keep scheduled jobs off until the related operation is finished: an import could merge pages
  on its own and delete the one that had the SEO text, leaving an empty one.
- Show the owner the result locally or on staging first; production only on an explicit go.
- Writes to the production DB and destructive commands — only with explicit permission; if the
  access policy blocks them, don't work around it — hand the command to the owner.
- Don't delete temporary containers, dumps or original files (e.g. JPG after WebP conversion)
  without asking.
- Runs that change many pages produce reports for manual review (TSV: before → after, merged,
  disputed, skipped).
- A full rebuild of generated data wipes links it doesn't write itself (media links, manual
  edits): snapshot them before the wipe and restore afterwards.
- Media scripts in a container — only with the volume mounted, otherwise files land in an
  ephemeral container.
- Check an assumption against the code before asking to stop production ("this will wipe 16k
  records" turned out wrong — the import never deletes).
- A restore is finished when live checks pass (HTTP 200 + correct MIME type for files), not when
  row counts match.
- Never run a CMS dev server against the production DB: schema auto-sync ("dev push") may drop
  columns.
- Compute before/after on a fresh production copy or an isolated container (a rehearsal), not on
  an old local copy.

## 4. Post-rollout checks

- Status 200 on: home (every locale), main sections, a sample of detail pages, search, sitemap;
  a known non-existent URL returns 404 (status **and** body).
- Redirects: old URLs → one 301 hop to the new ones, no chains, no loops.
- Title/H1/meta description/canonical/hreflang on several changed pages are the new ones.
- `robots.txt` and meta robots on production are the production ones (no leftover staging
  `noindex`).
- Pages with query variants (filters, sorting) still return different HTML if they should.
- Control numbers: pages, texts, queue sizes; no orphan entities (without section/name/content).
- Fingerprint of protected data (manual edits, reviews) before/after — 1:1.
- Application, proxy and DB logs without new errors (post-checks found shared-memory errors on a
  heavy home-page query and 429s from a translation API that nothing else would have caught).

## 5. Site migrations and redesigns

- Crawl the old site first (all indexable URLs, titles, canonicals, status) and export top pages
  by clicks and links from Search Console — this is the list that must survive.
- Build a 1:1 redirect map old → new (301, no chains, keep ≥1 year). Map to the closest
  equivalent, not to the home page.
- Keep content, titles and internal links of top pages during a redesign; change one big thing
  at a time (domain, URLs, design, content) when possible.
- New domain: verify it in Search Console, use the Change of Address tool, submit the new
  sitemap, keep the old domain redirecting.
- Staging must be closed (see [technical-seo.md](technical-seo.md)) and must not leak into
  canonicals, sitemaps or hreflang of production.
- After launch: monitor coverage, 404s and traffic of the top pages daily for two weeks.

## 6. Environment pitfalls

- A local `.env` pointed at the production DB — scripts wrote straight to production. Or at a
  dead DB — and a local "not found" hid a production bug. Check where `DATABASE_URL` points
  before every run.
- Windows: the console mangles non-ASCII text and URL encoding — read results from files, not
  stdout; set `PYTHONIOENCODING=utf-8`; some test runners need the path with an uppercase drive
  letter.
- Shell heredocs mangle `\b` in regexes (becomes a backspace) as well as `\\` and `\n` — write code
  and scripts as files.
- Transferring files to a VPS when SFTP doesn't work: base64 in a heredoc, chunks ≤30–40 KB.
