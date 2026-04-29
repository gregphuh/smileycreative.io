# smileycreative.io

The marketing and parent-company website for **SmileyCreative LLC** — an independent, engineer-led digital studio headquartered in McKinney, Texas. Makers of [Milely](https://milely.io), [Next Storage](https://mynextstorage.com), and other private label products.

## Stack

Static site. No build step. Hand-written HTML, CSS, and vanilla JS.

- `index.html` — landing page (single-file: HTML + CSS + JS)
- `404.html` — branded 404
- `privacy.html` — privacy policy
- `terms.html` — terms of use
- `assets/` — favicon, OG card, logo
- `brand/` — brand guidelines + logo SVGs

## Local preview

```bash
python3 -m http.server 4321
# open http://localhost:4321
```

## Deployment

Hosted on **Cloudflare Pages**, source from this repo, custom domain `smileycreative.io`. Push to `main` redeploys automatically.

The `_headers` file configures cache and security headers for Cloudflare Pages. The `CNAME` file is also present for GitHub Pages compatibility if needed as a fallback.

## License

© SmileyCreative LLC. All rights reserved.
