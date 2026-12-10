# Public Job List — GitHub Pages site

Static site for Taran's verified software-engineering job list. The page is
generated from the Job Board (the source of truth) and hosted on GitHub
Pages, so a push goes live with **no approval step**.

## Files

- `index.html` — the generated page (self-contained: inline CSS/JS, jobs
  embedded as JSON, zero external dependencies). Do not hand-edit it;
  regenerate it instead.
- `logos/` — local company logo files (`<company-slug>.svg|png`), one per
  company. The page references these by relative path only, so it keeps
  working offline and has zero external references. Downloaded by
  `../jobcheck/fetch_logos.py`; `_report.json` records per-company status.
- `../jobcheck/generate_site.py` — the generator.
- `../jobcheck/fetch_logos.py` — downloads logos (Wikimedia Commons, or a
  company's own site asset where no Commons file exists) into `logos/`.
  Re-run it to pick up logos for new companies; it never fails the run
  over one missing logo.
- `../jobcheck/deploy_site.sh` — the deploy script.

## Generate

```bash
python3 ../jobcheck/fetch_logos.py   # logos for any new companies (safe to re-run)
python3 ../jobcheck/generate_site.py
```

It reads `~/workspace/your_files/all-job-matches/.src/listjobs.json`, keeps
OPEN roles only (`postingStatus == 'open'`, newest first), and writes
`index.html` with a "Last updated" banner stamped from the actual build
time in America/New_York. The page has search (title/company/location/
description), a company filter, an open-only view, 30 roles per page with
Previous/Next and page numbers, a CSV download of the currently filtered
list, light/dark themes (system preference by default, manual toggle
persisted in localStorage), and expandable cards: clicking a role reveals
its "About this role" description plus the Apply link.

Date rule: each card shows exactly ONE date. The generator parses the
board note for a posted/published date; when found, the card shows only
"Posted <Month D, YYYY>" and the date fragment is removed from the
description. When the note carries no posted date, the card shows only
"Listed <foundDate>". A posted date is never invented.

## Deploy (what the script needs)

1. A **public** GitHub repo (e.g. `job-postings`).
2. GitHub Pages enabled on it: Settings → Pages → Build and deployment →
   Deploy from a branch, branch `main`, folder `/(root)`.
3. Push access from this machine (SSH key or credential helper).
4. `REPO_URL` set at the top of `../jobcheck/deploy_site.sh`, and the site
   directory initialised once as a git repo with that remote:
   `git init -b main && git remote add origin <REPO_URL>`.

Then:

```bash
bash ../jobcheck/deploy_site.sh
```

It commits `index.html` with a timestamped message and pushes to `origin`.
GitHub Pages serves the new version live, usually within a minute — no
share approval, no tap, no manual step.

## Notes

- Closed roles stay on the private board only; they are never published here.
- The generator never invents roles or dates — everything on the page comes
  from `listjobs.json`.
- Logos: each role card shows the company's local logo (white tile,
  contain-fit) when one exists in `logos/`; otherwise it keeps the
  company-initial avatar, and a logo image that fails to load removes
  itself so the initials underneath always show. As of Dec 10, 2026,
  21 of 22 companies have a local logo — only Palmer-Donavin (1 role)
  falls back to initials, because its site bot-blocks and it has no
  Wikimedia Commons logo file.
