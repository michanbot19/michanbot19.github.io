# MiChanBot Landing Page

Static GitHub Pages site for **MiChanBot**, published at [https://michanbot19.github.io/](https://michanbot19.github.io/).

## Files

- `index.html` — Self-contained landing page (HTML + CSS, no build step or external dependencies).
- `.nojekyll` — Disables Jekyll processing on GitHub Pages so static files deploy directly.
- `LICENSE` — MIT License matching the site footer and MiChanBot repositories.
- `.github/workflows/security-history.yml` — Full-history Gitleaks secret scan across all reachable commits with non-zero coverage checks, redacted output, and no raw report uploads.

## Repository hardening

Consistent with `michanbot-brain-public` and `michanbot-twitch-public`, `main` is protected by a minimal **`Protect main`** branch ruleset targeting `~DEFAULT_BRANCH` (with repository admin bypass):

- Block branch deletion (`deletion`).
- Block force pushes (`non_fast_forward`).
- Require the `Gitleaks (all reachable history)` GitHub Actions status check to pass before merging.

GitHub Pages continues publishing directly from `main` (`/`) with `.nojekyll` and no build tooling.
