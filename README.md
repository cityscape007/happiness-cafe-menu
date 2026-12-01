# Happiness Café — Menu website (full source)

Owner: Cityscape Lifestyle Ltd. This repo is the **complete source** of the Happiness Café menu site.
It is plain static HTML/JSON/images — **no server, no database, no build step, no developer needed.**
Anyone with a free Cloudflare / GitHub / Netlify account can host it in about 5 minutes.

## What is in here

| Path | What it is |
|---|---|
| `index.html` | The whole site (home, menu, dish "vibe" stories). All CSS + JS inline. |
| `menu.json` | Menu data: categories → dishes (`n` name, `p` price, `i` image path, `d` description). Taken from Odoo POS (company "Happiness"). Category order here = order on the page (coffee & drinks first). |
| `img/<odoo-template-id>.webp` | Full-size dish photos (real Odoo photos, sharpened, not AI-generated). |
| `t/<odoo-template-id>.webp` | Small thumbnails used in the list (fast on phones). |
| `a/` | Home page assets: hero video (`hero.mp4`), chef photos, etc. |
| `videos.json` | Empty `{}` (per-dish videos were removed on purpose). |
| `wp-embed/` | The snippets that put the menu inside the WordPress pages (see below). |

## Option A — host on Cloudflare Pages (what is used now)

1. Cloudflare dashboard → Workers & Pages → Create → Pages → **Connect to Git** → choose this repo
   (or **Upload assets** and upload the files from this repo).
2. Framework preset: **None**. Build command: *(empty)*. Output directory: `/` (repo root).
3. Deploy. You get `https://<project>.pages.dev`.

Current live project name: `happiness-demo` → https://happiness-demo.pages.dev (do not delete it unless you move to a new host).

## Option B — GitHub Pages (free, no Cloudflare needed)

Repo → Settings → Pages → Source: *Deploy from a branch* → `main` / root → Save.
(A private repo needs a paid plan for Pages; make the repo public, or use Option A/C.)

## Option C — Netlify / any static host

Drag-and-drop the repo folder onto https://app.netlify.com/drop (or upload to any web host's `public_html`).

## The site modes (URL hash)

* `…/` — full demo site (hero, story, menu, chefs, reservation).
* `…/#embed` — **menu only** (used on the "Our Menu" page).
* `…/#home` — top-10 signature dishes only (used on the Home page).
* `…/#story=<id>` — one dish story full screen (opened by the WordPress page when a dish is tapped).

## How it is connected to WordPress (happiness.cafe)

The WordPress site only contains an `<iframe>` pointing to this menu site, plus a small script
(`wp-embed/parent-script.js`) that: auto-sizes the iframe (no inner scrolling), makes it full width,
opens dish stories full-screen, and tells the menu which dish is in the centre of a phone screen.

* **Our Menu** page (ID 791) → `wp-embed/our-menu-page.html` (`#embed`)
* **Home** page (ID 2422) → `wp-embed/home-page.html` (`#home`)
* Backups of the *old* WordPress pages are saved as **draft** pages in WP admin:
  "Our Menu (backup of old page, 2026-12-01)" (ID 3615) and "Home (backup of old page, 2026-12-01)" (ID 3617).

If the menu host URL changes, edit `src="…"` in the iframe and `var O='…'` in the script on both pages.

## If the WordPress site / old hosting goes away

`index.html` is a full website by itself. Deploy this repo (Option A/B/C), point the domain `happiness.cafe`
at it, and you have a working site without WordPress. The "Reserve" buttons link to
`https://happiness.cafe/contact-us/` — change those links in `index.html` (search `contact-us`) if the domain/page changes.

## Updating the menu (prices, new dishes)

Prices/dishes are **not** synced automatically from Odoo — this is a static copy.
To change something: edit `menu.json` (name `n`, price `p`, description `d`), commit, and the host redeploys.
For a new dish photo: export it from Odoo (`/web/image/product.template/<id>/image_1920`), save as
`img/<id>.webp` (about 1500px wide) and a small copy as `t/<id>.webp` (about 256px), then set `"i": "img/<id>.webp"` in `menu.json`.

## Notes

* Fonts load from Google Fonts; everything else is local.
* No cookies, no tracking, no backend, no API keys anywhere in this repo.
* Dish descriptions came from the live happiness.cafe menu; about 77 dishes have none.
