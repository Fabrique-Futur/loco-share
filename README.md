<!-- Pictures: docs/readme/spec.json, drawn by readme-kit. Do not edit the SVGs by hand. -->
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/readme/hero-dark.svg"><img src="docs/readme/hero-light.svg" alt="Loco Share. The old web copy of the Loco app. A frozen GitHub Pages build of the Loco web app. New links live at loco.fabriquefutur.com. Parked, web." width="100%"></picture>

**Status: frozen since 2026-09-12. Superseded by <https://loco.fabriquefutur.com>.**

This repo is the old GitHub Pages copy of the Loco web app, served at
**https://fabrique-futur.github.io/loco-share/**. It still answers (HTTP 200), so
links written before the move keep working. Nothing writes to it any more.

New links, sign-in and the web app live at <https://loco.fabriquefutur.com>.
The source is `web/` in `Fabrique-Futur/loco`. Since 2026-09-24 `web/deploy.sh`
ships it to the Loco server, not to this repo.

## What is in here

This directory is **built output**. Nobody edits it by hand.

- It is a project page, not the site root. The root
  (`https://fabrique-futur.github.io/`) is the company's address.
- The earliest family links already pointed at `/loco-share/?f=<token>`, so they
  land in the app itself.
- `404.html` is a byte copy of `index.html`. That is how a static host serves a
  client-side route such as `/loco-share/t/<slug>` on a hard refresh.
- `/.well-known/` is not here. App Links and Apple's association file are
  verified per domain, so they live at the root site.

## Contributing and security

This repo is frozen and takes no changes: see [CONTRIBUTING.md](CONTRIBUTING.md). To report a vulnerability privately, see [SECURITY.md](SECURITY.md).

## Licence

Proprietary, Fabrique Futur. All rights reserved.

<details>
<summary>🎄 <b>23:49. Do not edit what is in the box</b></summary>

<img src=".github/egg/xmas.svg" width="100%" alt="24 Dec, 23:49
  Presents are built output too. Nothing in the box is edited by hand:
  to change one, open a letter against the workshop.">

</details>

---

## Made by

<p align="center">
  <a href="https://zaitsew.com"><img src=".github/made-by.svg" width="100%" alt="Designed and built by Ivan Zaitsew, founder of Fabrique Futur"></a>
</p>
<p align="center">
  <a href="https://github.com/zaitsew">github.com/zaitsew</a> · <a href="https://zaitsew.com">zaitsew.com</a> · <a href="https://fafutur.com">fafutur.com</a>
</p>
