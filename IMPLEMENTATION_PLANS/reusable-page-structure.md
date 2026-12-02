# Reusable page structure (existing stack)

**Status:** Recommendation only. No framework, templating engine, CMS, or bundler.

## Goal
Keep HTML/SCSS/vanilla JS, reduce copy-paste drift across foundation pages and guides, and keep `scripts/publish-site.js` as the publish boundary.

## Recommended approach (lightweight)

### A. Convention-first (ship first if Eng time is tight)
Document a **page checklist** and a **reference HTML skeleton** (commented) that each new page copies:
- Shared `<head>` pieces: charset, viewport, gtag snippet (`G-LDMKLF3QVM`), favicon, `/css/styles.css`
- Per-page title, description, canonical, OG/Twitter
- Optional Organization JSON-LD (homepage facts only; do not invent NAP)
- Skip link → `#main`
- Header: logo → `/`, nav links, one primary booking CTA
- Footer: legal links, optional About / statement-review text links, booking CTA, no phone/email
- `js/main.js` for nav toggle + booking beacon behavior

### B. Build-time HTML partials (optional later, still no framework)
If duplication hurts, add a tiny Node stitch step used only in `npm run build` (e.g. include comments `<!-- include:header -->` replaced by files under `partials/`). **Requires board approval** as a small architecture change even though dependencies stay at `sass` only. Default recommendation: **defer** until three-plus pages prove pain.

### SCSS
- Continue partials under `scss/` (`_header`, `_footer`, `_buttons`, new `_prose` or `_guide` for long-form)
- Compile compressed to `css/styles.css`; never publish maps

### JS
- Reuse `js/main.js` booking click handler via `data-booking-url`
- Guides/foundation pages should not fork analytics logic

### Publish allowlist
When pages exist, extend `scripts/publish-site.js` `files` array. Never add `content/`, `PROJECT.md`, `IMPLEMENTATION_PLANS/`, or SCSS source to `site/`.

## Header/nav evolution
Today nav is homepage in-page anchors (`#how-it-works`, `#savings`, `#faq`). For multi-page:
- Keep homepage anchors on `/`  
- On interior pages: link Home, Statement review, About (when live), and the booking CTA  
- Avoid bloated mega-nav  

## Sticky CTA
Homepage sticky bar can remain homepage-only initially. Interior pages may use a single in-content + header CTA to avoid layout risk; optional sticky later with board OK.
