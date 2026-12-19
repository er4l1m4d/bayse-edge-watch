# Bayse Edge Watch

Public record of a pre-registered forward shadow test of a 15-minute crypto Up/Down cross-venue fade on HYPE, BNB and DOGE.

**Final result: KILL at the single look.** Resolved primary trades crossed 1,700 on 24 December 2026, so the one locked look fired at 18:50:53 UTC. Frozen at the look: n = 1,701 primary trades, mean **-16.61%** per $1 traded, day-clustered 95% CI **-22.85% to -11.18%**, hit rate 19.99%, mean entry price $0.2288, 6 UTC day clusters. The locked rule ends the test: no extension to 3,400 and no real money was ever involved. The public feed is frozen at the look.

- Site: https://er4l1m4d.github.io/bayse-edge-watch/
- Feed: https://er4l1m4d.github.io/bayse-edge-watch/data/status.json
- Pre-registration: [PREREGISTRATION_FORWARD_SHADOW.md](PREREGISTRATION_FORWARD_SHADOW.md)

## What is on the site

A multi-page static app. Navigation is by hash route, so every page works on GitHub Pages with no server rewrite:

| Route | Page | What it shows |
| --- | --- | --- |
| `#/dashboard` | Dashboard | Outcome card (the KILL verdict after the look), progress toward N = 1,700, coverage chart, logging-by-time-of-day heatmap, signals by asset, next scheduled samples, latest rows, token marks. |
| `#/progress` | Progress | The single decision number, schedule pace, daily volume, the row-to-primary-trade funnel, the life of one 15-minute window and the whole-test timeline, all frozen at the look. |
| `#/signals` | Signals | Side mix, per-asset eligible counts, sample point mix, gap and entry-price histograms, and the latest rows with their outcomes after the look. |
| `#/coverage` | Coverage & Health | Overall coverage at the look, 4-hour blocks, the window-by-window grid (one marker per 15-minute window, oldest first, P1 on top and P2 below), and data-health counters. |
| `#/outcome` | Outcome | The result after the single look: verdict, mean return and interval, how the locked rule decided, equity curve, breakdowns, every one of the 1,701 primary trades, and what the result can and cannot say. |
| `#/method` | Method | The setup, the locked rules, the four measurement steps and a worked example from the latest eligible signal. |
| `#/settings` | Settings | Appearance (auto, light, dark), UTC or local time, auto-refresh, and live data-source details. Stored in this browser only. |
| `#/help` | Help | Searchable FAQ with topic tags and jump links. |

On phones the main sections sit in a fixed bottom tab bar, and Outcome, Method, Settings and Help open from a More sheet. Charts are tappable and publish a text readout to screen readers, so no value is hover-only. The theme follows the device by default and can be forced for previews with `?theme=light` or `?theme=dark`. `prefers-reduced-motion` is respected.

**No outcome data appeared before N = 1,700.** The publisher that builds `data/status.json` enforced this and refused to push a pre-N payload that failed its leak check. On the cycle where the 1,700th primary trade resolved (24 December 2026, 18:50:53 UTC, 1,701 trades frozen at the look), the outcome card unlocked with the mean return, day-clustered 95% interval, hit rate, equity curve, every trade and the KILL verdict from the locked decision rule.

**The feed is frozen at the look.** `src/edge_watch_payload.py` cuts the raw CSV at the look instant, blanks outcomes for rows that had not resolved by then, and publishes exactly the trades counted at the look (1,701). Rows logged later cannot move any public number. The logger is stopped and the test is closed.

The raw CSV and raw quote logs contain outcomes and are **not** published here. The sanitized feed `data/status.json` is the only data source for every page. If the feed cannot be reached, the app falls back to a build-time sanitized snapshot, and marks it as "Bundled snapshot" in Settings.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The entire built app: markup, styles, fonts and scripts are inlined into this one file. |
| `assets/tokens/` | `hype.png`, `bnb.svg` and `doge.png` marks used beside asset names. |
| `assets/fonts/OFL.txt` | SIL Open Font License text for Geist and Geist Mono. |
| `assets/favicon.svg`, `assets/apple-touch-icon.png` | Site mark. |
| `data/status.json` | Sanitized feed frozen at the single look (result and all 1,701 primary trades). Built on the shadow host by the publisher. Not stored in the source tree. |
| `PREREGISTRATION_FORWARD_SHADOW.md` | Locked design, endpoint, and decision rule. |

## Fonts and token marks

- **Geist and Geist Mono** are self-hosted under the SIL Open Font License (text in `assets/fonts/OFL.txt`). The four latin / latin-ext woff2 files live in `site/src/assets/fonts/` and are embedded into `index.html` as base64 data URIs at build time, so the page makes no font requests to any third party.
- **`hype.png`** is the Hyperliquid mint mark (the glyph from the official app icon, transparent background). It sits on a dark `#11131c` tile so it stays legible on light and dark themes.
- **`bnb.svg`** is the branded BNB token SVG from the Web3icons set (`class="web3icons"`). **`doge.png`** is the gold coin mark with the white Ð supplied for this site by the project owner, cropped to a transparent circle so the coin sits cleanly on light and dark themes. Token marks are used only to identify the asset being tracked and remain trademarks of their respective owners.

## Build from source

The source lives in `site/` (React 19, Vite 7, Tailwind CSS 4, TypeScript, `vite-plugin-singlefile`). The build writes the deployable site straight into this folder and empties it first, so `data/` is never kept by a build.

```sh
cd site
npm install
npm run typecheck
npm run build
```

That produces `web/index.html` plus `web/assets/**`, `web/.nojekyll` and this `web/README.md` (copied from `site/README.md` by the `postbuild` step). The build empties `web/` first, so any temporary `web/data/` is wiped on every rebuild.

For a local preview, run the build, then provide a feed at `web/data/status.json` (copy the deployed feed, or build one on the shadow host with `python src/edge_watch_payload.py`) and serve `web/` with any static server. Remove the temporary `web/data/` before handing the folder over or committing, so no feed file other than the publisher-staged one is ever committed.

## Decision rule (locked before the first trade)

- **GO**: mean return per trade above +3%, and the lower bound of the 95% day-clustered bootstrap interval above zero.
- **KILL**: mean return at or below +1%.
- **EXTEND**: anything in between: one extension to N = 3,400, then GO if the GO rule holds, otherwise NO-GO.

## Hosting

GitHub Pages, branch `main`, root directory. The site is static and can be served by any web server.

Published by a small Python loop on the shadow host (`src/publish_edge_watch.py`): it builds the payload from the test CSV, freezes it at the single look (`LOOK_LOCK_UTC = "2026-12-24T18:50:53Z"`), refuses to push if a pre-N leak check fails, stages `web/**` plus `data/status.json` and the pre-registration, rolls a single commit and force-pushes `main` only when the payload content changed. The publisher loop stays up only to keep the frozen feed online; the shadow logger is stopped. The page re-fetches `data/status.json` every 60 seconds while auto-refresh is on.

## Notes

- All times are UTC unless the time display is switched to local in Settings.
- Prices are US dollars per share that pays $1 if the outcome is right.
- Not financial advice. Not affiliated with Bayse or Polymarket.
