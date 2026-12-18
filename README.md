# Alexa portfolio

Local source of truth: this folder.  
Live site: [alexacarmonaportfolio.com](https://alexacarmonaportfolio.com) from [github.com/alexacarmona/portfolio](https://github.com/alexacarmona/portfolio) (`main`, GitHub Pages + Fastly).

## File index

- **index.html** — the whole site (hash routes, photography, design, raw, about)
- **opt/** — web-sized images the site actually loads
- **videos/** — web MP4s only (`alexa_x_world_cup.mp4` is `?v=2`, moov-first)
- **favicon.ico** + PNG icons — registered A, cache-bust `?v=3`
- **README.md** — this file
- Root JPEGs / `.MOV`s — originals. **Do not commit or push them.**

Empty hash and `#photography` are the photography home. Nav label is **design** (`#design`), not works.

## Preview

Local server from this folder (don’t rely on double-click):

```bash
python3 -m http.server 8766
```

Then `http://127.0.0.1:8766/`

## Publish

Alexa says **push** (or “go ahead and push”). Do not commit otherwise.

This folder **is** a git checkout of `github.com/alexacarmona/portfolio` `main`. Stage **only** the files that belong on the site:

```bash
git add -- index.html opt/the-new-file.jpg
# never: git add .   (root originals will go up)
```

Push with GitHub Desktop’s credential helper; unset `GIT_ASKPASS` or fetch/push can hang:

```bash
unset GIT_ASKPASS SSH_ASKPASS
export GIT_TERMINAL_PROMPT=0
ln -sf "/Applications/GitHub Desktop.app/Contents/Resources/app/git/libexec/git-core/git-credential-manager" /tmp/git-credential-manager
git -c credential.helper= -c credential.helper=/tmp/git-credential-manager push origin HEAD
```

No force-push. Stacked pushes to `main` cancel Pages builds — wait for the latest. Fastly HTML `max-age` is 600s; hard-refresh (Cmd+Shift+R) after a minute.

New images: long-edge **3200**, JPEG q90 in `opt/`. Do not push huge originals.

## Photography

- Hero (desktop): **Delta kit3 → Erika 19 → Viviene (`alexa_viv_32`) → ATL bikes**. Autoplay 3500ms.
- Hero (phone, max-width 800px): **Viviene first** (`viviene_alexa4` crop). `getHeroStartIndex()` + `html.hero-phone-start` so Delta does not flash.
- Grid: CSS columns, default **M / 4 cols**. Order is **`PHOTO_GRID_ORDER`** in `index.html` — locked. Do not transpose on resize or S/M/L. S/M/L only changes `--photo-cols`.
- Build the grid **once**, immediately. Cells have reserved aspect-ratio so reload does not shuffle.
- Delta Uniform kit 2027 (`id` 38): grid shows **kit2 + kit3** (`gridCount: 2`). Kit3 sits **under sunrise** (`1sunrise_proj11.jpg`). **kit35 is lightbox-only** (not on the grid).
- Hidden from photography (do not restore unless asked): studio Breadly (36), terra oil (37), press (35), dance sister (12). Kal Mar Grad is gone.

## Design (Works)

Order: **FIFA World Cup x SCADpro** (`id` 8) → Breadly (`id` 3) → rest. `CASE_PROJECT_ORDER` / `designDisplayOrder` = `[8, 3, 1, 0, 5, 7, 6]`.

FIFA credit: `Photography + Color Grade By Alexa Carmona`. Towers: 03, 23, **37** (We Bring the Hype), **21** (Hold the Moment), 01, 40, then `ATL_WAYFINDING.jpg`. Video `videos/alexa_x_world_cup.mp4?v=2`.

## Raw

Last row: `opt/raw_skaters.jpg` (skater test) and `opt/raw_chalk.jpg`. Hot dog (`raw35`) and magazine spread (`raw_spread`) are off the page.

## Cursor conventions (Alexa)

- Brief her / wait for go-ahead unless she already said go, push, or do it.
- Designer-short replies.
- Do not invent extra Delta kits (no kit12 / kit32).
- Do not lecture. Do not restore hidden series unless she asks.
- Pull images from **Downloads**, not chat pastes, when she says so.

## Live vs this folder (17 Dec 2026)

**Live `main`:** kit35 off the photo grid (lightbox only; grid is kit2 + kit3). Raw last row is skaters + chalk.
