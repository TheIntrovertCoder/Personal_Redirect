# Personal_Redirect

A small, static **Manifest V3** browser extension that redirects or blocks requests using Chrome's `declarativeNetRequest` (DNR) rules. No background scripts, no build step, no tracking.

> Personal use. Self-hosted instances are expected to be available locally (for example via Caddy and `/etc/hosts`).

## What it does

| Source | Action | Target |
|---|---|---|
| YouTube (`youtube.com`, `www.youtube.com`, `m.youtube.com`, `youtube-nocookie.com`, `youtu.be`) | Redirect (HTTPS) | `https://watch.chitty` (Invidious) |
| Reddit (`reddit.com` + subdomains, `redd.it`) | Redirect (HTTPS) | `https://redlib.chitty` (Redlib) |
| Instagram (`instagram.com` + subdomains, `instagr.am`) | Redirect (HTTPS) | `https://kittygram.chitty` (Kittygram) |
| Google Fonts (`fonts.googleapis.com`, `fonts.gstatic.com`, `fonts.google.com`) | Block | — |

All redirects force **HTTPS**. Rules are static JSON — edit the rule files and reload the extension to change targets.

## Install (unpacked)

1. Open `chrome://extensions` (or your Chromium-based browser's extensions page).
2. Enable **Developer mode**.
3. Click **Load unpacked** and select this folder.
4. After editing rules, click **Reload** on the extension card.

## Project files

- `manifest.json` — MV3 manifest, permissions, and ruleset wiring.
- `selfhost.json` — redirect rules (YouTube, Reddit, Instagram).
- `google.json` — block rules (Google Fonts).
- `_metadata/` — generated locally by Chrome; not source code (gitignored).

## Local `.chitty` instances

Redirect targets like `watch.chitty`, `redlib.chitty`, and `kittygram.chitty` are expected to resolve locally. This setup assumes DNS/hosts entries (for example in `/etc/hosts`) and a local TLS-capable reverse proxy (for example Caddy) with a browser-trusted certificate.

## Privacy

- The extension contains **no analytics, telemetry, or tracking**.
- It makes no network requests itself; it only instructs the browser to redirect/block matching requests via DNR.
- Blocked Google Fonts requests do not reach Google. Redirected requests go to the configured self-hosted targets.

## Credits

- [Invidious](https://github.com/iv-org/invidious) — YouTube frontend (AGPL-3.0).
- [Redlib](https://github.com/redlib-org/redlib) — Reddit frontend (AGPL-3.0).
- [Kittygram](https://codeberg.org/irelephant/kittygram) — Instagram frontend (AGPL-3.0).
