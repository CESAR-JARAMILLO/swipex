# Completed-booking tracking options

**Status:** Recommendation only. No production implementation.  
**Constraint:** `PROJECT.md` keeps `booking_click` as the launch key event for outbound Calendly clicks. `generate_lead` may fire **only** after a thank-you URL or confirmed scheduler completion — never on the same click as `booking_click`. Prefer the current static HTML/SCSS/JS + Netlify stack; no frameworks, Tag Manager, or paid add-ons without board approval.

Today the site can measure **intent** (`booking_click`). It cannot distinguish **confirmed bookings**, no-shows, or abandoned Calendly flows.

---

## Option A — Calendly redirect / thank-you page (recommended first step)

**How it works:** In Calendly event settings, set “Redirect to an external site” after a successful booking to a first-party URL such as `https://www.swipexthefee.com/thanks.html` (name TBD). That page loads the existing GA4 tag (`G-LDMKLF3QVM`) and fires `generate_lead` once on load (guard against refresh double-counts with `sessionStorage` or a short-lived query param). Mark `generate_lead` as the GA4 key event when it is live; keep `booking_click` as a funnel diagnostic, not a second key event for the same conversion.

**Fits stack:** Yes — one new static HTML page, tiny JS, sitemap/canonical rules when added, Privacy copy update if the page stores nothing beyond GA4.

**Effort:** Low (½–1 day including QA).  
**Cost:** $0 beyond existing GA4/Calendly.  
**Privacy:** Still no PII in event params (PROJECT.md rule). Booking PII stays on Calendly. Thank-you page should not echo name/email in the URL.

**Trade-offs:**
- Counts only bookings that complete the redirect path (Calendly plan/feature must support redirect).
- Users who close the tab before redirect, or book from a Calendly link shared off-site without redirect configured, are missed or need a separate rule.
- Does not prove show-up — only completed scheduling.

**Board approval needed before ship:** New public page, sitemap/canonical, Privacy wording if needed, GA4 key-event change, Calendly setting change.

---

## Option B — Calendly webhook → Netlify Function → GA4 Measurement Protocol

**How it works:** Subscribe to Calendly `invitee.created` (and optionally `invitee.canceled`). A small Netlify Function receives the webhook, verifies the signing secret, and sends a server-side GA4 Measurement Protocol event (`generate_lead`, with a client_id strategy decided up front). Optional: also log cancelations as a custom event for show-rate ops — not required for launch CRO.

**Fits stack:** Partially — still no frontend framework, but introduces a serverless function, secrets in Netlify, and webhook ops. Treat as architecture expansion; ask board before building.

**Effort:** Medium (1–3 days: function, secrets, idempotency, QA with Calendly test events).  
**Cost:** $0 on typical Netlify free/starter Function usage at current volume; Calendly webhook availability depends on Calendly plan.  
**Privacy:** Webhook payloads include invitee PII. Do **not** forward phone/email/name into GA4 params. Store nothing on disk unless the board approves a CRM later. Prefer dropping PII after emitting a non-identifying event.

**Trade-offs:**
- Most accurate “booking created” signal, including bookings that never hit a thank-you page.
- Harder client_id stitching to the original web session (attribution blur vs Option A).
- More moving parts (retries, signature verification, env secrets).
- Cancellation/reschedule handling must be designed so `generate_lead` is not double-counted.

---

## Option C — Calendly native Google Analytics / integrations

**How it works:** Use Calendly’s built-in analytics/integration settings (plan-dependent) to send conversion hits, or connect via Zapier/Make to a sheet/CRM and only later into GA4.

**Fits stack:** Mixed — may avoid custom code, but can introduce paid connectors or opaque tagging outside `PROJECT.md` event names.

**Effort:** Low–medium depending on plan.  
**Cost:** Possibly paid (Calendly tier or Zapier).  
**Privacy:** Third-party processing; review before enabling.

**Trade-offs:** Less control over event names (`generate_lead` vs vendor defaults), harder to keep one clean GA4 taxonomy, may conflict with “no Tag Manager / no extra pixels” until audited.

---

## Option D — Manual ops log (interim, non-GA4)

**How it works:** Until A or B ships, keep a simple private booking log (show/no-show, volume fit) as described in PROJECT.md first-30-days guidance. Do not fabricate GA4 completions.

**Effort:** Ongoing human time.  
**Cost:** $0.  
**Use:** Qualitative CRO; not a substitute for `generate_lead`.

---

## Recommendation

1. **Near term (after board approval):** Option **A** — thank-you redirect + single `generate_lead` on that page. Best match for PROJECT.md wording (“thank-you page or confirmed completion”), static stack, and cost.
2. **If redirect proves incomplete** (missed off-site bookings, plan limits, or need cancelation signals): add Option **B** with strict no-PII Measurement Protocol and board approval for a Netlify Function.
3. **Avoid** counting Calendly page views or embed interactions as leads. **Never** fire `generate_lead` from `booking_click`.
4. **Do not buy ads** until a test booking works and measurement is confirmed in the GA4 property (PROJECT.md).

### Suggested acceptance criteria for a future implementation task

- [ ] Completed test booking lands on first-party thank-you (or webhook path) and records **one** `generate_lead`.
- [ ] Refresh/back does not create unbounded duplicates.
- [ ] `booking_click` remains click-only; both events are not dual key events for the same conversion.
- [ ] No email/phone/statement data in event parameters.
- [ ] Privacy/Terms updated if the thank-you page or webhook retention changes disclosures.
- [ ] Sitemap/canonical/robots updated if a new indexable page is added (or `noindex` if the board wants thank-you unindexed).

### Blockers / client-board input

- Confirm Calendly plan supports external redirect and/or webhooks.
- Confirm whether thank-you should be indexed.
- Provide GA4 access or screenshots so key-event changes can be verified (not assumed).
- Decide owner of Calendly admin changes (client vs board).
