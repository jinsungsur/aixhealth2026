# AI x Health Conference 2026

Source for the conference website — Johns Hopkins University, April 23–24, 2026.

**Live site:** https://jinsungsur.github.io/aixhealth2026/ *(once deployed)*

Built with [Quarto](https://quarto.org) and deployed via GitHub Actions to GitHub Pages.

## Local development

```bash
# Preview locally with hot-reload
quarto preview

# One-off render into _site/
quarto render
```

Requires [Quarto 1.5+](https://quarto.org/docs/get-started/).

## Repository layout

```
_quarto.yml          single source of truth for navbar, theme, site config
index.qmd            landing page
about.qmd            conference description, organizers
program.qmd          schedule
speakers/            listing page + one .qmd per speaker
venue.qmd            location, travel, lodging
registration.qmd     pricing, deadlines, form link
cfp.qmd              call for papers
sponsors.qmd         sponsor list, tier benefits
assets/images/       logos, headshots, photos
assets/docs/         PDFs (program, abstracts)
styles.css           custom CSS overrides
.github/workflows/   CI: render + deploy on push to main
```

## Workflow

1. Create a feature branch: `git checkout -b add-keynote-<name>`
2. Edit the relevant `.qmd` file
3. Preview locally: `quarto preview`
4. Commit, push, open a PR against `main`
5. On merge to `main`, GitHub Actions renders and publishes to `gh-pages`

See [CONTRIBUTING.md](CONTRIBUTING.md) for content freeze policy and style notes.

## First-time GitHub setup

After the initial push to `main`:

1. **Create the repo on github.com:** https://github.com/new → name `aixhealth2026`, public, no README (we have one)
2. **Push local → remote:**
   ```bash
   git remote add origin https://github.com/jinsungsur/aixhealth2026.git
   git branch -M main
   git push -u origin main
   ```
3. **Wait for the first Action run** to complete (Actions tab). It will create the `gh-pages` branch.
4. **Enable Pages:** Settings → Pages → Source: *Deploy from a branch* → Branch: `gh-pages` / `(root)` → Save
5. Site goes live at `https://jinsungsur.github.io/aixhealth2026/` within ~1 minute.
