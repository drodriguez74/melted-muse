# Handoff

**Decision:** Replaced the "Bone & Bloom" prototype with a new brand direction — "Sugar Case" (teal/pink/mint, donut/macaron/cookie shapes) — per user, full rebrand, old docs not yet updated to match.

**Built:** 9-page static site (no build step): `index.html`, `shop.html`, `studio.html`, `journal.html` + 3 posts, `contact.html`, `wholesale.html`. Shared styles in `css/sugar-case.css`. All nav/footer links resolve to real pages; nav/footer logos link home.

**Logo iterations:** Nav = `assets/text-logo-pink.png` (flame+cup + arced wordmark, cut from `docs/design/text-logo.jpeg`, tinted pink). Footer = `assets/wax-seal-pink.png` (photographed wax seal, cut from `docs/design/pink-wax-seal.jpeg`). Both are clean transparent PNGs — earlier attempts using `wax-seals.jpeg`/`transparent-seal.jpeg` had shadow/overlap artifacts that kept causing halos; the newer source photos (pure white bg) fixed this. `favicon.ico` + `assets/favicon.png` built from the same flame icon.

**Current stage:** Site is visually complete and internally consistent across all 9 pages. Logos verified clean at deployed sizes in-browser.

**Not done / next:**
- `docs/brand-guidelines.md` and other docs still describe the old "Bone & Bloom" palette — not synced to Sugar Case.
- Contact form uses placeholder `mailto:` addresses (`hello@meltedmuse.co` etc.) — need real ones.
- Shop's 3 extra products (Old Fashioned, Fig Macaron, Funfetti) reuse existing glyphs, no unique art.
- No Vercel deploy check since the rebrand — confirm `assets/` and `css/` serve correctly in production.
- Price ladder/copy on Sugar Case pages not reconciled with `docs/product-line.md` or `docs/vision.md`.

## 2026-12-22: site content synced to Instagram (@meltedmuse2026)

All 18 pages (EN + ES) now describe what the posts show: soy wax melts, Pembroke Pines FL, WhatsApp ordering, Christmas 2026 kits ($28, orders closed), 2027 scents coming. Invented products, prices, emails, soy-coconut and cure-time claims removed. Journal filenames are unchanged but hold new articles. This supersedes the "Not done" items above about mailto addresses, shop glyphs and price reconciliation.

Open: real product photos; 2027 scents and melt prices; what "Fusion Drops" (IG bio) are; whether to keep the wholesale page.
