# Melted Muse

Gallery-grade, hyper-realistic artisanal wax melts styled as gourmet confections — macarons, financiers, sculpted fruit, botanicals. Positioned as haute-pâtisserie artistry and collectible home decor, sold in curated box sets, deliberately against the craft-fair aesthetic.

This repository holds the brand's planning documents and the marketing-site prototype.

## Contents

| Path | What it is |
|---|---|
| `docs/` | Business planning — vision, product line, financial model, operations, go-to-market, brand guidelines, website brief, photography brief. Start with `docs/vision.md`. |
| `site/melted-muse.html` | Single-file interactive prototype of the marketing site. The design spec a Shopify Dawn theme gets tuned to match. |
| `CLAUDE.md` | Working guide for the repo — brand system, document map, prototype architecture. |

## Previewing the site

No build step. Serve the folder and open the file:

```bash
python3 -m http.server 8731 --directory site
# http://localhost:8731/melted-muse.html
```

The prototype is a single HTML file using Tailwind and Motion One from CDN. It is authored in Claude Artifact body-only format (no `<html>`/`<head>`/`<body>` wrapper).

## Status

Pre-launch. Phase 1 is a small proof-of-concept: made-to-order, organic marketing, validate before scaling. The near-term build target is Shopify + a lightly customized Dawn theme.
