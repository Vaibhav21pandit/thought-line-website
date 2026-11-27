# PrepTrail — Website

Static educational site for Texas ISDs — **STAAR readiness, diagnosed**.

- **Stack:** Plain HTML + CSS + ~30 lines JS. No bundler, no framework, no backend.
- **Run:** `python3 -m http.server 8001` → http://localhost:8001
- **Palette:** Default + Forest+Cornflower via `?palette=forest-cornflower` (persisted to localStorage)
- **Logo:** `assets/vectorink-background-removed.png` (transparent brain, vector-ink)

## Structure
- `index.html` — single-page sections: STAAR First → Why Scores Mislead → How It Works → For Struggling Schools → Projected Gains → Coverage → FAQ → Contact (placeholder)
- `styles.css` — tokens from `prep-trail/static/mocks/product_ui_refresh.html`
- `assets/vectorink-background-removed.png` — primary logo (header 64×58, nav 88px)

## Deploy
Static only. Wire the contact form to your endpoint when ready and replace `hello@preptrail.example`.
