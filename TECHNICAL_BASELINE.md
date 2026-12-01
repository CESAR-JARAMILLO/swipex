# Technical baseline — SwipeX (2026-12-01)

Non-destructive assessment of production `https://www.swipexthefee.com` and local build integrity. No production changes were made. Scores and probe results below were recorded on this date; analytics account baselines (GA4 key events, GSC indexing) were **not** confirmed in the live accounts and are not invented here.

**Source of truth used:** `PROJECT.md`, `README.md`, live HTML/JS, `netlify.toml`.

**Doc availability note for the board:** On this branch / current `main` tip (`fca054b`), `GROWTH.md`, `ONBOARDING_ASSESSMENT.md`, and `IMPLEMENTATION.md` are **not present** in the tree. `.gitignore` no longer excludes them, but the files themselves were not re-added after the earlier removal commit. `BILLING.md` remains gitignored (expected). Dan: please restore those three docs on `main` (or confirm they stay local-only) so employee worktrees match onboarding instructions.

---

## 1. Lighthouse (production homepage)

**Method:** Local CLI `lighthouse@12.2.1` against live `https://www.swipexthefee.com/`, headless Google Chrome (`/Applications/Google Chrome.app`), 2026-12-01. PageSpeed Insights API returned HTTP 429 (quota exhausted) and was not used for scores.

| Form factor | Performance | Accessibility | Best Practices | SEO | Fetch time (UTC) |
|---|---:|---:|---:|---:|---|
| Mobile | **95** | **100** | **96** | **100** | 2026-12-01T18:47:18.919Z |
| Desktop | **100** | **100** | **96** | **100** | 2026-12-01T18:47:51.904Z |

**Mobile core metrics (selected):** FCP 1.1s · LCP 1.2s · TBT 270ms · CLS 0 · SI 1.4s · TTI 3.0s.

**Desktop core metrics (selected):** FCP 0.4s · LCP 0.7s · TBT 60ms · CLS 0 · SI 0.5s · TTI 0.8s.

**SEO/a11y audits observed as pass:** meta description, title, HTTP 200, valid robots.txt, canonical, crawlable anchors, indexable, viewport, color contrast, button/link names, `lang`, image `alt`.

**Best Practices −4 (both form factors):** `image-aspect-ratio` fail on header logo `swipex-logo.webp` — displayed ~120×36 (3.33) vs intrinsic 400×133 (3.01). HTML width/height attributes are `150`×`50` (3.00); CSS display size drifts slightly. Low priority; fix only with board-approved asset/CSS tweak.

**Other non-scoring notes (mobile):** third-party (gtag) main-thread cost ~270ms; unused JS potential ~75 KiB (gtag). Expected for GA4 on a static page; do not add a bundler to chase this.

**PROJECT.md launch target** is 90+ in each Lighthouse category without hurting the booking path — **met** on this run for Performance, Accessibility, and SEO; Best Practices is 96 (above 90) with the logo aspect nit as the only weighted BP miss.

---

## 2. Functionality smoke test

**Method:** Production browser preview at desktop (1280×800) and mobile preset (iPhone 12 Pro, 390×844), plus `curl` probes. No test booking was completed on Calendly (no client calendar pollution).

### Desktop (1280×800)
- Homepage title, canonical `https://www.swipexthefee.com/`, Organization JSON-LD, and `gtag` present.
- Skip link `#main` present; FAQ uses native `details`/`summary` (4 items).
- Sticky CTA hidden/desktop layout: nav CTA visible; calculator defaults `$50,000` @ `2.9%` → `$1,450` / `$17,400`.

### Mobile (390×844)
- Nav toggle `display:flex`; opens (`aria-expanded=true`, `is-open`), closes after in-page link click; hash `#how-it-works` set.
- Sticky bar `.sticky-cta` visible (`display:flex`, ~73px tall) with “Review My Costs”.

### Calculator
- Formula matches PROJECT.md: monthly = sales × (rate/100); annual = monthly × 12. No savings estimate.
- Edit test: `75,000` @ `2.5%` → `$1,875` / `$22,500`; sample note hides; annual label switches to “Your estimated annual processing cost”.
- `calculator_use` is wired once-per-page-view after input change (code review of `js/main.js`); event delivery in GA4 Realtime **not** verified (no account access).

### Calendly CTAs
- Live homepage: **8** `[data-booking-url]` anchors; all `https://calendly.com/vicbarrios24/30min`; none use `target="_blank"`.
- Locations observed: header/nav, hero, calculator, how-it-works, `#book`, final CTA, sticky (“Review My Costs”), footer — matches PROJECT.md path.
- Diagnostic CTA only: “Use my own numbers” → `#savings` with `data-cta="problem"` (should fire `cta_click`, not `booking_click`).
- Same-tab `booking_click` beacon + 1.5s fallback implemented in `js/main.js`. Hit arrival in GA4 **not** verified here.

---

## 3. Build integrity

**Commands run (local worktree, 2026-12-01):**

```bash
npm install
npm run build
```

**Result:** Success. `sass` compressed CSS (no source map) + `scripts/publish-site.js` assembled `site/`.

**`site/` contents (15 files):** `index.html`, `privacy.html`, `terms.html`, `404.html`, `robots.txt`, `sitemap.xml`, `css/styles.css`, `js/main.js`, favicon, and the six published logo assets listed in `scripts/publish-site.js`.

**Absent from `site/` (as required):** `PROJECT.md`, `README.md`, `scss/`, `scripts/`, `package.json`, `swipex-logo-source.jpg`, CSS source maps.

**Note:** `site/` is gitignored; Netlify builds from `npm run build` with `publish = "site"`.

---

## 4. Technical SEO / indexing readiness

| Check | Result |
|---|---|
| Preferred origin | `https://www.swipexthefee.com` |
| HTTP apex → HTTPS apex → HTTPS www | `http://swipexthefee.com/` → 301 `https://swipexthefee.com/` → 301 `https://www.swipexthefee.com/` → 200 |
| HTTP www → HTTPS www | 301 to `https://www.swipexthefee.com/` |
| HTTPS apex → www | 301 (`netlify.toml` Host condition) |
| HSTS | `strict-transport-security: max-age=31536000` on HTTPS responses |
| Homepage canonical / OG URL | `https://www.swipexthefee.com/` |
| Privacy / Terms canonicals | `.../privacy.html`, `.../terms.html` |
| `robots.txt` | `Allow: /` + Sitemap URL — live 200 |
| `sitemap.xml` | Homepage, privacy, terms — live 200 |
| Organization JSON-LD | Present on homepage; no phone/address/ratings |
| 404 | Live unknown path returns HTTP 404; body includes `meta name="robots" content="noindex"` |
| Share image tags | Intentionally omitted (PROJECT.md) until a real image exists |

**Not verified in this task (needs account access / exports):** Google Search Console coverage, sitemap submission status, GA4 key-event configuration, Realtime `booking_click` confirmation. Per company memory / BILLING note: request exports or access before treating measurement as verified.

---

## 5. Risks, blockers, and board/client input

1. **Missing shared docs on `main`:** `GROWTH.md`, `ONBOARDING_ASSESSMENT.md`, `IMPLEMENTATION.md` unavailable in this worktree — board should restore or clarify.
2. **Measurement unverified:** Do not treat indexing or conversion as proven until GA4 + GSC baselines are confirmed from the live accounts.
3. **Completed booking ≠ `booking_click`:** Clicks are instrumented; confirmed bookings are not. See `BOOKING_TRACKING_OPTIONS.md`.
4. **Logo aspect-ratio nit:** Minor Best Practices deduction; optional CSS/intrinsic dimension fix later.
5. **Open client facts (from PROJECT.md / memory):** program model, reviewer identity, GBP eligibility, legal DBA, public phone/email — still omitted correctly; do not invent.
6. **Calendly event questions:** PROJECT.md still flags qualifying questions as not confirmed on the event — product/ops, not a site defect.

---

## 6. Verification checklist (this assessment)

- [x] Lighthouse mobile + desktop recorded with method/date
- [x] Mobile + desktop smoke (nav, sticky, FAQ, skip link)
- [x] Calculator math + sample-note behavior
- [x] All homepage Calendly CTAs URL/same-tab check
- [x] `npm run build` + `site/` expectations
- [x] Canonicals, robots, sitemap, redirects, 404 noindex, Organization schema
- [ ] GA4 Realtime / key events (blocked — no account access)
- [ ] GSC indexing (blocked — no account access)
- [ ] Live completed test booking (intentionally not done)
