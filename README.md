# harlanharris.com

Personal site for Harlan Harris. Plain HTML and CSS, no framework, no build step, no JavaScript. Hosted on Netlify.

## Files

| File | What it is |
| --- | --- |
| `index.html` | All page content. Each section is marked with a `<!-- ===== NAME ===== -->` comment. |
| `styles.css` | All styling. Colors and fonts are variables at the top under `:root`. |
| `images/` | Photos. Placeholders are `.svg` files until real photos replace them. |
| `fonts/` | Self-hosted fonts (Fraunces, Inter Tight, JetBrains Mono; SIL OFL). |
| `netlify.toml` | Hosting config and security headers (CSP, HSTS, etc.). |
| `404.html` | Not-found page. |

## Editing copy

Open `index.html`, find the section, change the text, commit. Netlify redeploys automatically on push to the main branch, and builds a preview for every pull request.

## Swapping a photo

1. Export the photo as `.jpg` or `.webp`, about 2000px on the long side.
2. Put it in `images/` (e.g. `images/portrait.jpg`).
3. In `index.html`, search for `PHOTO:` to find the slot and change the `src` (e.g. `/images/portrait.svg` → `/images/portrait.jpg`). Update the `width`/`height` attributes to the photo's real size and the `alt` text to describe it.
4. Photos are cropped to fit their frame automatically (`object-fit: cover`), so the exact size doesn't matter.

Slots: `portrait` (hero headshot), `work` (candid at work), `baseball-action`, `baseball-team`, `off-the-clock`.

## Preview locally

```sh
python3 -m http.server 8080
# open http://localhost:8080
```

## Security headers

`netlify.toml` sets a strict Content-Security-Policy (`default-src 'none'`, self-hosted assets only, no scripts). If you ever add a script, analytics, or an embed, you must allow its origin in the CSP or it will be blocked.
