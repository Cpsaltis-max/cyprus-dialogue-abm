# Dialogue, Trust & Return

GitHub Pages-ready research workbench: observed Leventis 2017 findings and exploratory two-assembly ABM results.

## Files
- index.html: self-contained interactive explorer, with aggregate data embedded. It opens locally without a server or API key.
- aggregates.json: the same public aggregate dataset, available for download.
- METHODS.md: measures, equations, missingness and interpretation.
- .nojekyll: static hosting marker.
- .github/workflows/pages.yml: optional automatic deployment using GitHub Actions.

## Publish using GitHub Pages
1. Create or choose a repository and upload the CONTENTS of this folder at its root. Do not upload research microdata or the private reproducibility package.
2. In repository Settings > Pages, choose GitHub Actions as the source if using the included workflow.
3. Push to main (or run the workflow manually from Actions). The workflow deploys only index.html, aggregates.json, METHODS.md and .nojekyll.
4. Review the successful deployment URL shown by GitHub.

Alternatively remove/ignore the workflow and choose Deploy from a branch, main, /(root). The website uses relative download paths and works on repository subpaths.

This package has been prepared, not published to a GitHub repository.

## Research interpretation
Observed data are unweighted and historical. Simulation learning rules are hypotheses, not estimated causal effects. Stable, rotating and hybrid comparisons use the same starting panels. Missing values remain missing. TC return under TC administration is unavailable. Prejudice is an affective thermometer transformation, not a comprehensive prejudice scale. Read METHODS.md before citing outputs.

## Checks
JavaScript syntax and all scenario/outcome selection combinations were tested without browser rendering. No external runtime dependencies, tracking, credentials or participant-level data are included. Browser visual QA remains outstanding.
