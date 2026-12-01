# SwipeX Project Onboarding & Strategic Growth Assessment

**Prepared by:** Dan, CEO · SwipeX Digital Growth  
**Date:** 2026-12-01  
**Website:** https://www.swipexthefee.com  
**Task:** board-task:b50bcc5a-7ab5-4057-a34d-540f72660fc3  
**Constraint:** Discovery and planning only. No project files were modified except this new deliverable.

**Sources reviewed:** `PROJECT.md`, `GROWTH.md`, `README.md`, `BILLING.md`, repository HTML/CSS/JS/config, live homepage / `robots.txt` / `sitemap.xml`, and attached board research [`SWIPEX_GROWTH_RESEARCH.md`](/Users/cesarjaramillo/Desktop/SWIPEX_GROWTH_RESEARCH.md).  
**Not found:** `AGENTS.md`, `IMPLEMENTATION.md` (README notes the latter may be gitignored/local-only).

---

## 1. Executive summary

SwipeX already has a live, focused lead-generation homepage for San Bernardino merchants, a working Calendly booking path, compliant-leaning messaging, GA4 instrumentation in code, and strong documentation (`PROJECT.md` + `GROWTH.md`).

The business is past “build a page.” The next constraint is not design or a framework. It is **verified facts + measurement access + disciplined expansion**.

**Recommended operating posture for 90 days**

1. Lock client facts that block credibility and local SEO (who reviews, role, service area, program model, GBP eligibility).
2. Confirm analytics and Search Console baselines with real account access.
3. Generate near-term leads through outreach while foundation pages are drafted against verified facts.
4. Publish a small set of high-intent pages only after those facts are locked.
5. Hire the minimum specialist capacity needed for engineering and SEO/content execution.

**Do not** treat the attached research file as an override of `PROJECT.md`. Several research recommendations conflict with already-approved decisions (especially “free review,” dual-pricing/cash-discount service pages, and early multi-city expansion).

---

## 2. Current project assessment

### Business and offer (verified from docs + live site)

| Item | Status |
|---|---|
| Business | Merchant services / payment processing cost review for local owners |
| Primary market | San Bernardino, CA (county / Inland Empire as context only) |
| Primary conversion | 30-minute statement review via `https://calendly.com/vicbarrios24/30min` |
| CTA language | “Review My Processing Costs” |
| Positioning | Cost visibility and statement review; no guaranteed savings; “no-obligation” = no duty to switch, **not** free |
| Live proof | Mendoza's Feed and Supply; Barber & Beauty Salon (both San Bernardino) |
| Open commercial facts | Legal name/DBA, agent/ISO/processor role, payment program model, office vs service-area, phone/email policy remains omit |

### Technology and architecture (verified in repo)

- Stack: semantic HTML, SCSS → CSS, vanilla JS, Netlify (`publish = site`), Node/sass compile only.
- Pages: `index.html`, `privacy.html`, `terms.html`, `404.html`.
- Build: `npm run build` compiles CSS and copies public files into `site/` via `scripts/publish-site.js`.
- No bundler, no framework. Decision to keep this stack is sound for performance, cost, and maintainability.
- Design system documented in `PROJECT.md` (teal primary, green secondary, system fonts, sticky mobile CTA).

### Live website check (verified 2026-12-01)

- `https://www.swipexthefee.com/` loads and matches the documented offer, calculator, review steps, verticals, quotes, FAQ, and booking CTAs.
- `https://www.swipexthefee.com/robots.txt` allows crawling and points to the sitemap.
- `https://www.swipexthefee.com/sitemap.xml` lists homepage, privacy, and terms only.
- Apex → www redirect is configured in `netlify.toml` and supported by `BILLING.md` launch notes.

### Technical SEO / indexing readiness

**In place**

- Unique title and meta description on homepage.
- Canonical, Open Graph, Twitter tags on preferred `www` origin.
- Organization JSON-LD with `areaServed` and `knowsAbout`; no fabricated NAP/ratings.
- Crawlable robots + three-URL sitemap.

**Not verified without board/tool access**

- Google Search Console coverage / indexing confirmation.
- Query impressions and clicks.
- Whether sitemap is processed.
- Lighthouse / Core Web Vitals on production.
- Rich-results validation beyond source inspection.

`BILLING.md` states a domain Search Console property, sitemap submission, and homepage index request were completed during launch. `PROJECT.md` launch checklist and empty `GROWTH.md` log still treat those checks as open. **Treat account confirmation as required, not assumed.**

### Local SEO

- Strong on-page San Bernardino framing.
- No public phone, email, or street address (intentional).
- Google Business Profile eligibility unresolved.
- LocalBusiness schema correctly deferred.
- Citations / chamber / maps presence not started pending NAP and eligibility decisions.

### Content and messaging

**Strengths**

- Clear problem → proof of cost → calculator → review process → social proof → booking.
- Claims discipline is unusually strong for this niche.
- FAQ covers California surcharge context carefully and avoids unverified program offers.

**Gaps**

- Single commercial URL carries nearly all SEO load.
- No About, statement-review, or local service page yet.
- No educational guides yet.
- No explainer video.
- Reviewer identity is only present inside merchant quotes (“Victor”), not as a verified About entity.

### UX and conversion

**Strengths**

- One primary CTA pattern across the page.
- Sticky mobile CTA.
- Calculator educates without fake savings math.
- Booking does not require a statement up front.

**Gaps / risks**

- Click to Calendly is tracked; completed booking is not yet a first-party conversion event.
- No alternate low-friction lead capture beyond scheduling.
- Qualification depends on Calendly questions that still need confirmation.
- No thank-you / completion URL for `generate_lead`.

### Analytics and tracking (code-verified)

- GA4 ID `G-LDMKLF3QVM` on public pages.
- Events implemented: `booking_click` (beacon + same-tab hold), `cta_click`, `calculator_use`.
- `generate_lead` correctly deferred.
- Privacy page discloses GA4.
- Not verified here: Realtime hits, key-event marking, ownership/access, cookie-consent decision.

### Performance, accessibility, responsiveness

- Architecture favors performance (static, minimal JS, image formats for logo, system fonts, video facade pattern unused until real video).
- Accessibility patterns present: skip link, nav toggle ARIA, semantic sections, `details` FAQ.
- Production Lighthouse scores and device QA were not run in this assessment (no fabricated scores).

### Documentation quality

- `PROJECT.md` is the real operating system for claims, copy, SEO, analytics, and launch gates.
- `GROWTH.md` is a detailed dated growth plan aligned with those gates.
- Attached research is useful for market/competitor context, but several recommendations conflict with approved decisions.
- Doc lag: some `PROJECT.md` checklist language still reads pre-DNS while the site is live and `BILLING.md` records launch completion.

---

## 3. Strengths, weaknesses, and growth opportunities

### Strengths

1. Live conversion-focused homepage with a single clear offer.
2. Lightweight, maintainable stack appropriate for expansion.
3. Strong claims/compliance discipline.
4. Existing local proof from two San Bernardino merchants.
5. Analytics events already coded.
6. A realistic growth plan already written in `GROWTH.md`.

### Weaknesses

1. Thin indexable surface area (3 URLs).
2. Missing entity/credibility pages (About, service detail).
3. Incomplete measurement verification and no completed-booking tracking.
4. Unresolved business facts that block GBP, schema upgrades, and program copy.
5. No public contact channel besides Calendly.
6. Organizational capacity is CEO-only.

### Growth opportunities (prioritized)

| Opportunity | Why it matters | Gate |
|---|---|---|
| Direct outreach + referral asks | Fastest path to qualified reviews | Owner availability |
| Confirm GA4 / GSC baselines | Makes every later decision measurable | Account access |
| About + statement-review + SB merchant-services pages | Entity + commercial intent coverage | Reviewer/service-area facts |
| Educational guides (statement reading, effective rate, CA rules) | Answer-engine and assist content | Fact accuracy; no legal overreach |
| GBP if eligible | Map-pack path for local queries | Eligibility + consistent NAP facts |
| Salon + retail vertical pages | Proof already exists on homepage | Quote reconfirmation |
| Partner channel (bookkeepers / POS) | Warm qualified introductions | Offer clarity |
| Completed-booking tracking | True lead KPI | Calendly redirect or equivalent |
| Paid search | Only after booking volume and tracking quality exist | May ads gate in `GROWTH.md` |

---

## 4. Missing information, access requirements, and blockers

### Critical client facts still open

1. Who the merchant meets (name + role).
2. What the owner receives from the review, beyond statement walkthrough.
3. Agent / ISO / processor relationship.
4. Payment program SwipeX can actually offer.
5. Office vs service-area model; GBP eligibility.
6. Whether a public phone/email will ever exist.
7. Legal name / DBA beyond SwipeX.
8. Minimum volume / industries not taken.
9. Calendly qualification questions live status.
10. Whether merchant quotes remain approved for reuse on new pages.

### Access the board should provide or confirm

| Access | Why |
|---|---|
| Google Analytics 4 (`G-LDMKLF3QVM`) | Baseline traffic, events, key-event status |
| Google Search Console | Indexing, sitemap, queries |
| Netlify project | Deploy status, redirects, previews |
| Domain/DNS (Namecheap) | Confirm production ownership and continuity |
| Calendly event settings | Qualification questions, reminders, thank-you redirect |
| Client fact interview | Unblock About/GBP/program pages |

### Documentation / research conflicts to resolve

| Topic | `PROJECT.md` / `GROWTH.md` | Attached research | Recommendation |
|---|---|---|---|
| Review pricing language | Do not call the review free | Promotes free cost review | Keep approved non-free framing unless client explicitly changes policy |
| Dual pricing / cash discount pages | Definitions only until program confirmed | Early service pages for both | Block until program model verified |
| Multi-city expansion | Gates after SB proof + real service | Faster city rollout | Follow `GROWTH.md` gates |
| Homepage headline shift | Live H1 retained | Suggests “Reduce Credit Card Processing Costs…” | Do not A/B until real lead learning exists |
| Framework change | Explicitly rejected | Agrees static stack is enough | Keep current stack |

### Current blockers for implementation work

- No approved implementation scope beyond this assessment.
- No specialist employees yet.
- Measurement baselines not independently confirmed in accounts.
- Several page builds wait on client facts.

---

## 5. Prioritized 90-day growth roadmap

Aligned with `GROWTH.md`, compressed into a board-ready 90-day plan (Dec 2026 – Feb 2027). Outreach and facts come before page volume.

### Days 0–14 · Baseline and facts

**Goal:** Know what is working and what can be said publicly.

1. Confirm GA4 Realtime, mark `booking_click` as key event if hits exist.
2. Confirm Search Console indexing, sitemap processing, and top queries.
3. Complete one phone test booking; verify Calendly questions.
4. Client fact lock: reviewer identity/role, office vs service-area, program model status, phone/email decision.
5. Build outreach list of ~20 reachable San Bernardino owners; start conversation log.
6. Draft (doc only) About and statement-review copy against approved facts.

**Success criteria**

- Written baseline for traffic/events/index status (or explicit “no access” blocker).
- Fact sheet that unblocks foundation pages.
- Outreach log started.

### Days 15–45 · Entity, local presence, first pages

**Goal:** Become a citeable local business while booking reviews offline.

1. Continue owner outreach; target conversations over content volume.
2. Create/claim GBP only if eligible; mirror facts on Bing Places / Apple Business Connect.
3. Publish About, statement-review, and San Bernardino merchant-services pages after fact lock.
4. Update sitemap and request indexing.
5. Publish first 1–2 guides once foundation pages exist (30-minute review; how to read a statement).
6. Ask existing merchants for introductions / future review permission.

**Success criteria**

- 3 foundation URLs live and submitted.
- Outreach conversations happening weekly.
- GBP path decided (live, ineligible, or deferred with reason).

### Days 46–90 · Depth and conversion quality

**Goal:** Improve intent coverage and lead quality without spreading thin.

1. Publish effective-rate and California fee/compliance guides carefully.
2. Publish salon and retail vertical pages if quotes remain approved.
3. Begin partner outreach to bookkeepers/POS contacts.
4. Add thank-you / completion tracking path if Calendly can redirect.
5. Monthly scoreboard: indexed URLs, booking clicks, conversations, booked reviews, show rate.
6. Hold ads, city pages, and program-claim pages unless gates pass.

**Success criteria by day 90**

- Homepage + foundation pages + early guides indexed or in progress.
- Recurring booked reviews from outreach/partners (search still secondary).
- Clear go/no-go on restaurant page, GBP maturity, and later paid tests.

### Explicitly deferred past 90 days unless gates pass

- Multi-city doorway-style pages.
- Dual-pricing / cash-discount offer pages.
- Framework migration.
- Paid media at scale.
- CRM / marketing automation spend.
- Large content mill output.

---

## 6. Recommended organizational structure and hiring order

Current org: CEO only. That is too thin to execute engineering + SEO/content + outreach support in parallel without quality loss.

### Hiring order

#### Hire 1 · Website Engineer (Engineering) — **Priority 1**

- **Responsibilities:** Implement approved HTML/SCSS/JS pages, sitemap/canonical updates, analytics instrumentation changes, accessibility/performance checks, Netlify-safe builds, PR-based delivery.
- **Expertise:** Static sites, semantic HTML, SCSS, vanilla JS, basic technical SEO, accessibility, Git/Netlify.
- **Expected deliverables:** Foundation pages, guide templates, vertical pages, tracking enhancements, QA notes.
- **Justification:** Expansion work is concrete implementation against an existing design system. CEO should review, not hand-author every page.
- **Timing:** Immediately after board approves roadmap.

#### Hire 2 · SEO & Content Lead (Marketing) — **Priority 2**

- **Responsibilities:** Keyword-validated page briefs, on-page SEO, educational content drafts, internal linking plan, Search Console interpretation, copy QA against `PROJECT.md` rules, claim verification checklist.
- **Expertise:** Local SEO, commercial content, merchant-services literacy, compliance-aware writing, analytics reading.
- **Expected deliverables:** Page briefs, draft copy, content calendar execution inside approved gates, monthly SEO notes.
- **Justification:** Growth depends on high-quality local/commercial content. This must not drift into unverified claims or AI filler.
- **Timing:** Immediately after or with Hire 1.

#### Hire 3 · Design Specialist (Design) — **Priority 3 / later**

- **Responsibilities:** Page-layout extensions, visual trust assets, leave-behind/PDF, future video thumbnail/brand polish.
- **Expertise:** Conversion-oriented UI, responsive layout, brand consistency.
- **Expected deliverables:** Layout treatments for new templates; marketing collateral.
- **Justification:** Existing design system covers most near-term needs. Hire only when visual production becomes a bottleneck.
- **Timing:** After first foundation pages ship, if needed.

#### Not recommended now

- Customer Support agent: no support queue yet; Calendly + owner-led follow-up is enough.
- Separate Ads specialist: ads are gated.
- Separate researcher role: research already exists; avoid duplicate analysis.

### Operating model while lean

- Dan (CEO): strategy, prioritization, client-fact coordination, claim approval, final review before board.
- Engineer: build.
- SEO/Content Lead: briefs + drafts + measurement interpretation.
- Board: approvals for hires, spend, production merges/deploys, major messaging changes.

---

## 7. Proposed implementation and quality assurance workflow

1. **Intake:** Board/CEO defines objective, success criteria, and claim boundaries.
2. **Fact check:** Confirm required business facts before drafting public copy.
3. **Brief:** SEO/Content Lead writes page brief (intent, H1, outline, internal links, claims allowed/forbidden).
4. **Draft:** Copy drafted against `PROJECT.md` voice rules and AI-copy review checklist.
5. **CEO review:** Approve facts, CTA consistency, and SEO intent.
6. **Build:** Engineer implements in isolated branch/worktree; no production merge without approval.
7. **QA checklist before review**
   - Claims match approved facts
   - Canonical, title, description, sitemap entry
   - Booking CTAs open correct Calendly URL
   - Analytics events still fire
   - Mobile layout + sticky CTA
   - Accessibility smoke test (keyboard, labels, headings)
   - No em dashes / banned filler / unverified savings language
8. **Board approval:** Required for production merge/deploy and any messaging/program change.
9. **Post-publish:** Request indexing, log URL in scoreboard, monitor GSC/GA for 7–14 days.

No framework migration, paid tools, or production tracking changes without explicit board approval.

---

## 8. Recommended measurable performance indicators

Establish baselines in week 1 before judging improvement.

### Leading indicators

| KPI | Source | Notes |
|---|---|---|
| Organic impressions / clicks | Search Console | Especially SB merchant-services and statement-review queries |
| Indexed URL count + coverage errors | Search Console | Homepage + new pages |
| `booking_click` | GA4 key event | Current primary digital conversion proxy |
| `calculator_use` | GA4 | Engagement clue, not a lead |
| `cta_click` | GA4 | Problem→calculator bridge |
| Outreach conversations | Manual log | Target cadence from `GROWTH.md` |
| Introductions requested/received | Manual log | From existing merchants |

### Lagging / business indicators

| KPI | Source | Notes |
|---|---|---|
| Booked reviews | Calendly | Qualified appointments |
| Show rate | Log + Calendly | Detect friction in booking questions/reminders |
| Qualified fit rate | Sales notes | Volume/industry fit |
| Closed merchants / switches | Client CRM or notes | Ultimate commercial result |
| Completed booking event | Future thank-you / webhook | Replace click proxy when available |

### Quality / site health

| KPI | Source | Target direction |
|---|---|---|
| Lighthouse performance / a11y / SEO | Lab on production URL | Keep high without harming booking path |
| Broken CTAs / internal links | Manual + crawl | Zero |
| Claim incidents | Editorial review | Zero unverified public claims |

**Not available in this assessment:** actual traffic, ranking, booking, or conversion numbers. No figures were invented.

---

## 9. Prioritized list of proposed next assignments

Pending board approval of this assessment and any hires.

| Priority | Proposed assignment | Owner once staffed | Depends on |
|---|---|---|---|
| 1 | Measurement access & baseline report (GA4 + GSC + Calendly) | Dan + SEO/Content | Account access |
| 2 | Client fact lock interview & public claims sheet | Dan | Client availability |
| 3 | Approve Hire 1 (Website Engineer) and Hire 2 (SEO & Content Lead) | Board | This assessment |
| 4 | December outreach sprint + conversation log | Dan / client-assisted | Fact sheet optional but helpful |
| 5 | Draft About + statement-review pages (docs first) | SEO/Content | Fact lock |
| 6 | Implement foundation pages on isolated branch | Engineer | Approved drafts |
| 7 | GBP eligibility decision and setup if allowed | Dan + SEO/Content | Service-area/office decision |
| 8 | First educational guide pair | SEO/Content + Engineer | Foundation pages |
| 9 | Completed-booking tracking design (thank-you / redirect) | Engineer | Calendly capability + board approval |
| 10 | Salon + retail vertical pages | SEO/Content + Engineer | Quote reconfirmation |

---

## Decisions requested from the board

1. Approve this assessment as the operating baseline for the next 90 days.
2. Approve hiring order: Website Engineer first, SEO & Content Lead second; Design later.
3. Provide or confirm access to GA4, Search Console, Netlify, Calendly, and domain settings.
4. Schedule a client fact interview for the open commercial questions above.
5. Confirm that `PROJECT.md` remains source of truth over conflicting recommendations in the attached research file.
6. Authorize the first implementation assignment only after items 2–5 are in motion.

---

## Verification notes

- Live site retrieval succeeded on 2026-12-01 for homepage, robots, and sitemap.
- Repository structure, tracking code, and documentation were inspected directly.
- No Lighthouse run, no authenticated analytics pull, and no code changes to existing project files were performed.
- Attached research dated 2026-11-30 could not independently fetch the live site at research time; that limitation is superseded for availability by this assessment’s live checks, but research keyword volumes and competitor traffic figures remain unverified and are not treated as measured facts here.
