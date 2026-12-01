# Analytics and account information checklist

Board retrieval guide. Prefer **exported reports and screenshots** over granting standing agent access. Do not invent traffic, ranking, or booking numbers.

Known from docs (not yet independently re-verified in live UIs for this task):

- Site: `https://www.swipexthefee.com` (apex 301 → www)
- GA4 measurement ID: `G-LDMKLF3QVM`
- Events in code: `booking_click`, `cta_click`, `calculator_use`
- Calendly: `https://calendly.com/vicbarrios24/30min`
- Netlify publishes `site/`

---

## 1. Google Analytics 4

### Reports / screenshots to capture

| Item | Where (GA4 UI) | Why |
|---|---|---|
| Property + measurement ID confirmation | Admin → Property settings / Data streams | Confirm `G-LDMKLF3QVM` and www stream URL |
| Realtime (with a self-visit) | Reports → Realtime | Confirm tag fires on production |
| Events last 28 days | Reports → Engagement → Events | Counts for `page_view`, `booking_click`, `cta_click`, `calculator_use` |
| Key events / conversions | Admin → Data display → Events (or Key events) | Whether `booking_click` is marked as a key event |
| Traffic acquisition | Reports → Acquisition → Traffic acquisition | Channel mix baseline |
| Landing pages / pages | Engagement → Pages and screens | Homepage vs legal pages |
| Tech overview | Tech → Tech details | Device/browser sanity |

### Board steps (concise)

1. Open the GA4 property that owns `G-LDMKLF3QVM`.
2. Visit `https://www.swipexthefee.com` in a normal browser; confirm yourself in Realtime.
3. Screenshot Events for the last 28 days (or “All time” if volume is tiny).
4. Screenshot whether `booking_click` is a key event. If hits exist and it is not marked, note that for a later approved settings change.
5. Export or screenshot Traffic acquisition and Pages for the same range.
6. Do **not** change production tracking settings in this readiness pass unless the board explicitly approves.

---

## 2. Google Search Console

### Reports / screenshots to capture

| Item | Where | Why |
|---|---|---|
| Property type | Settings / property picker | Domain vs URL-prefix (`www`) |
| Sitemap status | Sitemaps | `sitemap.xml` submitted / processed / discovered URLs |
| Page indexing | Indexing → Pages | Indexed vs not indexed / reasons |
| URL inspection | Homepage + privacy + terms | Indexed, canonical, crawl |
| Performance | Performance → Search results | Queries, pages, countries, devices (28 days) |
| Enhancements / experience (if shown) | As available | HTTPS / CWV hints only |

### Board steps

1. Open the Search Console property for swipexthefee.com / www.
2. Screenshot Sitemaps and Pages (indexing summary).
3. Run URL Inspection on `https://www.swipexthefee.com/` and save the result.
4. Export Performance (queries + pages) for the last 28 days, or screenshot if export is inconvenient.
5. Note any coverage errors that block indexing.

---

## 3. Calendly

### Settings / screenshots to capture

| Item | Why |
|---|---|
| Event name, duration, location/type for the 30-min review | Confirm public offer matches site |
| Invitee questions (list exact questions) | Qualification quality |
| Confirmation page / redirect URL after booking | Needed for completed-booking tracking |
| Reminder / follow-up email settings (high level) | Show-rate context |
| Last 28–90 days: booked events count (no PII) | Baseline lagging KPI |
| Whether workflows/webhooks or GA integration exist | Tracking options |

### Board steps

1. Open event `vicbarrios24/30min` (or the live equivalent).
2. Screenshot invitee questions and confirmation/redirect settings.
3. Export or tally booked events for a clear date range **without** pasting personal invitee data into the repo.
4. Optionally complete one **test** booking on a phone to verify the question flow (cancel after).

---

## 4. Netlify

### Settings / screenshots to capture

| Item | Why |
|---|---|
| Site name, production URL, publish directory (`site/`) | Confirm deploy target |
| Last production deploy status + time | Continuity |
| Domain management: www primary, HTTPS, apex redirect | Matches `netlify.toml` / live behavior |
| Build command / env (no secrets in screenshots) | Build integrity |
| Form/analytics add-ons (if any) | Avoid duplicate tracking |

### Board steps

1. Open the SwipeX Netlify site.
2. Screenshot Domain management and the latest production deploy.
3. Confirm publish directory is `site/` and build matches `npm run build` (or documented command).
4. Redact tokens/env values if visible.

---

## 5. Completed bookings vs booking clicks (summary for board)

Today the site correctly treats **`booking_click`** as the launch conversion proxy (outbound click to Calendly). A **confirmed booking** needs a separate signal.

Preferred path (aligned with `PROJECT.md`):

1. Enable Calendly **redirect to a thank-you URL** after scheduling (e.g. future `/thanks.html`, `noindex`).
2. Fire **`generate_lead`** (or equivalent) only on that page / confirmed completion.
3. Promote the completion event to the GA4 key event; stop double-counting clicks as the sole success metric.

Engineering will document options and trade-offs in the technical baseline task (redirect page vs webhook / Measurement Protocol). **No production tracking change until board approval.**

---

## 6. Hand-off package checklist

Collect into one folder or message for Dan (CEO):

- [ ] GA4: Realtime proof + Events + key-event status + acquisition + pages
- [ ] GSC: property type + sitemaps + indexing + homepage inspection + performance export
- [ ] Calendly: questions + redirect settings + anonymized booking counts
- [ ] Netlify: domains + last deploy + publish dir
- [ ] Note date range and who captured each item

Until this package arrives, treat indexing, key events, and traffic as **unverified**.
