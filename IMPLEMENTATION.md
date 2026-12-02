# Launch Implementation Plan

## Purpose

This is the active launch execution checklist for the SwipeX landing page.

`PROJECT.md` stays the permanent source of truth for business rules, copy, SEO, analytics, and architecture. This file tracks what to do next, in dependency order, until the first production launch is verified.

Complete tasks in phase order where a later task depends on an earlier one. Check a task only after it is implemented and verified. Do not check a task because the work was described, planned, or assumed.

### Checklist rules

1. Do not mark a task complete until it has been implemented and verified.
2. Do not assume external setup is complete without evidence.
3. Follow task dependencies.
4. Read `PROJECT.md` before making significant decisions.
5. Update `PROJECT.md` when implementation changes permanent architecture, SEO strategy, analytics strategy, copy rules, or business decisions.
6. Do not put temporary progress notes into `PROJECT.md`.
7. Use this file for temporary execution tracking.
8. Preserve the lightweight HTML + SCSS + vanilla JS architecture.
9. Do not introduce dependencies unless necessary.
10. Do not invent business information.

Work from the first relevant unchecked task. Phases 0 through 9 are pre-launch. Do not attach the public domain or request indexing until Phase 10 production checks pass. Phase 13 must not delay that launch.

## Current Status

**Site is live** at `https://www.swipexthefee.com` (apex 301s to www). Launch HTML/CSS/JS, Calendly review CTAs (same tab), crawl files, and preferred-origin canonicals are in production. Non-destructive verification is recorded in `TECHNICAL_BASELINE.md` (2026-12-01): Lighthouse mobile/desktop met the PROJECT.md 90+ category targets on that run; redirects, robots, sitemap, 404 `noindex`, calculator math, and same-tab booking CTA smoke passed.

Historical phase checkboxes below remain the launch record — do not rewrite them as if pre-launch work is still pending. Do **not** mark the following verified without live-account evidence: GA4 Realtime / key-event configuration, GSC indexing or sitemap submission, or a completed test booking.

**Post-launch note (board 2026-12-02):** Thank-you / `generate_lead` completed-booking tracking and detailed GA4/GSC performance analysis are deferred. Keep existing instrumentation (`booking_click`, `cta_click`, `calculator_use`). Growth priority is website expansion and credibility; specific page builds still need board authorization.

**Still open / unverified:** consent-banner decision; GA4 Realtime + marking `booking_click` as a key event; Search Console coverage; Calendly qualifying questions; completed booking path; open client facts in `PROJECT.md`.

## Phase 0: Required Client Information

These values are not in the repo. Do not guess them. Items marked **BLOCKS** stop the later tasks named on that line.

- [x] **Confirm the scheduler provider and production booking URL**
  - Priority: Critical
  - Blocks: Phase 1 booking-link replacement, Phase 5 `booking_click`, Phase 6 phone test, Phase 10 booking check
  - Decision (2026-10-14): Calendly, `https://calendly.com/vicbarrios24/30min`
  - Use this URL on every review CTA: hero, nav, calculator, how it works, `#book`, final CTA, sticky bar, and footer. Same tab. Each keeps `data-booking-url`. “Use my own numbers” still goes to `#savings`. Section links (How It Works, Savings, FAQ) still scroll.
  - Not verified yet: whether that Calendly event asks business type, monthly card-volume range, city, and whether they have a recent statement. See the open item below.

- [x] **Confirm the public phone and email, or decide to omit both**
  - Priority: Critical
  - Blocks: Phase 1 footer contact replacement, Phase 4 contact check, Phase 9 footer check
  - Decision (2026-10-14): omit both. Do not publish a phone number or an email address. Remove the footer placeholders in Phase 1. Do not invent replacements.

- [x] **Confirm what “no-obligation” means**
  - Priority: High
  - Blocks: final hero trust line and meta description in Phase 3 and Phase 9
  - Decision (2026-11-12): it means no duty to switch. It does not mean the review is free. Keep the hero trust line “No-obligation statement review.” The booking band keeps “No pressure to switch.” Do not add “free.” Do not call the review a savings analysis or a free review. The meta description was rewritten in Phase 3 (2026-11-18).

- [x] **Choose privacy and terms handling**
  - Priority: Critical
  - Blocks: Phase 1 legal links, Phase 9 legal check
  - Decision (2026-11-12): publish `privacy.html` and `terms.html`. They describe the current website only. No phone and no email. Canonical tags were added on 2026-11-18. `privacy.html` discloses Google Analytics 4 as of 2026-11-18. A lawyer has not reviewed them. Do not invent a contact address.

- [ ] **Confirm whether GA4-only tracking needs a consent banner**
  - Priority: Medium
  - Blocks: the consent task in Phase 5 only. It does not block adding the GA4 tag after the Measurement ID exists
  - Verify: a yes or no for this business. Do not assume a banner is required

- [x] **Confirm the final production domain**
  - Priority: Critical
  - Blocks: Phase 2 hostname, Phase 3 canonical, Open Graph, schema `url`, `robots.txt`, and `sitemap.xml`, Phase 10, Phase 11
  - Decision (2026-11-13): `swipexthefee.com`. Preferred host is `www`. The production origin is `https://www.swipexthefee.com`. The apex redirects to `www`. Phase 3 (2026-11-18) set the homepage canonical to that origin. Do not point public DNS until Phase 10.

- [x] **Choose the canonical hostname: `www` or apex**
  - Priority: Critical
  - Blocks: Phase 2 redirects, Phase 3 canonical, Phase 10 redirect check
  - Decision (2026-11-13): `www`. Origin: `https://www.swipexthefee.com`. `https://swipexthefee.com` redirects to that origin. Do not point public DNS until Phase 10.

- [x] **Obtain the GA4 Measurement ID**
  - Priority: Critical
  - Blocks: Phase 5
  - Verify: a `G-` Measurement ID for the property that will receive production traffic
  - Done (2026-11-18): `G-LDMKLF3QVM`

- [ ] **Confirm the Google account that will own Search Console**
  - Priority: High
  - Blocks: Phase 11
  - Verify: the account is named. Ownership verification happens after the site is live, not in this phase

- [ ] **Confirm the Calendly event asks the qualifying questions**
  - Priority: High
  - Depends on: the scheduler URL above. Does not block putting that URL on the CTAs.
  - Verify: the event at `https://calendly.com/vicbarrios24/30min` asks business type, monthly card-volume range, city, and whether they have a recent statement

- [x] **Confirm the Socorrito Store quote may stay public**
  - Priority: High
  - Blocks: leaving the quote in the proof section through Phase 9
  - Verify: the client still approves the quote, including “We've saved thousands in fees,” with attribution Socorrito Store, San Bernardino, CA. If approval is withdrawn, remove the quote before launch. Do not replace it with a fabricated one
  - Done (2026-11-19): the client replaced that quote. The page now uses their supplied quotes from Mendoza's Feed and Supply and Barber & Beauty Salon, both in San Bernardino, CA.

These are missing and do **not** block the first launch. Leave them for Phase 13:

- Legal entity name beyond SwipeX
- Who the merchant meets, and any extra description of what they receive. The page may keep the current 30-minute statement review
- Office address. Do not invent one
- Google Business Profile eligibility
- Payment program model, equipment, contracts, card brands, and pricing
- Minimum card volume
- A real explainer video

Service area is already decided: San Bernardino first, County and Inland Empire only as supporting context. Do not reopen it here.

## Phase 1: Critical Launch Blockers

Clear the public page before any production hostname points at it. Domain replacement, crawl files, and GA4 are also launch blockers. Their tasks are in Phases 2, 3, and 5 because they need Phase 0. Do not skip them.

- [x] **Replace the hero video control with a static review card**
  - Priority: Critical
  - Files: `index.html`, `scss/_components.scss`, `js/main.js` (no longer initializes the video facade)
  - Decision (2026-11-13): card text is what the review covers (rates, fees, volume), device choice (countertop, handheld, or register setup), and no pressure to switch. Nothing is required to book. A statement is only for monthly card sales high enough that it shows what they pay. No dollar amount, because published processor cutoffs disagree. Do not say the review is free. Do not use “See how businesses reduce processing costs.”
  - Verify: the HTML has no `PLACEHOLDER_VIDEO_ID`, no “Video thumbnail placeholder,” and no play button that fails to load a player. No iframe is present on first load. Core card text is in the HTML

- [x] **Remove the two temporary proof cards**
  - Priority: Critical
  - Files: `index.html`, `scss/_components.scss`
  - Depends on: none
  - Decision (2026-11-13): the public HTML has one proof card, the Socorrito Store quote. “Temporary template” and “not a customer result” are gone. The quote stays until its Phase 0 approval is withdrawn.

- [x] **Remove placeholder phone and email**
  - Priority: Critical
  - Files: `index.html`
  - Depends on: Phase 0 phone and email decision (done: omit both)
  - Decision (2026-11-13): the homepage footer has no phone and no email. `hello@example.com`, `mailto:hello@example.com`, `tel:+10000000000`, and `(000) 000-0000` are gone. No replacement contact was added.

- [x] **Fix Privacy and Terms links**
  - Priority: Critical
  - Files: `privacy.html`, `terms.html`. Homepage footer links were already `/privacy.html` and `/terms.html`.
  - Depends on: Phase 0 privacy decision (done)
  - Verify: footer links open these pages. Neither URL 404s. The legal pages do not repeat the homepage placeholder phone or email. Their review CTAs use `https://calendly.com/vicbarrios24/30min`. `index.html` booking links stay on the separate Phase 1 task.

- [x] **Point every review CTA at the Calendly URL**
  - Priority: Critical
  - Files: `index.html` (hero, nav CTA, calculator, how it works, `#book`, final CTA, sticky bar, footer). `privacy.html` and `terms.html` already used the URL. Each keeps `data-booking-url`
  - Depends on: Phase 0 booking URL (done)
  - URL: `https://calendly.com/vicbarrios24/30min`
  - Decision (2026-11-13): every “Review My Processing Costs” and “Review My Costs” link uses that URL, in the same tab, with `data-booking-url` in sync. None use `example.com` or `target="_blank"`. “Use my own numbers” still goes to `#savings`. How It Works, Savings, and FAQ in the nav still scroll.

## Phase 2: Production Domain and Netlify

Prepare hosting here. Point the public DNS at the site in Phase 10, after Phases 1, 3, 5, and 6 are verified. Publishing the repo root would expose `PROJECT.md`.

- [x] **Record the production domain and preferred host**
  - Priority: Critical
  - Files: this file, and `PROJECT.md` Open Questions / Decisions
  - Depends on: Phase 0 domain and hostname
  - Decision (2026-11-13): canonical origin is `https://www.swipexthefee.com`. The apex redirects to `www`. Phase 3 (2026-11-18) replaced the homepage `example.com` canonical.

- [ ] **Create the Netlify site from the GitHub repo**
  - Priority: High
  - Depends on: a Netlify account the client controls
  - Verify: the site exists. The production domain is not the public URL yet unless Phase 10 has started

- [x] **Set the publish directory to public files only**
  - Priority: Critical
  - Files: `netlify.toml`, `scripts/publish-site.js`
  - Depends on: none
  - Verify: the deployed file set is `index.html`, `privacy.html`, `terms.html`, `robots.txt`, `sitemap.xml`, `css/styles.css`, `js/main.js`, and the logo/favicon assets the page requests. It does not include `PROJECT.md`, `README.md`, `scss/`, `scripts/`, `package.json`, `node_modules`, or `assets/images/swipex-logo-source.jpg`
  - Done (2026-11-18): `npm run build` writes that set to `site/`, and `netlify.toml` publishes `site/`. `404.html` is included. The build script rejects the private files above.

- [x] **Set the build so production CSS is the compressed file**
  - Priority: High
  - Files: `package.json` script `build`
  - Depends on: the publish decision above
  - Verify: the browser receives `css/styles.css`, not SCSS. If Netlify runs `npm run build`, `node_modules` is still outside the publish folder. A no-build deploy is acceptable when the committed compressed CSS is the artifact
  - Done (2026-11-18): `npm run build` compiles compressed CSS with no source map, then copies that file into `site/css/styles.css`. SCSS stays out of `site/`.

- [ ] **Add the custom domain in Netlify without flipping public DNS early**
  - Priority: High
  - Depends on: Phase 0 domain, and Phase 10 for the public cutover
  - Verify: DNS instructions are known. The previous placeholder site is not what Google can fetch at the production host

- [x] **Plan the host redirect**
  - Priority: High
  - Files: `netlify.toml`, Netlify domain settings
  - Depends on: Phase 0 hostname choice (done: `www`)
  - Decision (2026-11-13): `https://swipexthefee.com` and `http://` both 301 to `https://www.swipexthefee.com`. Confirm the live redirects in Phase 10.
  - Done (2026-11-18): `netlify.toml` 301s the apex host to `https://www.swipexthefee.com/:splat`. Force HTTPS is a Netlify UI setting, not a file rule. Confirm both after DNS in Phase 10.

- [x] **Add a simple custom 404**
  - Priority: Low
  - Files: `404.html`, same stylesheet
  - Depends on: publish setup
  - Verify: an unknown path on the production host returns the project 404, not a linked hole from the homepage
  - Done (2026-11-18): `404.html` uses the site stylesheet, has `noindex`, and is copied into `site/`. The live 404 status is a Phase 10 check.

## Phase 3: Technical SEO and Indexing Preparation

Do this after the Phase 0 domain is known and the Phase 1 page cleanup is in the HTML. Crawl files must use the production origin. Do not submit them to Google until Phase 11.

- [ ] **Confirm the title and the single H1**
  - Priority: Medium
  - Files: `index.html`
  - Verify: the title still names SwipeX, San Bernardino, and a cost review or merchant services. The only H1 remains “How Much Are Credit Card Fees Costing Your Business?” Do not rewrite the H1 for launch

- [x] **Rewrite the meta description and Open Graph description**
  - Priority: High
  - Files: `index.html`
  - Depends on: Phase 0 no-obligation decision (done, 2026-11-12), and Phase 1 removal of the video control
  - Verify: the description matches “Review My Processing Costs” and the statement review. It does not ask the visitor to watch an explainer. It does not call the review a savings analysis or a free review. “No-obligation,” if it remains, means no duty to switch.
  - Done (2026-11-18): the meta description and the Open Graph and Twitter descriptions name the 30-minute statement review. They do not say “savings analysis” or “free.”

- [x] **Set the canonical URL**
  - Priority: Critical
  - Files: `index.html`
  - Depends on: Phase 0 domain and hostname
  - Verify: `link rel="canonical"` is the production homepage, absolute, HTTPS, preferred host. It is not `example.com`, localhost, or a Netlify subdomain
  - Done (2026-11-18): `https://www.swipexthefee.com/`

- [x] **Set Open Graph and Twitter URLs**
  - Priority: High
  - Files: `index.html`
  - Depends on: canonical origin
  - Verify: `og:url` matches the canonical. `og:title` and `twitter:title` match the live offer. No social URL uses `example.com`
  - Done (2026-11-18): `og:url` is `https://www.swipexthefee.com/`. Titles are unchanged. Twitter card is `summary` because there is no share image.

- [x] **Fix or remove the share image**
  - Priority: High
  - Files: `index.html`, and a new image under `assets/images/` only if a real share image exists
  - Depends on: canonical origin
  - Verify: `og:image` and `twitter:image` point at a file that returns 200 on the production origin, or those two tags are removed. `assets/images/og-image.jpg` does not exist today
  - Done (2026-11-18): both image tags were removed. No share image was added.

- [ ] **Confirm favicon and logo alt text**
  - Priority: Low
  - Files: `index.html`, `assets/icons/favicon.svg`
  - Verify: the SVG favicon link resolves. Logo alt text remains “SWIPEX.” Decorative icons stay `aria-hidden`

- [x] **Add `robots.txt`**
  - Priority: High
  - Files: `robots.txt`
  - Depends on: production origin
  - Verify: the file allows crawling of `/`. It does not disallow the homepage. The sitemap line uses the production sitemap URL. There is no `noindex` in HTML and no `X-Robots-Tag: noindex` in Netlify headers
  - Done (2026-11-18): `User-agent: *` with `Allow: /`, and `Sitemap: https://www.swipexthefee.com/sitemap.xml`. Public HTML has no `noindex`. Netlify headers are not set yet. Confirm there is no `X-Robots-Tag: noindex` when the host exists, in Phase 10.

- [x] **Add `sitemap.xml`**
  - Priority: High
  - Files: `sitemap.xml`
  - Depends on: canonical URL
  - Verify: the URLs are the production homepage, `/privacy.html`, and `/terms.html`. Each matches the canonical host exactly.
  - Done (2026-11-18): those three URLs, on `https://www.swipexthefee.com`. `privacy.html` and `terms.html` now have matching canonical tags.

- [ ] **Confirm indexable content and internal links**
  - Priority: High
  - Files: `index.html`
  - Depends on: Phase 1
  - Verify: hero, cost example, calculator defaults, review steps, FAQ, and booking explanation are in the HTML without JavaScript. In-page links are `<a href>` to real IDs. Linked legal URLs exist or are gone. Placeholder comments that mention `example.com` or `PLACEHOLDER` are gone

- [ ] **Confirm status-code behavior on the live host**
  - Priority: High
  - Depends on: Phase 10
  - Verify: homepage returns 200. Preferred-host and HTTPS redirects return 301. Removed legal URLs are not linked. `/index.html` does not remain a second indexable homepage if the canonical is `/`

## Phase 4: Local SEO

Verify the existing San Bernardino page. Do not add city pages, a fake address, ratings, or LocalBusiness schema.

- [ ] **Re-check San Bernardino wording after the Phase 1 edits**
  - Priority: High
  - Files: `index.html`
  - Verify: San Bernardino remains in the eyebrow, subhead, cost example, business-type intro, FAQ, footer, and schema. The H1 is still the cost question. County and Inland Empire stay secondary

- [ ] **Keep the public business name consistent**
  - Priority: Medium
  - Files: `index.html` Organization JSON-LD
  - Verify: the visible name and schema `name` are SwipeX, with `alternateName` SWIPEX. Do not invent a legal entity

- [ ] **Match footer contact to the Phase 0 decision**
  - Priority: Critical
  - Files: `index.html`
  - Depends on: Phase 1 contact task
  - Verify: phone and email match the confirmed values, or both are absent. No street address was added

- [ ] **Update Organization schema URL only**
  - Priority: High
  - Files: `index.html` JSON-LD
  - Depends on: production canonical
  - Verify: `url` is the production homepage. `areaServed` still lists San Bernardino, San Bernardino County, and Inland Empire. There is no address, phone, email, logo URL you have not actually published, price, rating, or review snippet. JSON parses

- [ ] **Leave Google Business Profile for later**
  - Priority: Low
  - Verify: no office address was added to the site to chase a map listing. GBP stays a Phase 13 item until eligibility is known

## Phase 5: Analytics and Conversion Tracking

Use the event names in `PROJECT.md`. The launch key event is `booking_click`. Do not also send `generate_lead`.

- [x] **Add one GA4 tag**
  - Priority: Critical
  - Files: `index.html`, `privacy.html`, `terms.html`
  - Depends on: Phase 0 Measurement ID
  - Verify: the official tag is present once, uses that ID, and loads async. No second tag, no ad pixel, no heatmap
  - Done (2026-11-18): one `gtag.js` tag for `G-LDMKLF3QVM` on each public page. `privacy.html` discloses it. No consent banner, because Phase 0 has not required one.

- [ ] **Add a consent banner only if Phase 0 required one**
  - Priority: Medium
  - Depends on: Phase 0 consent decision
  - Verify: if the decision was no, the page has no banner. If yes, the tag follows that decision and the banner text was approved

- [x] **Track `cta_click` on in-page CTAs**
  - Priority: High
  - Files: `js/main.js`
  - Verify: one `cta_click` for “Use my own numbers” (`location`: `problem`), which scrolls to `#savings`. Review CTAs are `booking_click`, not `cta_click`. Do not fire both for the same click
  - Done (2026-11-18): that link has `data-cta="problem"`. One document click listener sends `cta_click` and does not also send `booking_click`.

- [x] **Track `booking_click` once per scheduler click**
  - Priority: Critical
  - Files: `js/main.js`
  - Depends on: real `data-booking-url` links from Phase 1
  - Verify: hero, nav, calculator, how it works, the `#book` button, final CTA, sticky bar, and footer each send one `booking_click`. “Use my own numbers” does not
  - Done (2026-11-18): one click listener on `[data-booking-url]`. No event parameters.

- [x] **Track `calculator_use` once per page view**
  - Priority: Medium
  - Files: `js/main.js`
  - Verify: the event fires after the visitor changes an input and a result is shown. It does not fire on load, and it does not fire on every keystroke. Event parameters do not include sales or rate
  - Done (2026-11-18): the first input change sends one `calculator_use` with no parameters.

- [x] **Leave `video_play` and `generate_lead` unwired**
  - Priority: High
  - Verify: no `video_play` event exists while there is no real video. No `generate_lead` event exists while there is no thank-you or completion URL
  - Done (2026-11-18): neither event name is in `js/main.js`.

- [ ] **Confirm events in GA4**
  - Priority: Critical
  - Depends on: a loaded page, ideally the production URL or a preview that uses the production ID
  - Verify: Realtime shows one `page_view` for one visit. One scheduler click shows one `booking_click`. Repeating the click path does not double-count from two listeners. No phone, email, statement detail, or calculator amounts appear in the hit

- [ ] **Mark `booking_click` as the key event**
  - Priority: Critical
  - Depends on: the event arriving in GA4
  - Verify: GA4 shows `booking_click` as the key event. `generate_lead` is not also a key event

## Phase 6: Lead Generation Flow

- [ ] **Keep one primary path**
  - Priority: Critical
  - Files: `index.html`
  - Depends on: Phase 1
  - Verify: every “Review My Processing Costs” and “Review My Costs” control opens `https://calendly.com/vicbarrios24/30min` in the same tab. The `#book` band still explains the 30-minute review. “Use my own numbers” scrolls to `#savings`. How It Works, Savings, and FAQ still scroll

- [ ] **Stop a blank rate from reading as a $0 quote**
  - Priority: Medium
  - Files: `js/main.js`
  - Verify: clearing the rate, or typing a non-number, does not present “Your estimated annual processing cost” as $0. The formula stays `monthly = sales × (rate / 100)` and `annual = monthly × 12`. Defaults remain $50,000 and 2.9% until a field is edited. No savings delta is added

- [ ] **Complete one real booking on a phone**
  - Priority: Critical
  - Depends on: Phase 0 scheduler, Phase 1 links
  - Verify: from the sticky bar and from the `#book` button, the scheduler opens in the same tab and a test appointment can be finished. Qualifying questions are on the scheduler. There is no long form on the page. No thank-you URL is required for this launch

## Phase 7: Mobile and Accessibility QA

Check after Phase 1 changes the hero. The stacked hero stays left-aligned. Do not center it. Trust checks stay one item per row at every width.

- [ ] **Review the stacked hero and trust list**
  - Priority: High
  - Files: `index.html`, `scss/_layout.scss`
  - Verify: at about 320, 375, 390, and 430px the hero stacks, copy stays left-aligned, and each trust item is its own row. At 1024px the hero is two columns. No horizontal overflow

- [ ] **Review tap targets and the sticky bar**
  - Priority: High
  - Verify: the primary CTA, menu button, and sticky “Review My Costs” control are easy to tap. The sticky bar does not cover the footer. It hides from 768px up

- [ ] **Review the static hero card, calculator, and nav**
  - Priority: High
  - Verify: the review card keeps its shape on a phone. Below 768px the yearly calculator figure sits above the inputs and stays at least as large as the worked example. From 768px, inputs are on the left and the result is on the right. The menu opens, closes, and follows the in-page links

- [ ] **Fix calculator keyboard order from 768px up**
  - Priority: Medium
  - Files: `index.html`, `scss/_components.scss`
  - Verify: when the inputs are visually on the left, keyboard order reaches the inputs before the result’s booking link. On a phone, the yearly figure still appears above the inputs

- [ ] **Confirm contrast, focus, labels, alt text, and headings**
  - Priority: High
  - Verify: primary teal buttons stay on `#01808a` or darker (white on `#01808a` is about 4.7:1). Focus rings remain visible. Calculator inputs keep their labels. FAQ still uses `details` / `summary`. One H1, then H2 sections, then H3s for steps and business types. Logo alt text is present. Run this with the keyboard, not only a mouse

## Phase 8: Performance and Lighthouse

The required scored run is against the production URL in Phase 10. A local pass before DNS is useful and does not replace it.

Targets, not guarantees: Performance 90+, Accessibility 90+, Best Practices 90+, SEO 90+. Do not hurt the booking path to chase 100.

- [ ] **Keep the page on the current performance baseline**
  - Priority: High
  - Files: `index.html`, `css/styles.css`, `js/main.js`, `assets/`
  - Verify: system fonts only. Header logo is not lazy-loaded and keeps width and height. Footer logo stays `loading="lazy"`. `js/main.js` stays `defer`. Production CSS is the compressed `npm run build` output. No YouTube or Vimeo iframe on first load. GA4 is the only third-party script

- [ ] **Run Lighthouse mobile and desktop locally, if a static server is available**
  - Priority: Medium
  - Depends on: Phases 1 and 3 in the local files
  - Verify: scores and failing audits are noted in this file. Fix launch failures before Phase 10. Record that this was not the production run

## Phase 9: Content and Final QA

- [ ] **Search the public page for placeholders and banned punctuation**
  - Priority: Critical
  - Files: `index.html`, `privacy.html`, `terms.html` if they exist
  - Verify: no `example.com`, no `PLACEHOLDER`, no “Video thumbnail placeholder,” no “Temporary template,” no “Answer pending,” no em dashes in user-facing copy. CTA wording matches `PROJECT.md`. The footer copyright and “No savings guaranteed” line remain

- [ ] **Re-read claims**
  - Priority: Critical
  - Verify: the cost example is still labeled as sample figures. The calculator is still an estimate, not a quote. Dual pricing is not offered as a SwipeX product. The California FAQ still says it is not legal advice. The Socorrito quote is present only with Phase 0 approval. No zero-fee, guaranteed-savings, or unverified “free” claim was added

- [ ] **Click every remaining link**
  - Priority: High
  - Verify: nav, logo, in-page CTAs, scheduler links, and legal links go where Phase 1 and Phase 6 defined. The footer year can be filled by JS. No internal note is visible

## Phase 10: Production Launch

Do this only after Phases 0 through 9 are checked, except the live-only verifies inside Phase 3 and Phase 8.

- [ ] **Build production CSS**
  - Priority: High
  - Verify: `npm run build` succeeds. `css/styles.css` is compressed and has no `sourceMappingURL`. `css/styles.css.map` is not deployed

- [ ] **Deploy the public file set to Netlify**
  - Priority: Critical
  - Depends on: Phase 2 publish setup
  - Verify: the deploy log shows the public files. `PROJECT.md` is not reachable at `/PROJECT.md`

- [ ] **Connect DNS for the production domain**
  - Priority: Critical
  - Depends on: Phase 0 domain
  - Verify: the preferred host loads the new deploy

- [ ] **Verify HTTPS, the host redirect, and the homepage status**
  - Priority: Critical
  - Verify: HTTPS is valid. HTTP redirects to HTTPS. The non-preferred host 301s to the canonical host. The homepage returns 200

- [ ] **Verify canonical, robots, and sitemap on the live host**
  - Priority: Critical
  - Verify: view-source canonical matches the live preferred URL. `/robots.txt` and `/sitemap.xml` return 200 and name that same host. The live HTML has no `noindex`

- [ ] **Verify booking, calculator, and hero on production**
  - Priority: Critical
  - Verify: the phone booking path still works on the live URL. The calculator still shows the sample until edited. The hero has the static card, not a dead play button

- [ ] **Verify GA4 on production**
  - Priority: Critical
  - Depends on: Phase 5
  - Verify: Realtime shows a `page_view` and one `booking_click` for one test click. The browser console has no errors from the tag or the page script

- [ ] **Check failed requests**
  - Priority: High
  - Verify: CSS, JS, favicon, and logos return 200. The share image returns 200 or the tags are absent. No request goes to `example.com`

- [ ] **Run Lighthouse mobile and desktop on the production URL**
  - Priority: High
  - Verify: results are recorded here. Failures that break booking, indexing, or the 90 target in a serious way are fixed before Phase 11

## Phase 11: Google Indexing

Start only after Phase 10. Requesting indexing does not guarantee that Google will index or rank the page.

- [ ] **Create a Search Console Domain property**
  - Priority: Critical
  - Depends on: Phase 0 Google account, Phase 10 live domain
  - Verify: the property is the domain, not a leftover URL-prefix for `example.com` or a Netlify subdomain

- [ ] **Verify ownership**
  - Priority: Critical
  - Verify: Search Console shows the domain as verified. DNS verification is preferred

- [ ] **Submit `sitemap.xml`**
  - Priority: Critical
  - Depends on: live sitemap from Phase 10
  - Verify: the submitted URL is the production sitemap and Search Console accepts it

- [ ] **Inspect the homepage**
  - Priority: Critical
  - Verify: the inspected URL is the canonical homepage. Google reports it can be crawled. The indexed canonical, once available, is not `example.com`

- [ ] **Request indexing**
  - Priority: High
  - Depends on: the inspection result
  - Verify: the request was submitted. Coverage is checked again later in Phase 12. This step is not marked complete merely because the button was available

- [ ] **Confirm the sitemap was processed**
  - Priority: Medium
  - Verify: Search Console shows the sitemap discovered, or the processing status is recorded here with the date

## Phase 12: Immediately After Launch

- [ ] **Watch GA4 for a real visit and the test conversion**
  - Priority: Critical
  - Verify: production traffic appears. The test booking produced one `booking_click`. No PII is in the event

- [ ] **Check Search Console coverage**
  - Priority: High
  - Verify: the homepage status is recorded after Google fetches it. Crawl errors, robots blocks, and canonical mismatches are fixed if they appear

- [ ] **Run PageSpeed Insights on the live URL**
  - Priority: Medium
  - Verify: mobile and desktop results are noted. Critical production failures are fixed without adding libraries

- [ ] **Fix only critical production issues**
  - Priority: High
  - Verify: any fix is rechecked on the live URL. New ideas go to Phase 13 instead of reopening the launch

- [ ] **Start the first real conversations**
  - Priority: Medium
  - Verify: a short note exists of who was contacted and whether they booked. Ads stay off

## Phase 13: Post-Launch Improvements

Do not block launch on these.

- [ ] More verified testimonials, each with a business name, city, and an approved result
- [ ] Real explainer video, thumbnail, captions, and only then `video_play`
- [ ] Thank-you or scheduler completion URL, then switch the key event from `booking_click` to `generate_lead`
- [ ] Google Business Profile, only if eligible, with the same name, phone, and area as the site
- [ ] LocalBusiness schema only after NAP and the GBP model are real. FAQPage schema only after more answers are real
- [ ] Citations and chamber listings after NAP is stable
- [ ] Program-model copy, equipment, contracts, card brands, and pricing, each only after it is confirmed
- [ ] Savings-delta calculator math only after the program model supports it
- [ ] Nearby-city pages only with proof that SwipeX serves that city
- [ ] Paid ads only after a test booking and GA4 both work
- [ ] Headline or layout tests only after real lead volume
- [ ] Hide the sticky CTA when `#book` is in view
- [ ] Announce calculator results with a live region
- [ ] Change `.gitignore` from `.css.map` to `*.css.map` so `css/styles.css.map` stays untracked
- [ ] Security headers such as `X-Content-Type-Options` and a referrer policy, with any Content-Security-Policy written to allow the one GA4 tag
- [ ] Optional 32px PNG favicon fallback for older browsers
