# About page — technical readiness

**Date:** 2026-12-02  
**Scope:** Engineering readiness only. No production HTML build in this note.  
**Inputs:** `IMPLEMENTATION_PLANS/foundation-pages.md`, `IMPLEMENTATION_PLANS/reusable-page-structure.md`, `TECHNICAL_RECOMMENDATIONS.md`, `content/drafts/about.md`, `TECHNICAL_BASELINE.md`, board growth authorization.

---

## Ready to implement?

**Almost — not yet.** Stack and page plans are enough to build once the board authorizes a specific Eng ticket **and** copy is approved for publish (with client fact gaps handled by omission, not invention).

| Gate | Status |
|---|---|
| Stack / publish path (HTML + SCSS + vanilla JS → Netlify `site/`) | Ready — no architecture change required |
| Page plan (`/about.html` sections, CTAs, sitemap rule) | Ready — see `foundation-pages.md` |
| Reusable conventions (head/nav/footer/analytics) | Ready to follow convention-first skeleton; optional partials deferred |
| Draft copy (`content/drafts/about.md`) | Exists; still preliminary / unpublished |
| Board authorization for production About HTML | **Required before coding** |
| Board/client copy approval + fact omissions decided | **Required before publish** |
| Thank-you / `generate_lead` | **Out of scope** (deferred) |

Engineering can scaffold from approved copy without waiting on GA4/GSC account baselines. Incomplete client facts do **not** block an About build if `[NEEDS CLIENT]` sections are omitted rather than invented.

---

## Gaps

1. **Authorization:** No Eng implementation ticket for About has been authorized yet (docs/plans only).
2. **Copy approval:** Draft is claim-checked for launch rules but not board-approved for publish.
3. **Client facts (prefer omit until confirmed):**
   - A1 — reviewer byline / who the merchant meets
   - B7 — legal name / DBA beyond SwipeX
   - B8 — public agent / ISO / processor wording
   - B9–B10 — office visit vs service-area; any public address
   - B11 — expansion cities beyond San Bernardino primary
4. **Nav/footer wiring:** Interior About nav and homepage/footer text links land with the page (or immediately after); Statement review may still be absent — link only URLs that exist.
5. **Publish allowlist:** `scripts/publish-site.js` does not yet include `about.html`.
6. **Sitemap:** Add `https://www.swipexthefee.com/about.html` only when the page is approved to publish.
7. **Reusable structure:** Convention-first copy of the homepage head/nav/footer pattern is enough for v1; build-time HTML partials need separate board approval — defer.

---

## Acceptance checks (future About PR)

- [ ] Same Calendly URL (`https://calendly.com/vicbarrios24/30min`), same tab, `data-booking-url` on review CTAs
- [ ] Unique title, meta description, canonical, and OG URL for `/about.html`
- [ ] Minimal Organization schema only if useful; no Review / AggregateRating / LocalBusiness / invented NAP
- [ ] Skip link, keyboard nav, named buttons/links, contrast smoke
- [ ] Mobile layout readable; no phone/email; no “free” review; no savings guarantees or unverified byline
- [ ] `[NEEDS CLIENT]` / unknown sections omitted or clearly not published as facts
- [ ] `about.html` listed in `scripts/publish-site.js`; `npm run build` succeeds; `site/` has no private docs or SCSS source
- [ ] `sitemap.xml` updated only if the page is approved to go live
- [ ] Homepage/footer (and interior nav) link to About only when the URL ships
- [ ] Existing GA4 events preserved; **no** `generate_lead` and **no** thank-you page in this ticket

---

## Out of scope reminder

Thank-you page, Calendly completion redirect, and `generate_lead` completed-booking tracking are deferred per board decision. Do not attach them to an About implementation. Keep `booking_click` on outbound review CTAs only.
