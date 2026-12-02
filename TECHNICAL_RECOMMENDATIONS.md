# Technical recommendations — Phase 1

**Owner:** Dan (CEO), absorbing Alex lane after agent-launch failure  
**Date:** 2026-12-02  
**Status:** Planning only. No production implementation authorized by this document.  
**Inputs:** `TECHNICAL_BASELINE.md`, `BOOKING_TRACKING_OPTIONS.md`, `SEO_FOUNDATION.md`, `EXECUTION_BACKLOG.md`, `PROJECT.md`, `scripts/publish-site.js`

## 1. What can proceed without client facts or account access

| ID | Recommendation | Effort | Impact | Notes |
|---|---|---|---|---|
| T1 | Establish reusable static page pattern (shared head/nav/footer/CTA/analytics conventions + SCSS partials) before coding foundation HTML | S–M | High | See `IMPLEMENTATION_PLANS/reusable-page-structure.md` |
| T2 | Implement foundation trio + guide template **after** board approves copy + scope | M | High | Plans in `IMPLEMENTATION_PLANS/foundation-pages.md` |
| T3 | Extend `scripts/publish-site.js` allowlist for new HTML + `guides/` assets when pages ship | S | Required for Netlify | Do not publish `content/` drafts |
| T4 | Optional logo aspect-ratio CSS/intrinsic fix (`swipex-logo.webp` BP nit) | S | Low | Baseline BP 96; polish only |
| T5 | Document sitemap/canonical/a11y smoke checklist as Definition of Done for every new URL | S | Medium | Already outlined below |

## 2. Blocked on board / client / accounts

| ID | Item | Blocker |
|---|---|---|
| B1 | GA4 Realtime / key-event confirmation | Account export or access (`ANALYTICS_CHECKLIST.md`) |
| B2 | GSC coverage / sitemap submission status | Account export or access |
| B3 | Thank-you page + Calendly redirect + `generate_lead` (Option A) | Board tracking approval + Calendly redirect capability (E21) |
| B4 | LocalBusiness / address / phone in schema or UI | NAP / GBP decisions |
| B5 | Review / AggregateRating schema | Never without verified reviews policy |
| B6 | Production merge/deploy of any new pages | Explicit board approval |

## 3. Prioritized technical backlog (for board approval)

### P0 — Board-owned (measurement / facts)
- Analytics export package  
- Client questionnaire priority items  
- Confirm Calendly redirect support  

### P1 — Engineering after draft + fact gate + board scope approval
1. Reusable page structure scaffolding (still no framework)  
2. `/about.html`, `/statement-review.html`, `/merchant-services-san-bernardino.html`  
3. Homepage text links to statement-review + About (keep one primary CTA)  
4. `sitemap.xml` + index-request notes when live  
5. `/guides/` template + guides 1 and 5 HTML from approved copy  

### P2 — After P1 or when authorized
- Option A thank-you + `generate_lead` (never on `booking_click`)  
- Logo aspect nit  
- Vertical pages (salon/retail) only after quote reuse + copy approval  

### Explicitly deferred
- Frameworks, bundlers, CMS, Tag Manager, ad pixels, Netlify Functions (Option B) without separate board approval  
- City doorway pages, program-offer pages, savings calculator math  

## 4. Analytics rules to preserve in every build
- `booking_click` = outbound review CTA click (beacon + same-tab)  
- `cta_click` = diagnostic only (“Use my own numbers”)  
- `calculator_use` = homepage calculator only  
- `generate_lead` = thank-you / confirmed completion only — **not authorized to ship yet**  
- No PII in event params  

## 5. Definition of Done (any future page PR)
- [ ] Same Calendly URL, same tab, `data-booking-url` on review CTAs  
- [ ] Unique title/description/canonical; Organization schema minimal  
- [ ] Mobile layout + keyboard / basic a11y smoke  
- [ ] `npm run build` succeeds; `site/` excludes private docs and SCSS source  
- [ ] Sitemap updated only for URLs actually published  
- [ ] No unverified business claims  

## 6. Board approval gates before coding starts
1. Approve this recommendation order (or revise).  
2. Approve which pages ship in the first Eng ticket (trio only vs trio + guides).  
3. Confirm fact lock status for About byline / deliverable language (or accept `[NEEDS CLIENT]` omissions).  
4. Separate approval for thank-you / `generate_lead`.  
5. Board handles merge to `main` and production deploy.
