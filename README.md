# dominiquensanchez.github.io

My portfolio: health-tech projects, including the MeddieDose medication app, and undergraduate research.

Live at **https://dominiquensanchez.github.io** (GitHub Pages, published from `main`).

## What's here

- `index.html`: home page (projects, research, about, contact).
- `meddiedose/index.html`: the MeddieDose case study. `meddiedose/images/` holds its screenshots.
- `meddiedose/prototype/`: the clickable MeddieDose prototype, built from the `prototype` branch of [MeddieDose](https://github.com/dominiquensanchez/MeddieDose).
- `styles.css`: shared styles.

Plain HTML and CSS, no build step: edit a file, commit, and the site updates in a minute or two.

Text in yellow (`<span class="fill">…</span>`) is a placeholder to replace with your own words.

## Rebuilding the prototype

The prototype is the `prototype` branch built with two changes for GitHub Pages: relative asset paths (`base: './'` in `vite.config.ts`) and hash-based links (`HashRouter` instead of `BrowserRouter` in `src/main.tsx`), so every screen works at `/meddiedose/prototype/`. Copy the build output (`dist/`) into `meddiedose/prototype/`, then copy the portfolio banner, the phone-frame `<style>` block and the small phone-size `<script>` from the old `meddiedose/prototype/index.html` into the new one (it lives in the built page, not the app).
