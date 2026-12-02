# Swipex — Payment Processing Lead Gen

Lightweight lead-generation landing page for business owners who want to reduce credit-card processing costs.

**Stack:** Semantic HTML5 · SCSS · Vanilla JavaScript · `sass` (compile only)

## Requirements

- Node.js 18+ (for SCSS compilation)
- A static file server for local preview (optional)

## Installation

```bash
npm install
```

## Development

Watch SCSS and recompile on change:

```bash
npm run dev
```

Serve the site root with any static server, for example:

```bash
npx serve .
```

Then open the printed local URL.

## Production build

Compile compressed CSS and copy the public files into `site/`:

```bash
npm run build
```

Netlify publishes `site/`, not the repo root. That folder has `index.html`, `privacy.html`, `terms.html`, `404.html`, `robots.txt`, `sitemap.xml`, `css/styles.css`, `js/main.js`, and the logo and favicon files the pages request. It does not include `PROJECT.md`, `scss/`, or `assets/images/swipex-logo-source.jpg`.

`netlify.toml` sends `swipexthefee.com` to `https://www.swipexthefee.com`. In the Netlify UI, set the primary domain to `www` and turn on Force HTTPS. Do not point public DNS at the site until the launch checks pass.

## File structure

```
/
├── index.html
├── privacy.html
├── terms.html
├── 404.html
├── robots.txt
├── sitemap.xml
├── netlify.toml
├── package.json
├── README.md
├── PROJECT.md
├── GROWTH.md
├── BILLING.md
├── .gitignore
├── assets/
│   ├── images/
│   ├── icons/
│   └── video/
├── css/
│   └── styles.css      ← compiled output
├── js/
│   └── main.js
└── scss/
    ├── _variables.scss
    ├── _reset.scss
    ├── _base.scss
    ├── _layout.scss
    ├── _components.scss
    ├── _utilities.scss
    └── styles.scss
```

## SCSS compilation

The official [`sass`](https://www.npmjs.com/package/sass) package compiles `scss/styles.scss` → `css/styles.css`.

- `npm run dev` — expanded CSS + watch
- `npm run build` — compressed CSS, no source map

No bundler. The browser receives HTML, CSS, and a small vanilla JS file.

## Theme variables

Edit `scss/_variables.scss` to change brand colors, typography, spacing, radii, and shadows. Then run `npm run build` (or keep `npm run dev` running).

## Project documentation

`PROJECT.md` is the living source of truth for business context, messaging, conversion goals, technical decisions, and open questions. Read it before meaningful changes, and update it when those changes affect permanent project decisions.

`IMPLEMENTATION.md` is the versioned launch checklist and post-launch status record (not gitignored). Keep historical phase checkboxes; update Current Status when permanent launch facts change.

`AGENTS.md` is the shared operating policy for humans and AI agents (stack, claims, analytics, workflow). Follow it with `PROJECT.md`.

`GROWTH.md` is the dated expansion sequence for later pages, guides, local profiles, and lead generation. It does not override `PROJECT.md` and does not change the live site by itself.

Coordination docs: `EXECUTION_BACKLOG.md` (prioritized execution) and `PHASE1_DELIVERABLES.md` (Phase 1 draft/planning package index). Use these before commissioning new research or assessments.

`BILLING.md` records local launch billing notes. It stays gitignored and is not part of the published site.
