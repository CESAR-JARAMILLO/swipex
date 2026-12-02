# Client verification flags — Phase 1 drafts

**Owner:** Morgan (SEO & Content); Dan for client interview  
**Date:** 2026-12-02 (updated for board growth authorization)  
**Status:** Unpublished drafts only. Do not ship until flagged items are resolved or intentionally omitted.

Every `[NEEDS CLIENT: …]` marker in `content/` maps here. Source checklist: `CLIENT_QUESTIONNAIRE.md`. Do not invent answers.

**Board decision (2026-12-02):** Prioritize website expansion and credibility before detailed analytics. Missing analytics exports and completed-booking tracking are **not** blockers for unrelated website development. About / entity client facts remain the About publish gate. See `content/ABOUT_READINESS.md`.

## Blocks accurate About / entity copy (publish gate)

| Flag | Questionnaire | Why it matters |
|---|---|---|
| Reviewer full name + role | A1 | About byline; cannot treat quote “Victor” as confirmed public identity |
| Exact role (agent / ISO / processor) | B8 | About / Organization clarity |
| Legal name / DBA beyond SwipeX | B7 | Schema, citations, About legal line |
| Office vs service-area; public address | B9–B10 | About “where” language; GBP path |
| Cities/counties actually served | B11 | Service-area wording beyond San Bernardino primary |
| Public phone/email policy | A6 | Keep omitted until reversed |

A reduced About may ship if the board **intentionally omits** byline, DBA, office/address, and city-expansion sections rather than inventing them (`ABOUT_READINESS.md`).

## Blocks deeper statement-review / Book pages

| Flag | Questionnaire | Why it matters |
|---|---|---|
| What owner leaves with beyond rates/fees/volume walkthrough | A2 | Statement-review and guide 5 depth |
| Calendly qualifying questions live? | A4 | Ops/lead quality (not on-page SEO) |
| Minimum volume / disqualified industries | A5 | Lead-fit messaging |
| Quote reuse on new pages | C17 | Proof on foundation / vertical pages |

## Blocks program / Compare claims

| Flag | Questionnaire | Why it matters |
|---|---|---|
| Program model (dual pricing / cash discount / IC+ / other) | C13 | No “SwipeX offers…” until confirmed; education-only OK |
| Equipment, contracts, setup time, card brands | C14–C15 | Keep off public drafts |
| Approved rate/savings claims | C16 | Never invent; calculator stays cost estimate only |

## Measurement — deferred / non-blockers for website expansion

Board 2026-12-02: defer detailed GA4/GSC analysis, analytics export requirements, and completed Calendly booking tracking / thank-you / `generate_lead`. Preserve existing instrumentation (`booking_click`, `cta_click`, `calculator_use`). Do not treat the items below as blockers for About, statement-review, San Bernardino, guides, or other unrelated site work.

| Flag | Questionnaire | Status | Notes |
|---|---|---|---|
| GA4 + GSC baselines | E20–E22 / `ANALYTICS_CHECKLIST.md` | **Deferred — non-blocker for website expansion** | Do not claim indexing or key-event verification until confirmed in live accounts; revisit when traffic supports analysis or before paid ads |
| Calendly redirect after booking + thank-you + `generate_lead` | E21 / Option A | **Deferred — non-blocker for website expansion** | Keep live Calendly booking; never fire `generate_lead` on `booking_click`; no Eng thank-you build until board re-authorizes |
| `AGENTS.md` as shared policy | Board | Approved (foundation decision) | Operating policy in force |

## Safe to draft without answers

- Educational guide 1 (statement reading) from general processing literacy + live homepage framing
- Guide 5 structure from live how-it-works / FAQ (mark deepen-later items)
- Local commercial angle for `/merchant-services-san-bernardino.html` that is not a homepage clone
- CTA language: “Review My Processing Costs” → `https://calendly.com/vicbarrios24/30min` same tab
- “No-obligation” = no duty to switch; never “free”
- Reduced About omitting A1 / B7–B11 sections when board authorizes intentional omissions
