# SEO Foundation: Keyword Map and Content Priorities

**Owner:** Morgan (SEO & Content Lead)  
**Date:** 2026-12-01 (updated after main un-ignored growth docs)  
**Audience:** Dan (CEO) and execution backlog  
**Status:** Planning only. No production implementation, merges, deploys, or outreach in this deliverable.

## How to read this document

| Label | Meaning |
|---|---|
| **Verified** | Stated in `PROJECT.md`, live site copy/meta, `GROWTH.md`, or `ONBOARDING_ASSESSMENT.md` |
| **Assumption / recommendation** | Morgan judgment beyond those sources. Not a client-confirmed fact |
| **Blocked** | Cannot publish accurately until client / board facts exist |

**Source of truth:** `PROJECT.md`.  
**Dated expansion sequence:** `GROWTH.md`.  
**90-day board compression:** `ONBOARDING_ASSESSMENT.md` (aligned with GROWTH.md; Dec 2026 – Feb 2027 focus).  
**External research:** advisory only. When it conflicts (free-review language, dual-pricing offer pages, early multi-city expansion), follow PROJECT.md / GROWTH.md.

**Doc availability note (2026-12-01):** Main’s `.gitignore` no longer ignores `GROWTH.md`, `ONBOARDING_ASSESSMENT.md`, or `IMPLEMENTATION.md` (`BILLING.md` stays ignored). Those three files are present on the local main worktree but were **not yet committed** on `origin/main` at update time (only the `.gitignore` change landed as `fca054b`). This revision reads the local main copies. It does not invent missing analytics.

---

## 1. Review of existing SEO requirements

### Verified from PROJECT.md

**Primary intent:** Local commercial. San Bernardino merchants seeking lower or clearer credit card processing costs, or a statement review.

**Primary location:** San Bernardino, CA. County / Inland Empire is secondary context only. No multi-city doorway pages yet.

**Keyword themes (natural use, not stuffing):**

- credit card processing San Bernardino
- merchant services San Bernardino
- payment processing San Bernardino
- processing statement review / effective rate

**Metadata approach:** Title + description name SwipeX, San Bernardino, cost review / merchant services. H1 stays cost-focused. Geo in eyebrow, subhead, FAQ, footer.

**Live homepage SEO (verified in `index.html`):**

- Title: `Credit Card Processing Cost Review for San Bernardino Businesses | SwipeX`
- Meta description: 30-minute statement review framing; does not call the review free
- Canonical / OG / schema origin: `https://www.swipexthefee.com/`
- Minimal `Organization` JSON-LD. No address, phone, ratings, or prices

**Claims gates:** educational framing allowed; dual pricing / cash discount definitions only until program model confirmed; “no-obligation” ≠ free; no fabricated NAP, rates, savings, or testimonials.

### Verified from GROWTH.md (sequence + page jobs)

**Target queries GROWTH.md names explicitly:**

- credit card processing San Bernardino  
- merchant services San Bernardino  
- payment processing San Bernardino  
- merchant statement review  
- how to read a credit card processing statement  
- effective rate on card processing  
- cash discount and dual pricing in California  
- processing costs for a salon, shop, or restaurant that takes cards every day  

**Not the target:** national “credit card processing” rank.

**Three surfaces, in booking order:** (1) people SwipeX can already reach, (2) maps/local profiles after eligibility, (3) pages Google and answer engines can quote.

**Foundation pages (publish before guides), with GROWTH.md URLs:**

| Page | Job | Search it supports |
|---|---|---|
| `/about.html` | Who SwipeX is, who does the review, where, how to book | Brand: SwipeX, SwipeX San Bernardino, Victor + merchant services once byline confirmed |
| `/statement-review.html` | Full offer: 30 minutes, rates/fees/volume, device choice, nothing required to book | merchant statement review; credit card processing review; payment processing analysis |
| `/merchant-services-san-bernardino.html` | Local service page; not a second homepage | merchant services San Bernardino; credit card processing San Bernardino |

**Guides:** under `/guides/`, ~800–1,200 words, answer in first 150 words, two guides a month ceiling, close on the same Calendly CTA (“Review My Processing Costs”).

**Vertical order (GROWTH.md):** salon/barber → retail → restaurant (restaurant only when accounts are confirmed). Proof already exists for salon and retail via live quotes.

**City pages:** only after confirmed service + unique proof; San Bernardino service page and GBP live ≥ six weeks first. Candidates: Rialto, Colton, Redlands, Fontana (then others).

**Rules every new page must meet (GROWTH.md):** one job; San Bernardino in title or first paragraph when local; 30-minute review + Calendly; liftable first paragraph; internal links to homepage, statement-review, and one related guide; unique title/description; sitemap only when actually published.

### Verified from ONBOARDING_ASSESSMENT.md

- Operating posture: lock client facts → confirm measurement → outreach for near-term leads → publish small high-intent set after facts → specialist execution.
- Single commercial URL currently carries nearly all SEO load; missing About, statement-review, local service page, and guides.
- Reviewer identity appears only inside quotes (“Victor”), not as a verified About entity.
- 90-day compression (Dec 2026 – Feb 2027): facts + outreach first; foundation pages Days 15–45 after fact lock; early guides; salon/retail verticals if quotes remain approved; hold ads, city pages, and program-claim pages.
- Conflicts called out vs external research: do not call review free; no early dual-pricing/cash-discount **offer** pages; no early multi-city expansion; do not rewrite live H1 for launch A/B.

### Measurement caveat

`BILLING.md` (still gitignored; not opened as a performance source here) and onboarding notes mention GSC domain property / sitemap / index request during launch. PROJECT.md and GROWTH.md log still treat those checks as open. **Confirm in live accounts before treating indexing or key events as verified. Do not fabricate baselines.**

---

## 2. Information gaps that block accurate commercial / local content

Aligned with PROJECT.md Open Questions, GROWTH.md “facts still open,” and onboarding client-fact list.

### Blocks About / entity / answer-engine clarity

| Gap | Why it blocks | Status |
|---|---|---|
| Who the merchant meets (name + role); quotes name Victor — byline still needs confirm | About, GBP description parity, guide 20 brand article | **Blocked** |
| What the owner receives beyond rates / fees / volume walkthrough | Statement-review depth; Book guides | **Blocked** |
| Exact role: agent / ISO / processor relationship | About / Organization clarity | **Blocked** |
| Legal business name / DBA beyond SwipeX | Schema, GBP, citations consistency | **Blocked** |

### Blocks local SEO beyond the homepage

| Gap | Why it blocks | Status |
|---|---|---|
| Office vs service-area; GBP eligibility | Map pack; Bing / Apple profiles | **Blocked**; do not invent address |
| Public phone decision (current policy: omit) | NAP consistency if ever published | **Blocked** / intentionally omit until decided |
| Cities / counties actually served | City pages and service-area language | **Blocked** for expansion |
| Quote reuse approval on new pages | Foundation + vertical reuse of Mendoza’s / salon | Confirm (GROWTH.md Dec 2 step) |

### Blocks Compare / offer pages

| Gap | Why it blocks | Status |
|---|---|---|
| Program model (dual pricing / cash discount / IC+) | Offer pages; “SwipeX offers…” lines; guide 12 | **Blocked**; education-only until confirmed |
| Equipment, contracts, pricing, setup time, card brands | FAQ expansion; guides 13–14 | Keep off-page |
| Minimum volume / disqualified industries | Lead quality messaging | **Blocked** |
| Calendly qualifying questions live? | Lead quality (ops), not on-page SEO | Confirm |

### Does **not** block educational Learn drafts

Statement reading, effective rate, CA fee definitions, cash discount vs dual pricing **definitions**, and “what happens on the 30-minute review” can be drafted from verified homepage facts (GROWTH.md first-wave list).

---

## 3. Preliminary keyword and search-intent map

Intent labels (from GROWTH.md):

- **Book** — close to a review; make the next step obvious  
- **Learn** — understand a bill or rule; teach first, then offer the review  
- **Compare** — being sold to; help read two offers without claiming a model SwipeX has not confirmed  

### A. Homepage `/` (live)

| Themes | Intent | Job |
|---|---|---|
| Credit card processing cost / fees + San Bernardino | Book + Learn | Conversion hub; calculator; proof; short FAQ |
| Merchant services San Bernardino (supporting) | Book | Meta / eyebrow; not H1 stuffing |
| Statement / cost review | Book | CTA language |

Keep live H1. Do not A/B until real lead learning exists (onboarding + PROJECT.md).

### B. Foundation pages (GROWTH.md URLs)

| Page | Primary themes | Intent | Fact dependency |
|---|---|---|---|
| `/about.html` | SwipeX San Bernardino; who reviews; how to book | Learn → Book | Reviewer, role, DBA, service area |
| `/statement-review.html` | Merchant statement review; processing review; payment processing analysis | Book | Deliverable + who they meet (partially draftable from live homepage steps) |
| `/merchant-services-san-bernardino.html` | Merchant services / credit card processing San Bernardino | Book / Compare | Unique local angle; not a homepage clone; quote reuse OK |

### C. First-wave guides (GROWTH.md numbers; under `/guides/`)

| # | Guide | Intent | Draft without program model? |
|---|---|---|---|
| 1 | How to read a credit card processing statement (pillar) | Learn | **Yes** |
| 2 | What “effective rate” means on a real bill | Learn → Book | **Yes** |
| 3 | Can California businesses add a card fee or offer a cash price? | Learn | **Yes** (not legal advice) |
| 4 | Cash discount and dual pricing, in plain language | Learn | **Yes** definitions; no “SwipeX offers” |
| 5 | What happens in the 30-minute review | Book | **Mostly yes** from live homepage; deepen when deliverable confirmed |
| 6 | Fees that sit beside the rate | Learn | **Yes** |
| 7 | Why the same posted rate feels different by card mix | Learn | **Yes** |
| 8 | How to compare two processing proposals | Compare | **Yes** checklist; no preferred model claim |
| 9 | Questions to ask before you switch processors | Compare → Book | **Yes** |
| 11 | What to bring / when you can book with nothing | Book | **Yes** (live booking rules) |

**Hold for facts:** 12 (pricing models as recommendations), 13 (POS/equipment), 14 (switch timeline), 18 (restaurant statement), 19 (auto/contractor) until vertical confirmation.

### D. Verticals (later in 90 days if quotes approved)

| Order | Page (GROWTH.md) | Intent | Gate |
|---|---|---|---|
| 1 | `/salons-barbers-san-bernardino.html` | Book / Learn | Barber & Beauty Salon proof; quote reconfirm |
| 2 | `/retail-san-bernardino.html` | Book / Learn | Mendoza’s proof; quote reconfirm |
| 3 | `/restaurants-san-bernardino.html` | Book / Learn | Real restaurant conversation / willingness to take accounts |

Companion guides 16–17 follow vertical pages; guide 18 waits on restaurant gate.

### E. Explicitly later / gated

| Theme | Gate |
|---|---|
| Multi-city pages | Confirmed service + unique proof; SB page + GBP ≥ 6 weeks |
| Dual-pricing / cash-discount **offer** pages | Program model confirmed |
| `/thanks.html` | Calendly redirect; `noindex`; analytics only |
| Paid search | ≥ 8 real bookings, key event working, show rate worth paying (GROWTH.md May check) |

---

## 4. Overlap analysis: homepage vs commercial pages

### GROWTH.md rule

Keep the homepage as the main conversion page. New URLs support it. They do not replace it. The three foundation pages go deeper so the homepage does not have to rank for every query alone.

### Division of labor

| Asset | Owns | Does not own |
|---|---|---|
| **Homepage `/`** | Brand; cost problem; calculator; short how-it-works; proof; FAQ highlights; primary CTAs; Organization schema | Full educational answers; deep “what is merchant services” encyclopedia |
| **`/about.html`** | Entity; who you meet; operating area; booking how-to | Ranking as the primary SB merchant-services lander |
| **`/statement-review.html`** | Book-intent offer detail; prep; what you leave with | Full local SERP lander; vertical lists |
| **`/merchant-services-san-bernardino.html`** | Local commercial head terms; local review vs national rate table | Duplicating homepage calculator/proof/FAQ wholesale |
| **`/guides/*`** | One question each; Learn / Compare | Competing with statement-review as the primary Book URL |
| **Vertical pages** | Industry-specific card acceptance + review angle | Rate promises by industry |

### Internal linking (GROWTH.md + recommendation)

- Home → statement-review (from how-it-works close) + About (footer) once live; keep one primary button  
- Merchant-services → statement-review (Book) + related guides; later salon/retail until homepage business-type links ship  
- Guides → statement-review primary + homepage secondary; FAQ answers point at guides 1 and 3 when live  
- Avoid reciprocal identical title tags across Home and `/merchant-services-san-bernardino.html`

### Title / H1 differentiation

| Page | Title angle | H1 angle |
|---|---|---|
| Home | Cost review for San Bernardino businesses (live) | Cost question (live; do not rewrite for launch) |
| Statement review | 30-minute processing statement review | What the review covers |
| Merchant services SB | Merchant services in San Bernardino + cost clarity | Local sit-down with the statement (not homepage clone) |
| About | About SwipeX + San Bernardino | Who we are / who you meet |

---

## 5. Initial content priorities (next 90 days)

Aligned to GROWTH.md dated steps + ONBOARDING Days 1–90. Today is **2026-12-01** (inside “lock facts and baseline” / early December).

### Priority A — Can proceed now (facts incomplete)

| Item | Impact | Effort | Notes |
|---|---|---|---|
| Doc drafts: About + statement-review (first 150 words = who/what/where/how to book) | Unblocks Jan publish | Medium | GROWTH.md Tue Dec 1 step; mark unknowns explicitly |
| Draft `/merchant-services-san-bernardino.html` brief/copy that is not a second homepage | Local head-term coverage later | Medium | GROWTH.md Dec 9 |
| Outline/draft guides 1 and 5 | Pillar Learn + Book companion | Medium | Dec 15–16 in GROWTH.md |
| Confirm quote reuse + introduction asks (ops/client) | Unblocks verticals and proof reuse | Low | Dec 2 |
| Keep homepage as Book hub; no H1 experiments | Protect conversion | Low | Verified |
| Measurement confirmation when board provides GSC/GA4 exports | Replaces preliminary themes with observed queries | Low once access | Do not invent numbers |

### Priority B — After client fact lock (target: before Jan 5 publish window)

| Item | Impact | Effort | Blocks |
|---|---|---|---|
| Publish About, statement-review, merchant-services SB; sitemap + index requests | Entity + commercial intent | Medium (Eng after approved drafts) | Reviewer, service-area/phone decisions, quote reuse |
| Homepage links to statement-review + About | Crawl path / UX | Low | Pages live |
| Publish guides 5 → 1 → 2 → 3 → 4 (Jan) | Answer-engine + assist content | Medium each | Foundation live; guide 4 second-reader claim check |
| GBP / Bing / Apple if eligible | Map-pack path | Medium | Office vs service-area |

### Priority C — Later in 90 days (late Jan – Feb)

| Item | Impact | Effort | Gate |
|---|---|---|---|
| Salon + retail vertical pages | Proof-backed vertical intent | Medium | Quote reconfirm; business confirms verticals |
| Guides 6–9 | Depth / Compare intent | Medium | Foundation + early guides healthy in GSC |
| Restaurant page | High demand vertical | Medium | Real restaurant conversation gate (Feb/Mar) |
| Program-offer pages, city pages, ads | High risk if early | — | Explicit GROWTH.md gates |

### Suggested backlog order for Dan

1. **This week:** fact interview (reviewer, role, office/service-area, program-model status, phone omit/publish); Calendly questions + test booking; GSC/GA4 confirmation exports.  
2. **In parallel (Morgan):** About + statement-review + SB merchant-services **drafts**; guide 1 and 5 outlines — all claim-checked, unpublished.  
3. **Jan 5+ (after fact lock + Eng):** publish foundation trio → guides 5, 1, 2, 3, 4 → salon/retail if approved.  
4. **Hold:** city pages, dual-pricing offer pages, savings SEO, ads.

### Expected business impact (qualitative)

- Foundation pages: split Book/local commercial intent off the single homepage URL; give answer engines citable entity/process pages.  
- First guides: capture Learn demand and support outreach conversations without over-claiming.  
- Outreach remains the December booking channel (GROWTH.md); search is the slow channel.

---

## 6. Handoff checklist for any future public copy

1. Pass PROJECT.md Copywriting Rules and AI-copy review checklist  
2. Claims table: no free review; no unverified program offer; no invented NAP/testimonials/rates  
3. Distinct title/H1/meta vs homepage  
4. Primary CTA: “Review My Processing Costs” → Calendly same-tab  
5. Liftable first paragraph (who, what, where, how to book)  
6. Internal links per GROWTH.md rules  
7. Add URL to `sitemap.xml` only when live  
8. Board approval for production implementation / merge / deploy  

---

## 7. Open asks for the board / client (SEO-critical)

1. Confirm reviewer name and role for About (Victor byline)  
2. What the merchant receives from the 30-minute review  
3. Legal name / DBA  
4. Program model confirmation (or explicit education-only)  
5. GBP eligibility and address / phone policy  
6. Cities actually served  
7. Calendly intake questions live + test booking  
8. Quote reuse approval for new pages  
9. GSC/GA4 baseline exports (indexing, queries, `booking_click` key event) — confirm live, do not assume BILLING.md  

---

## Document control

- Updated 2026-12-01 to incorporate `GROWTH.md` and `ONBOARDING_ASSESSMENT.md` after main un-ignored them  
- Based on: `PROJECT.md`, `GROWTH.md`, `ONBOARDING_ASSESSMENT.md`, live `index.html` / `sitemap.xml` / `robots.txt`  
- Not based on: fabricated analytics; unverified offers; external research that conflicts with PROJECT.md/GROWTH.md  
