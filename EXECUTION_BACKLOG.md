# Execution backlog — post-foundation approval

**Owner:** Dan (CEO)  
**Updated:** 2026-12-02  
**Status:** Foundation readiness package approved. Website expansion is the priority. Specific page builds still require board authorization. No production merges/deploys without board approval.

**Inputs:** Board decision (foundation approval + growth execution authorization), `PROJECT.md`, `GROWTH.md`, `PHASE1_DELIVERABLES.md`, `SEO_FOUNDATION.md`, technical baseline and Phase 1 plans.

---

## 1. Operating posture (board-approved)

1. Prioritize website expansion, organic visibility, business credibility, and qualified lead generation.
2. Preserve homepage messaging, Calendly booking path, stack (HTML/SCSS/vanilla JS → Netlify `site/`), and existing analytics instrumentation.
3. San Bernardino first; broader geography only with client verification.
4. Defer detailed GA4/GSC performance analysis, analytics exports, and thank-you/`generate_lead` until sufficient traffic exists or before paid advertising.
5. Do not treat deferred analytics or Calendly tracking configuration as blockers for unrelated website development.
6. Retain basic tracking, sitemap, crawlability, and indexing verification when new pages ship.
7. No additional comprehensive technical or SEO assessments. No Design hire. No paid ads yet.

---

## 2. Completed milestones

| Milestone | Evidence |
|---|---|
| Project onboarding / assessment | `ONBOARDING_ASSESSMENT.md` |
| Growth plan | `GROWTH.md` |
| Technical baseline | `TECHNICAL_BASELINE.md` |
| Booking tracking options (deferred build) | `BOOKING_TRACKING_OPTIONS.md` |
| SEO foundation / keyword map | `SEO_FOUNDATION.md` |
| Foundation readiness package | `EXECUTION_BACKLOG.md` (prior revision) + board approval 2026-12-02 |
| Phase 1 content drafts + implementation plans | `PHASE1_DELIVERABLES.md` |
| Shared agent policy | `AGENTS.md` approved 2026-12-02 |
| CEO→employee delegation verification | Board-confirmed; manual launch is expected |
| Production site live | https://www.swipexthefee.com (apex → www); see `TECHNICAL_BASELINE.md` |

---

## 3. Publication / development priority order

Use this sequence. Do not invent a second roadmap.

1. Review and finalize the existing About page draft  
2. About page implementation (board-authorized build)  
3. Statement review page  
4. San Bernardino merchant services page (only if distinct from homepage intent)  
5. Initial educational guides  
6. Internal linking and navigation improvements  
7. Sitemap updates and indexing verification  
8. Industry-specific pages (verified business information only)  
9. Broader geographic / service expansion (client-verified)  
10. Advanced analytics and conversion optimization when enough data exists  

Do not prioritize minor Lighthouse polish over meaningful expansion and lead generation.

---

## 4. Active backlog

### Ready now (docs / prep — no production HTML)

| ID | Task | Owner | Acceptance | Notes |
|---|---|---|---|---|
| A1 | Finalize About draft for Eng handoff | Morgan → Dan review | Claim-safe; unknowns labeled or omitted; PROJECT.md voice | Uses existing `content/drafts/about.md` |
| A2 | Client facts for About entity copy | Board + client | Answers for A1, B7–B11 (see `CLIENT_QUESTIONNAIRE.md`) | Minimum set identified in About readiness review |
| A3 | First About implementation assignment for board approval | Dan | `ABOUT_IMPLEMENTATION_ASSIGNMENT.md` ready for board decision | **Submitted** — awaiting authorize / path choice |
| A4 | Merge readiness docs (PR #3 + Morgan About branch) onto Eng base | Board | Employee readiness files available on build base | Do not recreate memos |

### Requires board authorization before build

| ID | Task | Owner | Acceptance | Depends on |
|---|---|---|---|---|
| B1 | Implement `/about.html` | Alex | Canonical, CTA same-tab, a11y smoke, sitemap when approved, build clean, no private docs in `site/` | Approved copy + board scope approval |
| B2 | Implement `/statement-review.html` | Alex | Same technical bar as B1 | Approved draft + board approval |
| B3 | Implement `/merchant-services-san-bernardino.html` | Alex | Distinct intent from homepage; same technical bar | Intent confirmed + approved draft + board approval |
| B4 | Guides 1 and 5 HTML | Morgan draft → Alex build | Education-only claims; internal links | Foundation pages or concurrent board approval |
| B5 | Nav + internal linking updates | Alex | Matches `content/INTERNAL_LINKING.md` | Pages live |
| B6 | Sitemap + indexing verification for new URLs | Alex + board | Sitemap updated; crawl/index checks recorded without inventing GSC results | Pages live |

### Deferred (explicit)

| Item | Why deferred |
|---|---|
| Detailed GA4 / GSC performance analysis and export package | Minimal traffic; revisit when data exists or before ads |
| Thank-you page + Calendly redirect + `generate_lead` | Conversion optimization later; preserve current Calendly path |
| Multi-city pages | San Bernardino first; needs verified coverage |
| Dual-pricing / cash-discount **offer** pages | Program model not confirmed |
| Paid advertising | After traffic + booking path maturity |
| Additional hiring / paid tools | Board-deferred |
| Logo aspect-ratio nit | Polish only; not ahead of expansion |
| Consent banner / Tag Manager / ad pixels | Unless board decides otherwise |

---

## 5. Role lanes (unchanged structure)

- **Dan:** Coordinate via this backlog; review employee work; prepare board-ready implementation scopes; track blockers.  
- **Morgan:** Refine existing drafts; guides when publication nears; internal linking strategy; claim flags; no fabricated facts.  
- **Alex:** Reusable page structure; implement only authorized pages; preserve analytics/calculator/Calendly; metadata/canonicals/sitemap; no thank-you tracking yet.

---

## 6. Decisions still needed from the board / client

1. Authorize the first website implementation assignment (About) after readiness review — or request changes.  
2. Return minimum About client facts (reviewer identity/role, legal/DBA, agent/ISO/processor wording, office vs service-area, served cities).  
3. Continue obtaining verified business information for later pages (program model, quote reuse, GBP eligibility).  
4. Manually launch employee tasks when ready (`threadId` null until launch is expected).  
5. Handle production merges and pushes when implementation PRs are approved.

Detailed analytics exports and Calendly completion tracking remain deferred and must not block About / foundation page progress.
