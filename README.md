# Fareharbor

**What it is.** A browser-only prototype and written map of the FareHarbor operator platform (booking software for tour, activity and rental businesses), built as plain ES modules and CSS with no dependencies. **What it does.** 29 working sections (bookings, calendar, check-in, items, pricing, payments, reports, and more) run against one in-memory demo database of 41 tables, with four documents explaining the platform. **Status: finished snapshot / reference prototype.** It runs without a server-side backend, and nothing is saved between page loads.

## Where it fits

Standalone. The repo does not mention Ghost, NODE, GCR or CyberCheck. It reads as a study or a template of a booking-operator back office (the operator in the demo is fictional; `docs/` describes FareHarbor the platform). The A NEXT GENT stack has booking and availability ideas of its own; whether this prototype was meant to feed them is not stated here. The repo `Peek-pro` is the same kind of thing for a different vendor.

## How it works

1. `index.html` loads three stylesheets (`styles/tokens.css`, `base.css`, `components.css`) and `app/main.js`.
2. `app/main.js` is the composition root. Its `MODULES` array lists the 29 sections; a registry (`app/core/registry.js`) derives the sidebar, routes, global search and command palette from them. Removing a section means removing one import.
3. `app/data/schema.js` declares 41 tables once (types and relations). `app/data/seed.js` generates a deterministic dataset from a fixed seed (about 52,000 rows, per the README, which I did not count). `app/data/db.js` provides `query`, `get`, `rel`, `children`, `groupBy` and writes that append to an audit log. `app/data/domain.js` holds business rules (pricing, capacity, refunds, manifests, metrics).
4. `app/core/router.js` is a hash router (every filter and tab is in the URL, e.g. `#/bookings`, `#/storefront`). `app/core/store.js` is a small reactive store; only theme and sidebar preferences are saved to `localStorage`.
5. Each file in `app/modules/` registers a section. The Guest Storefront and New Booking sections create real booking rows; the calendar changes availability counts; reports recompute from the rows.
6. Booking data changes live in memory only; reload to reset. `Settings > Data & retention > Regenerate demo data` makes a new dataset.

## What's inside

| Path | Contents |
|---|---|
| `index.html` | entry page |
| `styles/` | `tokens.css` (design tokens), `base.css` (shell and layout), `components.css` |
| `app/main.js` | composition root, module list, boot, keyboard shortcuts |
| `app/core/` | `dom.js` (hyperscript `h()`), `store.js`, `router.js`, `registry.js`, `format.js`, `download.js`, and `ui/` (`shell`, `kit`, `table` (sort, filter, page, bulk, CSV), `overlay`, `chart` (SVG, no library)) |
| `app/data/` | `schema.js`, `seed.js`, `db.js`, `domain.js` |
| `app/modules/` | one file per section: home, today, tasks; bookings, calendar, checkin, resources; items, pricing, customfields, waivers; contacts, messaging, giftcards, memberships; payments, payouts; distribution, widgets, marketplaces; reports; users, settings, integrations, activity; datamodel, guide; book, storefront; plus `_shared.js` |
| `docs/` | `PLATFORM-MAP.md` (scope, UX), `UX-FLOWS.md` (six journeys), `DATA-MODEL.md` (generated from the schema; I regenerated it and it matches), `MODULE-GUIDE.md` (how to add a section) |
| `dist/prototype.html` | the whole app packed into one HTML file (about 590 KB, built by `tools/bundle.mjs`) |
| `tools/` | `bundle.mjs` (single-file build), `gen-docs.mjs` (schema to markdown) |

Size: about 9,400 lines of JavaScript under `app/`, 2,000 lines of docs.

## Run / deploy

```bash
python3 -m http.server 8000      # any static server; file:// does not work for ES modules
# open http://localhost:8000
node tools/bundle.mjs > dist/prototype.html     # rebuild the single-file version
node tools/gen-docs.mjs > docs/DATA-MODEL.md    # regenerate the schema doc
```
Keyboard: `Ctrl/Cmd+K` command palette, `/` search, `B` new booking, `T` theme, `\` sidebar, `G` then `H B C I R T` to jump. No ports, env vars, Docker or CI. There are no tests.

## Last month

No commits since 2026-11-07. The repo has four commits, all by one author on 2026-08-30 (scaffold, all 29 sections, the platform map and generated docs, and a fix so exports work when the page cannot start its own download). A second branch `claude/repo-code-analysis-y4n1k7` exists with a later README; I did not diff it.

## Gaps and risks

- Prototype only: no real backend, no persistence, no real payments or messaging; the Integrations and Widgets sections show example endpoint URLs and embed snippets pointing at fareharbor.com, nothing is called.
- Text and structure follow a third-party commercial product (FareHarbor); the repo says the demo company and guests are invented.
- No committed secrets found.
