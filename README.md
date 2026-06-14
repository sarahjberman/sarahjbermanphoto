# sarahjbermanphoto.com

Placeholder landing page for **sarah j berman photo** — an archival scrapbook wall
with a static centered title and flip-to-reveal handwritten captions on each print.

- Single static `index.html`, no build step, no dependencies to install.
- Hosted on GitHub Pages, served at the custom domain in [`CNAME`](CNAME).

## Editing

Open `index.html` and edit directly. The page is self-contained (CSS + a small inline
`<script>`). The display face **Anaktoria** is self-hosted in [`fonts/`](fonts) (no
third-party dependency); Roboto Mono, Hanken Grotesk, and Caveat load from Google Fonts.
Placeholder photos load from picsum.photos until real images are added.

### Fonts

- `fonts/anaktoria.woff2` (+ `.woff` fallback) — Anaktoria by George Douros, free for
  any use. Declared via `@font-face` at the top of the `<style>` block in `index.html`.

### Swapping in your own photos

1. Drop image files into an `images/` folder in this repo.
2. In the `PHOTOS` array near the bottom of `index.html`, give each entry a `src`,
   an `orient` (`"p"` vertical / `"l"` horizontal — the only two frame sizes), and
   a `note` (the handwritten caption on the back), e.g.

   ```js
   { src: "images/mara-snow.jpg", orient: "p", note: "Mara, the morning the snow finally broke." },
   ```

3. The render loop prefers `p.src` when present and falls back to a grayscale
   placeholder otherwise. The wall lays out as masonry columns (4 / 3 / 2 / 1 by
   width) and deals prints out round-robin, so the top row is always full.

## Local preview

```bash
python3 -m http.server 8137
# then open http://localhost:8137
```
