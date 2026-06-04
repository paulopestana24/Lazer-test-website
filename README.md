# Lazer — Sailing Experiences

Marketing website for **Lazer Sailing Experiences** — private classic-yacht charters and a
learn-to-sail academy in Madeira Island, Portugal, led by Yacht Master Alexandre Pestana.

Single-page, mobile-first static site (no build step).

## Tech
- One `index.html` with [Tailwind CSS](https://tailwindcss.com) via CDN (inline config) and Google Fonts (Fraunces + Plus Jakarta Sans).
- Brand assets in `brand_assets/` (logos) and `assets/` (photography).

## Local preview
```bash
node serve.mjs        # serves the folder at http://localhost:3000
```
Optional screenshots (headless Chrome): `node screenshot.mjs http://localhost:3000 [label] [--mobile] [--at=#section]`

## Deploy (Vercel)
This is a fully static site, so **no build is required**:
1. In Vercel, **Add New → Project → Import** this GitHub repo.
2. Framework preset: **Other**. Build command: *(none)*. Output directory: `./` (root).
3. Deploy, then add your custom domain under **Project → Settings → Domains** and point your DNS as Vercel instructs.

Every push to `main` then auto-deploys.

## Notes
- Booking calendar is a polished **visual demo** (no live availability/payment yet).
- The quote form is front-end only — wire it to email or a form service (e.g. Formspree) before launch.
- Several images and the skipper's exact Yacht Master credentials are **swap-ready placeholders** (marked in `index.html`).
