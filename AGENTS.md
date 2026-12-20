# loco-share — agent guide

Frozen since 2026-09-12: the old GitHub Pages build of the Loco web app, superseded by https://loco.fabriquefutur.com. Parked, web.
The source is `web/` in `Fabrique-Futur/loco`, not here. This repo takes no changes (`CONTRIBUTING.md`).

## Check your work

There is no check script, no build and no hooks. Nothing here is built from source.

## Layout

- `index.html`, `assets/`, `sw.js`, `manifest.webmanifest`, icons, `og.png` — built output.
- `404.html` — a byte copy of `index.html`, so client-side routes survive a refresh.
- `README.md`, `CONTRIBUTING.md`, `SECURITY.md`, `docs/readme/` — the only hand-written files.

## Do not touch

- The built output above. Never edit it by hand or rebuild it here.
- `docs/readme/*.svg` — drawn from `docs/readme/spec.json`. `.github/made-by.svg`, `.github/egg/xmas.svg`, the `Made by` footer.

## Pull requests

Welcome: corrections to `README.md`, `CONTRIBUTING.md` or `SECURITY.md`, and link fixes.
Open a pull request; the owner merges. Merge commits, never squash. Never force-push. Everything committed is in English.
