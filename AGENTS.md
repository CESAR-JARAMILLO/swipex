# Agent guide — SwipeX Digital Growth

Proposed shared instructions for humans and AI agents working on https://www.swipexthefee.com. **Draft for board review** — not yet policy until approved.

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
| `GROWTH.md` | Dated expansion sequence (when present) — does not override `PROJECT.md` |
| `README.md` | Install, build, publish layout |
| `ONBOARDING_ASSESSMENT.md` / `IMPLEMENTATION.md` | Context / task checklists when present |
| `BILLING.md` | Local/gitignored launch billing notes — do not publish or force-add |

If a required doc is missing from the worktree, **stop and notify the board**. Do not invent client facts. External research is advisory only.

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

## Workflow

1. Work on an isolated branch or task worktree — not directly on production `main` deploys.
2. Read `PROJECT.md` before meaningful changes; update it when permanent decisions change.
3. Prefer small PRs with verification notes (build, CTA check, mobile, a11y smoke, canonical/sitemap if pages added).
4. **Never merge to production or deploy** without board approval.
5. Do not change `.gitignore` or force-add ignored files unless the board asks.

## Agents must not

- Merge, deploy, or point DNS without board approval
- Introduce frameworks, bundlers, CMSs, or paid services without approval
- Fabricate analytics, business claims, reviews, or contact details
- Open Calendly in a new tab or diverge review CTAs from the single booking URL
- Track FAQ toggles, scroll depth, or heatmaps in v1
- Message other agents’ threads for coordination — use the company board

## Before marking work ready for review

- [ ] CTAs still open the Calendly URL in the same tab
- [ ] Canonicals / sitemap / robots updated if pages were added
- [ ] Mobile layout + keyboard / basic a11y smoke
- [ ] `npm run build` succeeds; `site/` has no private docs or SCSS source
- [ ] No unverified business claims introduced
