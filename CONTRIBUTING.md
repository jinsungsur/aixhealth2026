# Contributing to the AI x Health 2026 site

## Content freeze

- **Soft freeze:** April 16, 2026 — only typo fixes, broken links, and speaker bio corrections after this date.
- **Hard freeze:** April 22, 2026 (day before event) — no merges except critical fixes.

## Editing conventions

- One speaker per file in `speakers/`. Filename: `<first-last>.qmd` (lowercase, hyphenated).
- All images go under `assets/images/`. Speaker headshots: `assets/images/speakers/<first-last>.jpg`.
  Recommended size: 800×800 px, JPG, <200 KB.
- PDFs (program, sponsor prospectus, abstracts) go under `assets/docs/`.
- Navigation is controlled by `_quarto.yml`. Do not add or rename top-level pages without editing `_quarto.yml`.
- Styling: prefer Bootstrap / Quarto theme classes. Only add to `styles.css` when theme classes can't do the job.

## Branch protection (recommended)

After first push, in repo Settings → Branches:

- Require a pull request before merging to `main`
- Require the "Render and Publish" Action to pass

## Issue labels

- `content` — copy, speaker info, schedule
- `design` — visual, layout, CSS
- `infra` — CI, deploy, Quarto config
- `cfp` — call-for-papers logistics

## Adding a speaker

1. `git checkout -b add-speaker-<first-last>`
2. Copy `speakers/_template.qmd.example` → `speakers/<first-last>.qmd`
3. Fill in frontmatter + bio
4. Drop headshot into `assets/images/speakers/<first-last>.jpg`
5. Preview: `quarto preview`
6. Commit, push, PR
