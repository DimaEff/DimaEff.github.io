# dimaeff.github.io

Personal CV site for Dmitry Fominienkov — plain text, centered, TextEdit-style, with
automatic light/dark themes. Static files only, no build step.

Live: <https://dimaeff.github.io/>

## Content

- `index.html` — semantic HTML version of the CV (all content is in the static markup).
- `styles.css` — TextEdit-like layout: monospace, 72ch column, `prefers-color-scheme`.
- `cv.txt` — the original plain-text CV, exact formatting and separators.
- `llms-full.txt` — the full CV as Markdown for LLMs and agents.
- `cv.json` — the CV in JSON Resume format for parsers.
- `llms.txt` — agent index following <https://llmstxt.org/>.
- `robots.txt` / `sitemap.xml` — crawler policy (AI crawlers allowed) and sitemap.
- `404.html` — same style, `noindex`.

## Updating

Edit the text in `index.html`, then keep `cv.txt`, `llms-full.txt`, and `cv.json` in sync.
`cv.txt` is the source of truth for wording and dates; the other three are derived copies.
Commit to `main`; GitHub Pages rebuilds automatically.

## Analytics

Cloudflare Web Analytics (cookie-less) is included in `index.html`. The dashboard is in
the Cloudflare account under Web Analytics for `dimaeff.github.io`.

## Deploy

Hosted on GitHub Pages from the `main` branch root. `.nojekyll` disables Jekyll so files
such as `llms.txt` and `cv.json` are served as-is.
