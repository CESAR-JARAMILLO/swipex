# About content readiness — `/about.html`

**Date:** 2026-12-02  
**Owner:** Morgan (SEO & Content)  
**Sources:** `PHASE1_DELIVERABLES.md`, `content/drafts/about.md`, `content/briefs/about.md`, `content/CLIENT_VERIFICATION_FLAGS.md`, `CLIENT_QUESTIONNAIRE.md`, `PROJECT.md`, `GROWTH.md`  
**Scope:** Readiness only. No production HTML. Do not invent client facts.

---

## Verdict

**Ready with omissions.**

The Phase 1 About draft is claim-safe and structurally ready for Eng once the board authorizes a build. A full entity About (byline, legal line, office vs service-area, city list) is **not** ready until the minimum client facts below land. A reduced About can ship earlier if those sections are intentionally omitted—not filled with guesses.

Analytics exports and Calendly thank-you / `generate_lead` are **not** About publish blockers (board 2026-12-02).

---

## Minimum client information to finalize About

Prioritized for publication quality. IDs from `CLIENT_QUESTIONNAIRE.md`.

| Priority | ID | Fact | Why About needs it |
|---|---|---|---|
| P0 | **A1** | Reviewer full name + role | “Who you meet” byline; cannot treat homepage “Victor” as confirmed public identity |
| P0 | **B9–B10** | Office visit vs service-area only; any public address | “Where we work” without inventing NAP |
| P0 | **B7** | Legal name / DBA beyond SwipeX | Legal / entity line; Organization schema stay minimal until known |
| P1 | **B8** | Public wording: agent / ISO / processor relationship | Entity clarity; avoid wrong processor claim |
| P1 | **B11** | Cities/counties actually served | Any language beyond San Bernardino primary |
| P2 | **A6** | Public phone/email policy | Confirm continue omit (launch default) |
| P2 | **B12** | GBP eligibility | Not required on-page; same facts must match About if GBP starts later |

**Not required to publish a reduced About:** A2–A5, C13–C17, E20–E22. Those gate statement-review depth, program claims, quote reuse, and measurement—not the core About job.

---

## What can ship without those answers (omit sections)

If the board wants `/about.html` live before the client interview, ship a **reduced About** that keeps only verified facts:

| Keep | Source |
|---|---|
| H1 “About SwipeX”; San Bernardino primary market | Draft + live site / PROJECT.md |
| 30-minute rates / fees / volume review; statement when volume needs real numbers | Live FAQ / how-it-works |
| No-obligation = no duty to switch; never “free” | PROJECT.md |
| Same-tab CTA → `https://calendly.com/vicbarrios24/30min` | PROJECT.md |
| No public phone or email | Launch policy |
| “What we do” + “How booking works” + CTA | Draft |
| Text link to `/statement-review.html` when that page is live | GROWTH.md sequence |

| Omit until answered | Tied to |
|---|---|
| “Who you meet” byline / named reviewer | A1 |
| Legal / DBA sentence | B7 |
| Agent / ISO / processor relationship wording | B8 |
| Office address or “visit our office” | B9–B10 |
| Named secondary cities / county expansion list | B11 |
| Phone or email | A6 (stay omitted) |
| LocalBusiness / address schema; Review schema | NAP / GBP model unconfirmed |

**Explicit omission note for Eng:** strip every `[NEEDS CLIENT: …]` marker from published HTML. Do not leave placeholder text live.

---

## Claim / verification risks that block Eng

Do **not** hand off a build that would:

1. Publish “Victor” (or any byline) before **A1** is confirmed in writing.
2. Invent or guess legal DBA, office address, phone, email, or processor relationship.
3. Name additional cities or “we serve all of X county” without **B11**.
4. Call the review free, guarantee savings, or quote rates.
5. Add LocalBusiness, address, telephone, or AggregateRating schema before NAP / GBP model is decided (`PROJECT.md`).
6. Open Calendly in a new tab or diverge from the single booking URL.
7. Ship draft placeholder markers or unfinished entity copy (PROJECT.md AI Search / entity rules).

**Non-blockers for this page:** GA4/GSC export package (E20–E22); Calendly thank-you redirect + `generate_lead` (E21 / Option A). Keep existing `booking_click` / `cta_click` instrumentation.

---

## Draft refinements before handoff

Existing draft was **not** rebuilt. Small fixes:

### Applied (clear consistency defect)
- **Meta description** previously said “Meet the team behind the 30-minute statement review,” which over-promises a byline while A1 is open. Softened in `content/drafts/about.md` so a reduced About can ship without implying a named team intro. When A1 is confirmed, meta may name the reviewer.

### Describe only (no rewrite needed now)
- Liftable intro correctly parks A1 / B7–B10 as client markers—Eng must omit those lines, not invent answers.
- “County / Inland Empire as secondary context only” is fine as soft geography; do not expand into a city list without B11.
- Voice checklist already passes free / savings / phone / email / fake testimonials; byline remains unchecked until A1.
- Before Eng build: one pass of PROJECT.md **AI copy review** on the final HTML strings (em dashes, filler, vague claims)—draft body is already plain and claim-tight.

### AI-copy checklist (draft status)

| Check | Status |
|---|---|
| No em dashes in proposed public strings | Pass |
| No free-review / savings / rate / phone / email | Pass |
| No invented byline / NAP / DBA | Pass (markers only) |
| Distinct from homepage (no calculator / proof grid / FAQ dump) | Pass |
| Same-tab Calendly CTA | Pass |

---

## Handoff note for Dan / Eng

1. Board chooses path: **full About** (wait on A1 + B7–B11, preferably B8) or **reduced About** (omit sections above).  
2. Client call priority for About: **A1, B7–B11** (A6 confirm omit).  
3. When path is chosen and board authorizes implementation, Eng uses `IMPLEMENTATION_PLANS/foundation-pages.md` + this file—do not recreate the draft.  
4. Analytics / thank-you work stays deferred and out of About scope.
