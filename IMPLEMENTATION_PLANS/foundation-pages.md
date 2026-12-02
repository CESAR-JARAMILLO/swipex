# Implementation plans — foundation pages + guides

**Status:** Structure plans only. Do not build until board approves scope and copy.  
**Stack:** HTML5, SCSS, vanilla JS, Netlify `site/` via `npm run build`.  
**Booking URL:** `https://calendly.com/vicbarrios24/30min` same tab + `data-booking-url`.

Copy sources (unpublished): `content/drafts/*`, `content/INTERNAL_LINKING.md`.

---

## Shared requirements (every URL)

| Concern | Rule |
|---|---|
| Canonical / OG URL | `https://www.swipexthefee.com/<path>` |
| Schema | Minimal Organization only if useful; **no** Review, AggregateRating, LocalBusiness until NAP model confirmed |
| CTAs | “Review My Processing Costs”; never `target="_blank"` |
| Analytics | Existing gtag; `booking_click` on review CTAs; never `generate_lead` on click |
| A11y | Skip link, button names, `lang`, contrast, keyboard nav toggle |
| Build | Listed in `publish-site.js`; `npm run build` clean; no private docs in `site/` |
| Sitemap | Add URL only when page is approved to publish |
| robots.txt | Keep `Allow: /` + sitemap pointer unless a thank-you page needs `noindex` later |

---

## `/about.html`

**Repo file:** `about.html` (root) → copied to `site/about.html`  
**Sections:** intro, what we do, who you meet (omit or placeholder per fact lock), where we work, how to book, CTA  
**Nav:** interior pattern (Home, Statement review, CTA)  
**Links out:** `/statement-review.html`, `/`  
**Risk:** Publishing without A1 byline — prefer omit “meet Victor” until confirmed  

## `/statement-review.html`

**Repo file:** `statement-review.html`  
**Sections:** liftable intro, what we look at, what to bring, what you leave with, who it’s for, CTA, related guides when live  
**Links out:** guide 1, guide 5, `/`, `/about.html`  
**Do not include:** calculator widget (homepage owns it)

## `/merchant-services-san-bernardino.html`

**Repo file:** `merchant-services-san-bernardino.html`  
**Sections:** local intro, why statement-first, who it helps, path to review, CTA  
**Explicit exclusions:** homepage calculator, proof quote grid, full FAQ clone  
**Title/H1:** must differ from homepage (see draft)  
**Links out:** `/statement-review.html`, optional guides, `/about.html`

## `/guides/` pattern (guides 1 and 5)

**Recommended files:**
- `guides/how-to-read-a-credit-card-processing-statement.html`
- `guides/what-happens-in-the-30-minute-review.html`

(Exact slugs can match draft filenames; pick one scheme and stick to it in sitemap.)

**Template elements:**
- Prose layout (single column, readable measure)
- Answer-first intro
- H2 sections from draft outlines
- End band with primary booking CTA + link to statement-review
- Optional “Updated” date only if accurate

**SCSS:** new prose/guide rules; reuse buttons/header/footer  
**Do not** add a blog engine or markdown runtime to production unless board approves; author in `content/drafts`, Eng ports to HTML

## Homepage follow-ups (same Eng ticket or immediate after)
- Footer / how-it-works text link to statement-review  
- Footer link to About  
- Keep a **single** primary booking button style in header  

## Sitemap updates (when live)
Add:
- `https://www.swipexthefee.com/about.html`
- `https://www.swipexthefee.com/statement-review.html`
- `https://www.swipexthefee.com/merchant-services-san-bernardino.html`
- both guide URLs  

Then request indexing in GSC (board/account).

## Suggested Eng ticket breakdown (after approval)
1. Scaffold reusable head/nav/footer conventions + SCSS prose  
2. Build three foundation pages from approved copy  
3. Build two guides  
4. Wire homepage links + sitemap + publish-site allowlist  
5. Smoke: mobile, CTAs, build, a11y  

## Not in this plan (separate approval)
- `/thanks.html` + Calendly redirect + `generate_lead` (Option A)  
- Logo aspect-ratio nit  
- Vertical industry pages  
