# Sapori Italiani

Brand website for **Sapori Italiani** — Italienische Feinkost von Guerrino Longhino, auf den Wochenmärkten in Vorarlberg (Feldkirch, Dornbirn, Bregenz).

Static site, no build step. Trilingual (DE / EN / IT) via a JS dictionary.

## Files

- `index.html` — single-page site
- `styles.css` — styling (mobile-first)
- `script.js` — i18n + mobile nav
- `assets/` — images (see `ASSET_PROMPTS.md` for generation prompts)
- `ASSET_PROMPTS.md` — image prompts for visual assets

## Local preview

Just open `index.html` in a browser, or:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Connected to Netlify — every push to `main` redeploys automatically.

Production: https://saporiitaliani.at
