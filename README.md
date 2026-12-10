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

## Photos

All photos live in `images/` as compressed `.webp` files. To swap or add one:

1. Put the new file in `images/` (`.jpg` or `.webp`, about 2000px on the long side is plenty).
2. In `index.html`, find the `<img>` and change its `src`, the `width`/`height` to the photo's real size, and the `alt` text.
3. Photos are cropped to their frame automatically (`object-fit: cover`), so exact sizes don't matter.

`images/og.png` is the link preview image shown on LinkedIn, Slack, and iMessage.

## Preview locally

```sh
python3 -m http.server 8080
# open http://localhost:8080
```

## Security headers

`netlify.toml` sets a strict Content-Security-Policy (`default-src 'none'`, self-hosted assets only, no scripts). If you ever add a script, analytics, or an embed, you must allow its origin in the CSP or it will be blocked.
