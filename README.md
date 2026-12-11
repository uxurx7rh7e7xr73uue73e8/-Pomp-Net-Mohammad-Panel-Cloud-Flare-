<div align="center">

<img src="assets/readme/hero.svg" alt="POMP NET MOHAMMAD — animated purple orbital emblem" width="100%" />

[![CI](https://img.shields.io/github/actions/workflow/status/uxurx7rh7e7xr73uue73e8/-Pomp-Net-Mohammad-Panel-Cloud-Flare-/verify.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=BUILD%20%26%20TEST&color=9333ea)](https://github.com/uxurx7rh7e7xr73uue73e8/-Pomp-Net-Mohammad-Panel-Cloud-Flare-/actions/workflows/verify.yml)
[![Platform](https://img.shields.io/badge/PLATFORM-CLOUDFLARE%20WORKERS-f38020?style=for-the-badge&logo=cloudflare&logoColor=white)](#deployment)
[![License](https://img.shields.io/badge/LICENSE-GPL--3.0-8b5cf6?style=for-the-badge&logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Language](https://img.shields.io/badge/UI-PERSIAN%20%7C%20RTL-a855f7?style=for-the-badge)](#)

**POMP NET MOHAMMAD**  
*An independent visual identity for the Cloudflare edge panel.*

[🇮🇷 Persian guide](README_fa.md) · [Source repository](https://github.com/uxurx7rh7e7xr73uue73e8/-Pomp-Net-Mohammad-Panel-Cloud-Flare-) · [Original upstream project](https://github.com/uxurx7rh7e7xr73uue73e8/flash-panel)

<img src="assets/readme/divider.svg" alt="animated purple divider" width="76%" />

</div>

## ✦ Project identity

A dark, space-inspired interface built around a custom orbital emblem, a luminous violet core and subtle motion. The panel and login page use the **POMP NET MOHAMMAD** identity, Persian right-to-left layout, glass-like surfaces and responsive sizing.

The animated mark is an original inline SVG: orbiting rings, a glowing lightning core and twinkling stars. Motion respects the visitor's reduced-motion preference.

## ◈ What this repository contains

| Layer | Included |
|:--|:--|
| Edge runtime | Cloudflare Workers project and its existing request handlers |
| Control panel | Existing panel pages, scripts and management interface |
| Authentication | Existing login flow and two-factor UI support |
| Subscriptions | Existing subscription routes and configuration logic |
| Operations | Existing settings, usage views, backup and maintenance flows |
| Identity | POMP NET MOHAMMAD title, animated emblem and violet visual system |
| Localization | Persian RTL presentation in the branded panel surfaces |

This is a source-level description, not a claim that every protocol or integration is active on a public deployment. Runtime behavior depends on the Cloudflare bindings, secrets, account configuration and end-to-end testing.

<img src="assets/readme/divider.svg" alt="animated purple divider" width="76%" />

## ⌁ Design system

- **Palette:** near-black, deep-space purple and neon violet.
- **Emblem:** custom lightning core with animated orbital rings.
- **Surfaces:** translucent cards, soft borders and controlled glow.
- **Typography:** bundled Vazirmatn font where provided by the source assets.
- **Responsive:** mobile-first sizing with accessible touch targets.
- **Motion:** CSS/SVG animation with a reduced-motion fallback.

## ⚙️ Verify and build

Requirements: Node.js 22 or later.

```bash
npm ci --legacy-peer-deps
npm run check
npm test
npm run build
```

The GitHub Actions workflow runs dependency installation, TypeScript validation, automated tests and the production build on pushes and pull requests to `main`.

## ☁️ Deployment

This repository does not contain your Cloudflare account credentials, production KV identifiers or a verified public domain. Configure those values for your own account before deploying.

1. Review `wrangler.jsonc.example` and create your local Wrangler configuration.
2. Set your Cloudflare account ID and the required KV namespace bindings.
3. Replace example zone/route values with a domain you control.
4. Store credentials using Wrangler Secrets or Cloudflare's protected environment settings. Never commit tokens or passwords.
5. Deploy with Wrangler after reviewing the configuration.
6. Verify the login page, authenticated panel, API routes and subscription links against the live deployment.

A successful CI build is not the same as a Cloudflare deployment. Public availability, SSL, domain routing and client connectivity must be checked separately.

## ⤷ Repository map

- `src/worker.ts` — Worker entry point.
- `src/assets/panel/` — panel HTML, styles and browser-side code.
- `src/assets/login/` — login page and browser-side code.
- `src/assets/flash-theme.css` — POMP visual identity injected by the existing build pipeline.
- `assets/readme/` — animated README artwork.
- `scripts/build.js` — production asset and Worker build.

## © Credits and license

This version is derived from the [Flash Panel upstream source](https://github.com/uxurx7rh7e7xr73uue73e8/flash-panel). Original copyright notices, author attribution and the terms of **GNU GPL-3.0** remain applicable. The POMP NET MOHAMMAD branding and visual modifications do not remove or replace the upstream license obligations.

See [LICENSE](LICENSE) for the full license text.

<div align="center">

<img src="assets/readme/divider.svg" alt="animated purple divider" width="76%" />

**POMP NET MOHAMMAD** · Built for the edge. Wrapped in violet.

</div>
