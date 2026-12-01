# Foundation readiness — updated 90-day roadmap & execution backlog

**Owner:** Dan (CEO)  
**Date:** 2026-12-01  
**Status:** Planning package for board review. No production implementation authorized by this document.

**Inputs reviewed:** `PROJECT.md`, local `GROWTH.md` / `ONBOARDING_ASSESSMENT.md` (present on local main checkout; **not yet committed** to `origin/main`), Alex technical package, Morgan `SEO_FOUNDATION.md`, CEO questionnaire + analytics checklist.

---

## 1. Operating posture (unchanged)

1. Lock client facts and measurement baselines.  
2. Outreach for near-term booked reviews (December channel).  
3. Draft foundation pages and Learn guides claim-safely.  
4. Publish small high-intent set only after fact lock + board approval.  
5. Hold city pages, program-offer pages, ads, and framework changes until gates pass.

Stack stays HTML / SCSS / vanilla JS → Netlify `site/`.

---

## 2. Readiness snapshot (2026-12-01)

| Area | Status |
|---|---|
| Live site / CTAs / calculator / build | Healthy (Alex baseline) |
| Lighthouse mobile/desktop | Perf/A11y/SEO at or above launch bar; BP 96 (logo aspect nit) |
| GA4 / GSC baselines | **Unverified** — board exports needed (`ANALYTICS_CHECKLIST.md`) |
| Confirmed booking tracking | Not built — recommend thank-you + `generate_lead` (`BOOKING_TRACKING_OPTIONS.md`) |
| Shared agent standards | Proposed `AGENTS.md` — needs board approval as policy |
| SEO/content map | Ready (`SEO_FOUNDATION.md`) |
| Client commercial facts | Open — use `CLIENT_QUESTIONNAIRE.md` |
| Shared docs on origin/main | `.gitignore` allows GROWTH / ONBOARDING / IMPLEMENTATION; **files still untracked** on local main — board should commit or clarify |

---

## 3. Updated 90-day roadmap

Aligned with GROWTH.md + ONBOARDING_ASSESSMENT.md; dated from **2026-12-01**.

### Days 0–14 (now → ~Dec 14) — Facts, baseline, drafts

| Work | Owner | Depends on | Effort | Impact |
|---|---|---|---|---|
| Client fact interview (questionnaire A1–A5, B7–B12, C13, C17) | Board + Dan | Client availability | Low | Unblocks About / GBP / claims |
| GA4 + GSC + Calendly + Netlify export package | Board | Account access | Low | Measurement baseline |
| Confirm Calendly questions + one test booking | Board / client | Calendly admin | Low | Lead quality |
| About + statement-review + SB merchant-services **drafts** (unpublished) | Morgan | Partial facts OK if unknowns marked | Medium | Jan publish readiness |
| Guides 1 + 5 outlines/drafts (education / Book companion) | Morgan | None for education-only | Medium | Answer-engine + outreach support |
| Outreach list (~20) + conversation log start | Board / client-assisted | Optional fact sheet | Medium | December bookings |
| Approve `AGENTS.md` as shared policy | Board | Review draft | Low | Consistent execution |

**Success:** Written baselines (or explicit “no access”); fact sheet started; drafts in review; outreach log started. No production page ship required in this window.

### Days 15–45 (~Dec 15 – Jan 30) — Entity + first publish

| Work | Owner | Depends on | Effort | Impact |
|---|---|---|---|---|
| CEO claim/copy review of foundation drafts | Dan | Morgan drafts + fact lock | Low–Med | Quality gate |
| Implement `/about.html`, `/statement-review.html`, `/merchant-services-san-bernardino.html` | Alex | Approved drafts + board merge approval | Medium | Entity + local commercial URLs |
| Sitemap + index requests for new URLs | Alex | Pages live | Low | Indexing |
| Homepage links to statement-review + About (keep one primary CTA) | Alex | Pages live | Low | Crawl/UX |
| GBP / Bing / Apple if eligible | Dan + Morgan | Office vs service-area decision | Medium | Local presence |
| Publish guides 5 → 1 → 2 (then 3–4) | Morgan draft → Alex build | Foundation live | Medium each | Learn/Book coverage |
| Thank-you page + Calendly redirect + `generate_lead` (Option A) | Alex | Board approval + Calendly redirect support | Low–Med | True booking KPI |

**Success:** Three foundation URLs live and submitted; outreach continuing; GBP path decided (live / ineligible / deferred with reason).

### Days 46–90 (~Feb) — Depth without spreading thin

| Work | Owner | Depends on | Effort | Impact |
|---|---|---|---|---|
| Guides 6–9 as capacity allows | Morgan + Alex | GSC health on early URLs | Medium | Depth / Compare |
| Salon + retail vertical pages | Morgan + Alex | Quote reconfirm | Medium | Proof-backed verticals |
| Partner/bookkeeper intro asks | Board / client | Existing merchants | Low | Lead channel |
| Monthly scoreboard (index, clicks, conversations, bookings, show rate) | Dan + Morgan | Baselines | Low | Decision quality |
| Restaurant page / program-offer / city / ads | — | Explicit GROWTH.md gates | — | Hold |

---

## 4. Prioritized backlog (board-ready tickets)

### Can start without full client facts

| ID | Task | Assignee | Acceptance criteria | Effort | Business impact |
|---|---|---|---|---|---|
| P0 | Board completes analytics export checklist | Board | Package per `ANALYTICS_CHECKLIST.md` dated | S | Unblocks measurement decisions |
| P0 | Board/client completes priority questionnaire items | Board | Answers for reviewer, deliverable, DBA, program status, service-area/GBP, quote reuse | S | Unblocks publish |
| P1 | Approve or revise `AGENTS.md` | Board | Policy decision recorded | S | Team consistency |
| P1 | Draft About + statement-review + SB merchant-services (docs) | Morgan | Claim-checked; unknowns labeled; PROJECT.md voice | M | Ready for Eng |
| P1 | Draft/outline guides 1 and 5 | Morgan | Education-only; CTA correct; no free/savings claims | M | Content runway |
| P2 | Optional: logo aspect-ratio CSS/asset nit | Alex | BP image-aspect-ratio clean; no layout regression | S | Polish only |

### Requires facts or board approval before build/publish

| ID | Task | Assignee | Acceptance criteria | Effort | Business impact |
|---|---|---|---|---|---|
| P1 | Implement foundation trio on isolated branch | Alex | Canonicals, sitemap, CTAs, a11y smoke, build OK | M | SEO + entity |
| P1 | Board approve merge/deploy of foundation pages | Board | Explicit approval | S | Production gate |
| P2 | Thank-you + Calendly redirect + `generate_lead` | Alex | One completion event; no PII; `booking_click` not dual key event | M | True conversion KPI |
| P2 | GBP path execution | Dan + Morgan | Eligible listing or written deferral | M | Local pack |
| P3 | Salon + retail verticals | Morgan + Alex | Quote reconfirm; unique angle; no rate promises | M | Vertical intent |

### Explicitly deferred

- Multi-city pages; dual-pricing/cash-discount **offer** pages; paid media at scale; CRM/automation spend; framework migration; savings calculator math; public phone/email unless client reverses launch policy.

---

## 5. Verification of completion criteria (this parent task)

| # | Deliverable | Location |
|---|---|---|
| 1 | Employee onboarding | Alex + Morgan tasked with mission, lanes, boundaries; both delivered and approved |
| 2 | Client questionnaire | `CLIENT_QUESTIONNAIRE.md` |
| 3 | Analytics checklist | `ANALYTICS_CHECKLIST.md` |
| 4 | Technical baseline | `TECHNICAL_BASELINE.md` |
| 5 | Booking tracking recommendations | `BOOKING_TRACKING_OPTIONS.md` |
| 6 | Shared development standards | `AGENTS.md` (proposed) |
| 7 | Keyword / intent map | `SEO_FOUNDATION.md` |
| 8 | Updated roadmap + backlog | This file |

**Related employee work:** Alex PR https://github.com/CESAR-JARAMILLO/swipex/pull/1 · Morgan branch `board/seo-foundation-keyword-map-and-content-p-e6d8df38`

---

## 6. Decisions requested from the board

1. Approve this readiness package and backlog order (no implementation starts until you say so).  
2. Approve/revise `AGENTS.md` as shared agent policy.  
3. Commit (or explicitly keep local-only) `GROWTH.md`, `ONBOARDING_ASSESSMENT.md`, and `IMPLEMENTATION.md` now that `.gitignore` allows them — employees need a single source on `main`.  
4. Return the analytics export package and schedule the client fact interview.  
5. Confirm Calendly redirect capability before authorizing thank-you / `generate_lead` work.  
6. Decide whether to merge Alex PR #1 and Morgan’s SEO branch into `main` as documentation-only, or fold via this foundation branch.

---

## 7. Recommended next assignments after board approval

1. Morgan: foundation page drafts + guides 1/5 (doc only).  
2. Board: facts + analytics exports (parallel).  
3. Alex: standby for foundation implementation only after approved drafts + fact lock + merge approval.  
4. Dan: claim review and backlog grooming; no Design hire yet.
