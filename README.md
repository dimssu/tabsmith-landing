# Quarto — landing page

Marketing landing page for **Quarto**, a privacy-first Chrome extension for
smart, on-device tab grouping, reminders, and per-URL notes.

It is a single self-contained `index.html` plus two self-hosted Literata
font files: no build step, no dependencies, and no external network
requests — not even web fonts. For a product whose whole point is that
nothing leaves your machine, a page that phones home to zero servers is
the message.

## Develop

The page lives in the main repo at `quarto/site/` and is synced here for
deployment. Serve the folder:

```bash
python3 -m http.server 4000
```

Then visit http://localhost:4000.

## Deploy

Static site. Vercel serves `index.html` at the root with no build step.
Pushing to `main` deploys.
