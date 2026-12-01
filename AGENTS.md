# AGENTS.md

Static one-page marketing site for **Prefabricado Samuel** (prefab houses, Costa Rica). Plain HTML/CSS plus a small progressive-enhancement menu script — no package manager, build step, tests, or lint config. Content is in Spanish.

## Layout

- `index.html` — the entire site. Section IDs: `#hero`, `#promociones`, `#planos`, `#cajones`, `#trabajos`, `#contacto` (plus unanchored `.destacados` and `.catalogo`).
- `style.css` — all styles. Images/video/logo sit in the repo root next to the HTML.
- `menu.js` — only mobile menu logic; toggles `.is-open` and updates `aria-expanded`. Desktop nav never depends on it.
- `.github/workflows/static.yml` — deploys the repo root to GitHub Pages on push to `main` (or manual dispatch).

## Editing

- No templating/CMS: every model, price and WhatsApp link is hardcoded. The three main models and prices appear **twice** (cards in `.destacados` and again in `.catalogo`), each with its own `wa.me/50662694744?text=...` link — update both copies.
- Phone `6269-4744` / `+50662694744`, `prefabricadossamuel@gmail.com`, and the `wa.me` URLs are repeated throughout; a contact change touches many links.
- Nav links are in-page anchors. Keep section IDs in sync when renaming; `#promociones` exists but has no nav entry.
- Styles are grouped by section and use tokens in `:root` (`--color-*`, `--header-height`). Media queries live at the end; `--header-height` feeds `scroll-margin-top`, so update it if the mobile header height changes. Keep the `html.js .nav-links` rules paired with `menu.js`.
- Content is UTF-8; keep accents, `₡`, and asset filenames intact.

## Asset filename gotchas

- Names contain spaces, accents, and a **trailing space before the extension**: `cajon 6x7.50 .jpg`, `diseño.jpg`, `Casa 6x7.50 con baño en la cocina.jpg`. `index.html` matches these exactly; renaming an asset requires editing the HTML too.
- `casa 42 mts.jpg` and `casa de 42 mts.jpg` are distinct files used in different sections — do not consolidate.
- Many root files are unused (`log central.png`, `encabezado.jpg`, `logos--whatsapp-icon.png`). Grep `index.html`/`style.css` before deleting any asset.
- All page images are local: `portada.jpeg` is the presentation image and `imagen de camion 1.jpg` is the video poster. Only the WhatsApp and phone/email links go off-site.

## Verify

- No lint/test/typecheck. Preview with `python -m http.server 8000` (or open `index.html`) and check the `1023px` (menu), `768px` and `450px` (layout) breakpoints.
- Mobile nav: confirm the button toggles the panel, links close it, Escape closes it and returns focus, and the desktop nav still renders when JavaScript is unavailable.
- Deploy is just a push to `main`; the workflow uploads the whole repo root with no build step, so every committed file is published. Pages setup relies on `secrets.PAGES_TOKEN` (`enablement: true`) — if the deploy fails at "Setup Pages", check that secret first.
