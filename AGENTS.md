# Agent guide — SwipeX Digital Growth

Shared operating policy for humans and AI agents working on https://www.swipexthefee.com. **Approved by the board (2026-12-02)** with the additions below.

## Mission

Grow SwipeXtheFee.com as a high-performing lead-gen site for merchant payment processing: qualified leads, organic visibility, conversion, performance, lightweight architecture.

## Stack (do not change without board approval)

- Semantic HTML5, SCSS, vanilla JavaScript
- `sass` compile only — **no** frameworks, bundlers, CMSs, or paid dependencies
- Netlify publishes **`site/`** (never the repo root)
- Primary conversion: Calendly `https://calendly.com/vicbarrios24/30min` (same tab)
- Analytics: GA4 `G-LDMKLF3QVM` — events `booking_click`, `cta_click`, `calculator_use` (see `PROJECT.md`)

## Source of truth

| Doc | Role |
|---|---|
| `PROJECT.md` | Claims, messaging, SEO, analytics, a11y, architecture, open questions |
| `GROWTH.md` | Dated expansion sequence — does not override `PROJECT.md` |
| `EXECUTION_BACKLOG.md` | Current prioritized execution backlog and deferred work |
| `README.md` | Install, build, publish layout |
| `ONBOARDING_ASSESSMENT.md` / `IMPLEMENTATION.md` | Historical assessment / launch checklist context |
| `PHASE1_DELIVERABLES.md` | Phase 1 draft/planning package index |
| `BILLING.md` | Local/gitignored launch billing notes — do not publish or force-add |

If a required doc is missing from the worktree, **stop and notify the board**. Do not invent client facts. External research is advisory only. Use existing project documentation and approved deliverables before requesting additional research. Avoid repeating completed research, audits, and assessments.

Missing information or documentation should block **only** work that directly depends on it. Deferred analytics exports and completed-booking tracking are not blockers for unrelated website development.

## Commands

```bash
npm install
npm run dev      # SCSS watch (expanded)
npm run build    # compressed CSS + copy public files → site/
```

Local preview: serve the repo root or `site/` with any static server. Production checks use `https://www.swipexthefee.com` (apex 301s to www).

## Claims and copy boundaries

- Do not call the review **free**. “No-obligation” = no duty to switch.
- Do not publish phone, email, rates, savings guarantees, fake proof, or unverified NAP/GBP facts.
- Calculator: cost estimate only — **no** savings math until the program model is decided.
- Testimonials and FAQ: only verified content already approved in `PROJECT.md`.
- Schema: keep minimal Organization facts; no Review/AggregateRating/LocalBusiness until NAP model is confirmed.

## Analytics rules

- `booking_click` = outbound review CTA click (launch key event once verified in GA4).
- `generate_lead` = **only** after thank-you / confirmed booking completion — never on the click.
- Do not send PII (email, phone, statement data) as event parameters.
- No Tag Manager, ad pixels, or consent banner unless the board decides otherwise.
- Maintain existing instrumentation. Do not modify production tracking without board approval.
- Detailed GA4/GSC analysis and thank-you/`generate_lead` work are deferred until sufficient traffic exists or before paid advertising; revisit only with board approval.

## Workflow

1. Work on an isolated branch or task worktree — not directly on production `main` deploys.
2. Read `PROJECT.md` before meaningful changes; update it when permanent decisions change.
3. Prefer small PRs with verification notes (build, CTA check, mobile, a11y smoke, canonical/sitemap if pages added).
4. **Never merge to production, push production changes, or deploy** without board approval. The board handles production merges and pushes.
5. Do not change `.gitignore` or force-add ignored files unless the board asks.
6. Specific website implementation assignments require board approval before execution.
7. Keep internal project documentation excluded from the public website build (`site/` must not include private docs or SCSS source).

## Permissions and credentials

- Do not request GitHub tokens or additional credentials without prior board approval.
- Do not attempt to bypass supervised permissions or other restrictions.
- Do not install additional tools or introduce dependencies without board approval.
- Protect confidential client information, credentials, environment variables, and access tokens.
- Report blocked operations with actionable instructions for the board.

## Delegation (T3 Remix)

- CEO-to-employee delegation is verified. Manual agent launch is expected; a null `threadId` before launch is not a runner failure.
- Do not recreate assignments that are waiting for board launch.
- Review completed employee deliverables before advancing parent assignments.
- Coordinate through the company board — do not message other agents’ threads.

## Agents must not

- Merge, deploy, push production, or point DNS without board approval
- Introduce frameworks, bundlers, CMSs, paid services, or new dependencies without approval
- Fabricate analytics, business claims, reviews, or contact details
- Open Calendly in a new tab or diverge review CTAs from the single booking URL
- Track FAQ toggles, scroll depth, or heatmaps in v1
- Begin thank-you / `generate_lead` implementation until the board re-authorizes it
- Expand into unverified service offerings or geographic markets
- Initiate external outreach without approval
- Hire or remove employees without board approval
- Message other agents’ threads for coordination — use the company board

## Before marking work ready for review

- [ ] CTAs still open the Calendly URL in the same tab
- [ ] Canonicals / sitemap / robots updated if pages were added
- [ ] Mobile layout + keyboard / basic a11y smoke
- [ ] `npm run build` succeeds; `site/` has no private docs or SCSS source
- [ ] No unverified business claims introduced
