# Fareharbor

A browser-only prototype and written map of the FareHarbor tour and activity booking platform, filled with invented data.

## What it is

An attempt to reproduce how a FareHarbor-style operator back office is organised: bookings, calendar, check-in and manifests, items and pricing, waivers, contacts, gift cards, memberships, payments and payouts, distribution channels, reports, users, settings and integrations. Everything runs against a fake in-memory database for an invented operator ("Harbor Line Adventures"). It is not the real FareHarbor product and does not connect to it or to any real business.

![Home screen](docs/screenshot.png)

## How it works

- `index.html` loads `styles/` (tokens, base, components) and one ES module, `app/main.js`. The `MODULES` array in `app/main.js` is the only place that lists sections.
- `app/core/`: `dom.js`, `store.js`, `router.js` (hash routes), `registry.js` (sidebar, routes, search and command palette are derived from it), `format.js`, `download.js`, and `ui/` (shell, kit, table, overlay, chart).
- `app/data/`: `schema.js` (table definitions), `seed.js` (deterministic generator), `db.js` (in-memory query/write layer; its header notes the arrays could later be swapped for `fetch()`), `domain.js` (pricing, capacity, refund rules).
- `app/modules/`: one file per section (29 section files plus `_shared.js`), for example `bookings.js`, `calendar.js`, `checkin.js`, `payouts.js`, `waivers.js`, `widgets.js`, `integrations.js`, `storefront.js`.
- `docs/`: `PLATFORM-MAP.md`, `UX-FLOWS.md`, `MODULE-GUIDE.md`, and `DATA-MODEL.md` (generated from the schema by `tools/gen-docs.mjs`).
- `tools/bundle.mjs` packs the app into the single file `dist/prototype.html`.
- No network calls are made by the app; `fareharbor.com` URLs appear only as example embed snippets shown on screen.

## Run it

No install, no environment variables, no backend. ES modules need an origin, so use a static server rather than `file://`:

```bash
python3 -m http.server 8000   # then open http://localhost:8000/index.html
```

Or open the bundled `dist/prototype.html` directly. To rebuild it or the schema doc:

```bash
node tools/bundle.mjs > dist/prototype.html
node tools/gen-docs.mjs > docs/DATA-MODEL.md
```

Changes made in the browser live in memory and reset on reload.

## Status

Stalled: a finished-looking reference prototype from August 2026, with no connection to the live platform.

## Where it fits

```mermaid
flowchart LR
    user([Browser]) --> app["index.html<br/>app/main.js"]
    app --> mods["app/modules/*<br/>29 sections"]
    mods --> db["app/data/db.js<br/>in-memory fake data"]
    db --> seed["seed.js + schema.js"]
    app -. "no network calls" .-x ext["fareharbor.com / any API"]
```

## Related repos

- Booqable: sibling prototype of a rental back office, same style and period, with its own Postgres API.
- GCR-CYBERCHECK-: its sales page compares the CyberCheck platform against FareHarbor.
- user-owned-environment-briefing: names Fareharbor as a possible destination adapter (inventory and booking); nothing here implements one.
- No code is shared with the GCR/CyberCheck repos.
