# Board approval request — About page implementation (first build)

**Prepared by:** Dan (CEO)  
**Date:** 2026-12-02  
**Status:** Awaiting board authorization. **Do not build** until this document is approved.  
**Assignee if approved:** Alex (Website Engineer)  
**Content source:** Morgan Phase 1 draft + readiness review  

**Reviewed inputs:**  
- Morgan: `content/ABOUT_READINESS.md` on branch `board/about-content-readiness-minimum-client-f-099ec768` (commit `c28d50c`)  
- Alex: `IMPLEMENTATION_PLANS/ABOUT_TECH_READINESS.md` + doc reconcile on PR https://github.com/CESAR-JARAMILLO/swipex/pull/3 (commit `bad509d`)  
- Plans: `IMPLEMENTATION_PLANS/foundation-pages.md`, `IMPLEMENTATION_PLANS/reusable-page-structure.md`  
- Draft: `content/drafts/about.md`  

**Note:** Employee readiness files currently live on those branches/PR, not yet on `main`. Merge or fold them before or with the About build PR. Do not recreate the readiness memos.

---

## 1. Objective

Ship a claim-safe `/about.html` that strengthens entity/credibility signals and supports the San Bernardino lead path, without inventing client facts or changing the homepage conversion flow.

## 2. Recommended path

**Reduced About (intentional omissions)** — proceed without waiting on the full client interview.

| Ship | Omit until client answers |
|---|---|
| About SwipeX framing; San Bernardino primary market | Named reviewer / “who you meet” byline (**A1**) |
| What we do (rates, fees, volume; 30-minute review) | Legal / DBA line (**B7**) |
| How booking works; same Calendly CTA | Agent / ISO / processor wording (**B8**) |
| No phone/email; no-obligation ≠ free | Office address / visit language (**B9–B10**) |
| Link to statement-review only when that URL exists | Named secondary cities (**B11**) |

**Alternative:** Full About — wait for client answers to **A1, B7–B11** (confirm **A6** omit phone/email) before authorizing Eng.

CEO recommendation: approve **reduced About** now so expansion starts; collect A1/B7–B11 in parallel for a follow-up content pass.

## 3. Scope (if authorized)

**In scope**
- Create `about.html` from approved draft with `[NEEDS CLIENT]` markers stripped (omit those sections; do not invent answers).
- Interior page structure per existing HTML/SCSS conventions (`reusable-page-structure.md` / homepage head-nav-footer pattern).
- Unique title, meta description, canonical, Open Graph URL for `https://www.swipexthefee.com/about.html`.
- Review CTAs: “Review My Processing Costs” → `https://calendly.com/vicbarrios24/30min`, same tab, `data-booking-url`.
- Add `about.html` to `scripts/publish-site.js`.
- Add About to `sitemap.xml` only if the page is approved to publish.
- Homepage/footer (and interior nav) text links to About when the URL ships.
- Preserve existing GA4 instrumentation (`booking_click` / `cta_click` / `calculator_use`).
- Responsive layout + basic a11y smoke; `npm run build` clean; no private docs in `site/`.

**Out of scope**
- Thank-you page, Calendly redirect, `generate_lead`
- Statement-review, San Bernardino merchant-services, or guide HTML
- LocalBusiness / address / Review schema
- Analytics exports, GSC deep analysis, paid ads, stack changes
- Publishing unverified byline, DBA, NAP, rates, or savings claims

## 4. Dependencies

| Dependency | Status |
|---|---|
| Board authorization of this assignment | **Required** |
| Copy path choice (reduced vs full) | **Required** — CEO recommends reduced |
| Phase 1 About draft | Ready (Morgan: ready with omissions) |
| Tech plans / reusable structure | Ready (Alex: almost ready; authorize + copy path) |
| Client facts A1, B7–B11 | Not required for reduced path if sections omitted |
| Merge readiness branches/PR into the Eng base | Board merge of PR #3 + Morgan branch (or include in About PR) |
| Analytics / thank-you | Deferred — non-blockers |

## 5. Deliverables

1. Isolated Eng branch/PR with `about.html` + publish allowlist + sitemap/nav updates as approved.  
2. Verification notes: build, CTA same-tab, mobile, a11y smoke, claim check, `site/` hygiene.  
3. No production merge/deploy by Eng — board handles merges/pushes.

## 6. Acceptance criteria

- [ ] Same Calendly URL, same tab, `data-booking-url` on review CTAs  
- [ ] Unique title/meta/canonical/OG for `/about.html`  
- [ ] Minimal Organization schema only if useful; no Review / AggregateRating / LocalBusiness / invented NAP  
- [ ] No phone/email; no “free” review; no savings/rate guarantees; no unverified byline  
- [ ] All `[NEEDS CLIENT]` / unknown sections omitted from published HTML  
- [ ] `about.html` in `publish-site.js`; `npm run build` succeeds; `site/` has no private docs or SCSS source  
- [ ] `sitemap.xml` updated only if page is approved live  
- [ ] Homepage/footer link to About when URL ships; do not link to statement-review until that page exists  
- [ ] Existing GA4 events preserved; no `generate_lead`; no thank-you page  
- [ ] Stack unchanged (HTML/SCSS/vanilla JS → Netlify `site/`)

## 7. Decisions requested from the board

1. **Authorize** this About implementation assignment for Alex — or request changes.  
2. Confirm path: **reduced About now** (recommended) vs wait for full entity facts.  
3. Merge employee doc branches/PR #3 into the Eng base before or with the build.  
4. Continue collecting client facts **A1, B7–B11** (and confirm **A6**) for a later About enrichment pass.  
5. Reminder: no production merge/deploy without explicit board action after the Eng PR.

---

## 8. After approval — suggested Eng ticket title

`Implement reduced /about.html (board-authorized)`

Point Alex at this file, `content/drafts/about.md`, `content/ABOUT_READINESS.md`, and `IMPLEMENTATION_PLANS/ABOUT_TECH_READINESS.md`.
