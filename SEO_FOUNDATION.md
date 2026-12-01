# SEO Foundation: Keyword Map and Content Priorities

**Owner:** Morgan (SEO & Content Lead)  
**Date:** 2026-12-01  
**Audience:** Dan (CEO) and execution backlog  
**Status:** Planning only. No production implementation, merges, deploys, or outreach in this deliverable.

## How to read this document

| Label | Meaning |
|---|---|
| **Verified** | Stated in `PROJECT.md`, live site copy/meta, or company memory from the board |
| **Assumption / recommendation** | Morgan judgment for sequencing, URLs, or keyword framing. Not a client-confirmed fact |
| **Blocked** | Cannot publish accurately until client / board facts exist |

**Source of truth:** `PROJECT.md`.  
**Missing in this worktree (gitignored, not force-added):** `GROWTH.md`, `ONBOARDING_ASSESSMENT.md`, `BILLING.md`, `IMPLEMENTATION.md`. Dated page/guide sequencing details that live only in `GROWTH.md` are **not invented here**. Where `PROJECT.md` names the foundation sequence, that sequence is used.

---

## 1. Review of existing SEO requirements

### Verified from PROJECT.md

**Primary intent:** Local commercial. San Bernardino merchants seeking lower or clearer credit card processing costs, or a statement review.

**Primary location:** San Bernardino, CA. County / Inland Empire is secondary context only. No multi-city doorway pages yet. Nearby cities (Rialto, Colton, Redlands, Fontana, Riverside, Ontario) only after real service proof and unique content.

**Keyword themes (natural use, not stuffing):**

- credit card processing San Bernardino
- merchant services San Bernardino
- payment processing San Bernardino
- processing statement review / effective rate

**Metadata approach:** Title + description name SwipeX, San Bernardino, cost review / merchant services. H1 stays cost-focused (not geo-stuffed). Geo reinforced in eyebrow, subhead, FAQ, footer.

**Live homepage SEO (verified in `index.html`):**

- Title: `Credit Card Processing Cost Review for San Bernardino Businesses | SwipeX`
- Meta description: 30-minute statement review framing; does not call the review free or a savings analysis
- Canonical / OG / schema origin: `https://www.swipexthefee.com/`
- Minimal `Organization` JSON-LD (name, description, `areaServed`, `knowsAbout`). No address, phone, ratings, or prices

**Local SEO rules:**

- GBP only if eligible; do not fabricate an office address
- No public phone, email, or street address
- Verified social proof only: Mendoza's Feed and Supply; Barber & Beauty Salon (both San Bernardino)
- Do not publish unfinished entity facts, pending FAQ answers, or placeholder proof

**AI / answer-engine direction (PROJECT.md):** Entity clarity first. Useful citable pages after facts are confirmed. Foundation sequence named in PROJECT.md:

1. About page  
2. Statement-review page  
3. San Bernardino merchant-services page  
4. Guides that each answer one owner question  

Publish those only after the facts they depend on are confirmed. Exact dated order lives in missing `GROWTH.md`.

**Claims gates that bind SEO copy:**

- Allowed: educational framing; “may reduce what they absorb”; statement review; San Bernardino service-area language
- Prohibited until verified: guaranteed savings, zero-fee / free processing, fake proof, invented rates, fake address
- Dual pricing / cash discount: definitions only until program model confirmed
- “No-obligation” = no duty to switch, **not** free
- Do not call the review free
- Calculator shows cost estimates, not savings deltas, until program model is verified

**Conversion / CRO constraints that affect content design:**

- Primary conversion: Calendly `https://calendly.com/vicbarrios24/30min` via `booking_click`
- One primary CTA path; do not add competing hero CTAs or long on-page forms in v1
- Goal is qualified booked reviews, not traffic volume
- Ads wait until a test booking and GA4 both work (measurement baselines still need live-account confirmation)

**Crawl / index baseline (repo):** `robots.txt` allows `/`. `sitemap.xml` lists homepage, `privacy.html`, `terms.html` only. No commercial or guide URLs exist yet.

### Docs gap for this review

Without `GROWTH.md` / onboarding assessment in this worktree, this foundation uses PROJECT.md + live public pages only. It does **not** invent week-by-week growth dates, guide titles unique to GROWTH.md, or baseline GSC/GA4 numbers.

---

## 2. Information gaps that block accurate commercial / local content

Ranked by how hard they block publishable SEO pages.

### Blocks credibility and About / entity pages

| Gap | Why it blocks | Status |
|---|---|---|
| Who the merchant talks to (name + role) | About, statement-review, FAQ, answer-engine entity block | **Blocked** (Open Questions) |
| What the owner receives on the 30-minute review beyond rates / fees / volume | Statement-review page body; booking trust copy | **Blocked** |
| Exact role: independent agent, ISO, or processor relationship | About / Organization clarity | **Blocked** |
| Legal business name / DBA beyond SwipeX | Footer, schema, GBP, citations consistency | **Blocked** |

### Blocks local SEO beyond the homepage

| Gap | Why it blocks | Status |
|---|---|---|
| GBP eligibility (office visit vs service-area only) | Map pack / LocalBusiness | **Blocked**; do not invent address |
| Physical address (only if real and appropriate) | NAP, citations, LocalBusiness | **Blocked**; public NAP currently omit |
| Full list of cities / counties actually served | City pages and service-area language | **Blocked** for expansion |
| Citation NAP (phone / email policy already omit) | Directory consistency after eligibility | **Blocked** until model confirmed |

### Blocks commercial offer and Compare-intent pages

| Gap | Why it blocks | Status |
|---|---|---|
| Program model (dual pricing / cash discount / IC+ / other) | Offer pages, savings math, FAQ expansion | **Blocked**; education-only until confirmed |
| Equipment, contracts, pricing, setup time, card brands | FAQ and commercial FAQs | Keep off-page until answered |
| Minimum volume / disqualified industries | Lead quality messaging; Calendly filters | **Blocked** |
| Calendly qualifying questions live? | Lead quality, not on-page SEO | Confirm with client / ops |

### Does **not** block educational content

Educational Learn pages can proceed with careful framing when they:

- Explain how to read a statement, effective rate, or CA fee concepts **without** claiming SwipeX offers a specific program
- Stay non-legal-advice on Civil Code §1748.1 / cash discount / dual pricing definitions
- Point CTA to the existing Calendly review (no free claim)

---

## 3. Preliminary keyword and search-intent map

Intent labels:

- **Book** — ready to request a statement / cost review  
- **Learn** — educational / research; nurture toward Book  
- **Compare** — evaluating processors, pricing models, or local providers  

Volume and ranking are **not** claimed here (no fabricated GSC/GA4). Themes are preliminary and advisory relative to PROJECT.md keyword themes.

### A. Homepage `/` (live)

| Primary themes | Intent | Notes |
|---|---|---|
| credit card processing cost / fees + San Bernardino | Book + Learn | Live title/H1 already cost-focused |
| merchant services San Bernardino (supporting) | Book | Eyebrow / meta; not H1 stuffing |
| statement review / processing cost review | Book | Primary conversion language |

**Job of the page:** Convert qualified San Bernardino owners. Remain the brand + booking hub. Do not try to rank as a deep educational guide or a pure “merchant services directory” page alone.

### B. Foundation commercial / entity pages (proposed; not live)

**Assumption / recommendation** on URL slugs below. Final paths need Engineering alignment and sitemap updates when approved to build.

| Proposed page | Example slug (recommendation) | Primary keywords / themes | Intent | Depends on |
|---|---|---|---|---|
| About SwipeX | `/about/` or `/about.html` | SwipeX San Bernardino; who reviews statements; merchant services company | Learn → Book | Reviewer identity, role, DBA, what they receive |
| Statement review | `/statement-review/` | processing statement review; credit card statement review; effective rate review | Book | Review deliverable; who they meet; bring-statement rules (already partially verified) |
| San Bernardino merchant services | `/san-bernardino-merchant-services/` | merchant services San Bernardino; credit card processing San Bernardino; payment processing San Bernardino | Book / Compare | Service-area confirmation; enough unique local proof; **not** a thin rewrite of homepage |

### C. First-wave guides (proposed; educational)

Publish only as single-question guides. Titles are **recommendations** until GROWTH.md is available to reconcile.

| Guide theme | Example intent query family | Intent | Can draft without client offer facts? |
|---|---|---|---|
| How to read a merchant processing statement | read credit card processing statement; statement fees explained | Learn | **Yes** (education) |
| Effective rate vs posted rate | effective rate credit card processing | Learn | **Yes** |
| Dual pricing vs cash discount (definitions) | dual pricing vs cash discount California | Learn / Compare | **Yes**, education only; **no** “SwipeX offers…” |
| Credit card fees for [vertical] in San Bernardino | restaurant credit card processing San Bernardino (etc.) | Learn → Book | **Partial** — local + vertical OK; no savings claims |
| What to bring to a processing cost review | merchant statement review checklist | Learn → Book | **Mostly yes** using verified booking rules |

### D. Later verticals (after foundation + proof)

Verticals in PROJECT.md scope: restaurants, salons/barbers, auto shops, retail, contractors, medical/dental, other local services.

| Pattern | Intent | Gate |
|---|---|---|
| `/[vertical]-credit-card-processing-san-bernardino/` (recommendation) | Book / Learn | Unique copy + preferably a vertical proof point; no doorway thin pages |
| Vertical + “cash discount / dual pricing” | Compare / Learn | Program model confirmation before offer language |

### E. Explicitly later / out of first wave

| Theme | Why wait |
|---|---|
| Multi-city pages | Service proof + unique content required |
| Rate / savings calculators as SEO pages | Program model unverified |
| “Free credit card processing” / zero-fee SERPs | Claims prohibited |
| GBP / citation push | Eligibility + NAP unresolved |
| Paid search landing variants | After test booking + GA4 confirmation |

---

## 4. Overlap analysis: homepage vs proposed commercial pages

### Risk

Homepage already targets San Bernardino + cost review + merchant services. A thin “San Bernardino merchant services” page that repeats the hero would cannibalize and dilute internal signals.

### Recommended division of labor

| Asset | Owns | Does not own |
|---|---|---|
| **Homepage `/`** | Brand; cost-problem narrative; calculator; how the review works; proof; FAQ highlights; primary booking CTAs; Organization schema | Long educational answers; deep “what is merchant services” encyclopedia; multi-city coverage |
| **About** | Who SwipeX is; who you meet; operating area; how to book; entity clarity for AI/search | Keyword-heavy “merchant services San Bernardino” ranking (support only) |
| **Statement review** | Process, prep, what happens in 30 minutes, what you leave with, CTA | Full local merchant-services pitch; vertical lists (link to home / vertical later) |
| **San Bernardino merchant services** | Local commercial head terms; why local owners book a review; service-area proof; internal links to statement review + guides | Duplicating homepage calculator/proof/FAQ wholesale |
| **Guides** | One question each; Learn intent; soft CTA to statement review or Calendly | Competing with statement-review Book intent as the primary page |

### Internal linking (recommendation)

- Home → Statement review, San Bernardino merchant services, About (once live)  
- San Bernardino merchant services → Statement review (Book) + 2–3 guides (Learn)  
- Guides → Statement review (primary) + Home (secondary)  
- Avoid reciprocal keyword-identical title tags across Home and San Bernardino merchant services

### Title / H1 differentiation (recommendation)

| Page | Title angle | H1 angle |
|---|---|---|
| Home | Cost review for San Bernardino businesses (live) | Cost question (live; do not rewrite for launch strategy) |
| Statement review | “30-minute processing statement review” | What the review covers / how it works |
| San Bernardino merchant services | “Merchant services in San Bernardino” + cost-clarity | Local merchant services / processing help without cloning home H1 |
| About | “About SwipeX” + San Bernardino | Who we are / who you meet |

---

## 5. Initial content priorities (next 90 days)

Phases below are **recommendations** sequenced from PROJECT.md CRO / Next Steps / AI Search. They are not a substitute for missing `GROWTH.md` dates.

### Priority A — Can proceed without new client offer facts

| Item | Impact | Effort | Notes |
|---|---|---|---|
| Keep homepage as Book hub; no competing SEO experiments on H1 yet | Protects conversion focus | Low | Verified: do not rewrite live H1 for launch |
| Draft **page briefs** (not publish) for About, statement review, San Bernardino merchant services | Unblocks Engineering when facts arrive | Medium | Include meta, H1, sections, internal links, claim checklist |
| Draft 2–3 **Learn** guides that are education-only (statement reading; effective rate; dual pricing definitions) | Builds answer-engine / organic depth later; supports sales conversations | Medium–High | Must pass PROJECT.md AI-copy checklist before any handoff |
| Keyword map maintenance after GSC access | Replaces preliminary themes with observed queries | Low once access exists | Do not fabricate baselines |
| Coordinate with Engineering on URL pattern, sitemap expansion, crawlable `<a>` links | Technical SEO readiness | Low (spec only) | Implementation needs separate approval |

### Priority B — Proceed only after client questionnaire answers

| Item | Impact | Effort | Blocks |
|---|---|---|---|
| Publish About | Entity / trust / AI clarity | Medium | Reviewer identity, role, DBA, deliverable |
| Publish Statement review | Strong Book-intent URL; supports home cannibalization split | Medium | Deliverable + who they meet |
| Publish San Bernardino merchant services | Competes for local commercial SERPs currently owned by aggressive city landers | Medium–High | Unique local proof; service-area confirmation; careful differentiation from home |
| Expand FAQ / FAQPage schema | Rich results potential | Low–Medium | Verified answers only |
| GBP + citations | Map pack / local trust | Medium | Eligibility + consistent NAP policy |

### Priority C — Later in the 90-day window (or after)

| Item | Impact | Effort | Gate |
|---|---|---|---|
| First vertical page (recommend salon or restaurant only with proof) | Qualified vertical traffic | Medium | Unique copy + preferably vertical testimonial or case fact |
| Program-model commercial page | High Convert for Compare queries | High | Program model confirmed |
| Nearby city pages | Expansion | High each | Real service proof; no doorways |
| Savings-oriented SEO / calculator claims | High risk if premature | — | Program model + claims approval |

### Suggested 90-day backlog order (execution view)

1. **Now:** briefs + education drafts (Priority A); comment client gaps into the company questionnaire stream.  
2. **When facts land:** About → Statement review → San Bernardino merchant services (foundation publish order from PROJECT.md).  
3. **Then:** 2–3 Learn guides live with internal links into statement review.  
4. **Only if proof exists:** one vertical page.  
5. **Measurement:** interpret GSC/GA4 when board provides exports or access; adjust keyword map; do not invent performance.

### Expected business impact (qualitative)

- Foundation pages: improve qualified discovery for Book-intent local queries and give answer engines citable entity/process pages.  
- Learn guides: support sales and capture research demand without over-claiming.  
- Holding offer/city pages: avoids claim risk and thin-page penalties that would hurt lead quality.

---

## 6. Handoff checklist for any future public copy

Before Engineering ships any page from this map:

1. Pass PROJECT.md **Copywriting Rules** and AI-copy review checklist  
2. Claims table: no free review, no unverified program offer, no invented NAP/testimonials/rates  
3. Distinct title/H1/meta vs homepage  
4. Primary CTA opens Calendly URL; same-tab behavior per PROJECT.md  
5. Add URL to `sitemap.xml` only when live and indexable  
6. Board approval for production implementation / merge / deploy  

---

## 7. Open asks for the board / client (SEO-critical subset)

1. Reviewer name and role for About + statement-review  
2. What the merchant receives from the 30-minute review  
3. Legal name / DBA  
4. Program model confirmation (or explicit “education only indefinitely”)  
5. GBP eligibility and whether any address may ever be public  
6. Cities actually served (for expansion gating)  
7. Confirm whether Calendly intake questions are live  
8. Provide GSC/GA4 baseline exports when measurement work starts (do not treat BILLING.md notes as verified performance)

---

## Document control

- Created for board task: SEO foundation keyword map and content priorities  
- Based on: `PROJECT.md`, live `index.html` / `sitemap.xml` / `robots.txt`, company memory  
- Not based on: fabricated analytics; invented GROWTH.md dates; unverified offers  
