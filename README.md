# Rise Strong — holding page

A static "coming soon" page for Rise Strong with Gemma, built from the Claude design (desktop 1440×900 and mobile 390×844 boards). No build step — plain HTML, CSS and SVG.

## Files

- `index.html` — the page (responsive: mobile layout below 768px, desktop layout above)
- `assets/logo.svg` — the Rise Strong with Gemma logo
- `assets/favicon.svg` — browser tab icon (the logo mark)
- `.nojekyll` — tells GitHub Pages to serve the files as-is

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `rise-strong`).
2. Upload everything in this folder to the repository root (including `.nojekyll` and the `assets` folder).
3. In the repository go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then **Save**.
4. After a minute the page is live at `https://<your-username>.github.io/<repo-name>/`.

To use your own domain later, add it under **Settings → Pages → Custom domain**.

## Preview locally

Open `index.html` in a browser.
