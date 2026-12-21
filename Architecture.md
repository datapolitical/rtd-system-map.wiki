**In short:** RTD data flows through one build into static sheets and tiles,
while one Live relay polls RTD and pushes changes to open pages.

```
hourly check (refresh/watch.mjs) ── RTD changed? ──> phone alert

build (npm run build:data,         Cloudflare Pages site
 on our machine, uploaded)         (npm run deploy checks and uploads it)
───────────────────────            ─────────────────────────────
RTD Experience item                /              static map app, service worker
 └─> web map ─> ArcGIS layers ─┐   /data/*        GeoJSON, frequency, lookups
RTD GTFS ──────────────────────┼─> /data/meta.json  source versions used
                               │   /data/schedule   summary for any time of week
                               │   /data/timetables/{route}  for panels
                               │   /live/stream   WebSocket to the Live relay
             checks pass? ─────┘                        │
                                   Live relay Worker (live/): one Durable Object
                                    polls RTD GTFS-realtime every 15 s while
                                    anyone is connected, pushes each change
```

- Static site with no backend beyond the Live relay.
  Live tiers are computed in the page from the schedule summary and the
  clock, so the server never does per-visitor work. The relay is one Durable
  Object that polls RTD while anyone has Live on and pushes to every page
  over WebSockets, so RTD sees at most a few dozen requests a minute however many
  people are watching, and the site's cost is a request per connection, not
  per poll (see "Live data").
- MapLibre GL JS for the map, plain ES modules, no framework. MapLibre
  rather than Leaflet because the basemap is vector tiles we restyle, shared
  track depends on `line-offset` (parallel lines a fixed pixel distance apart
  at every zoom), labels need collision handling, and WebGL keeps thousands
  of features smooth on phones. Version 6, which ships as ES modules (a main
  file and a worker, about 360 KB with brotli). Older versions are smaller
  but carry an unpatched attribution XSS (fixed in 6.4.1) and get no fixes.
  The page preloads the main module and starts the worker early. The build
  also writes the main module precompressed at brotli quality 11 (245 KB
  against the 306 KB Pages serves), and the Pages middleware returns that
  body to browsers that accept brotli: on Fast 4G the wait before the page's
  own code runs is this file's transfer, so its bytes are the lever (#587,
  docs/decisions/2026-12-15-fast4g-vendor-brotli.md).
- `npm run build:data` discovers, fetches, checks, and writes the data,
  plans the ground's place names and takes the loading pictures;
  `npm run build:sheets` redraws the sheets, plans the place names and takes
  the pictures from the data on disk; `npm run build`
  checks the built site; `npm run deploy` checks it and uploads it to
  Cloudflare Pages; `npm run
  dev` runs the site locally with `wrangler pages dev`, and `npm run
  dev:live` the relay beside it, which the site finds on its own.
- Updates are built by hand when the hourly check alerts (see ["Zero
  maintenance"](Zero-maintenance), Rule 2).
- Cloudflare Web Analytics is on for the Pages project, as Chris decided
  (#186). Cloudflare injects the beacon into every deployment, previews
  included, and counts visits without a cookie or a cross-site identifier;
  the map's pages carry no analytics code. Visits and load times are read in
  the Cloudflare dashboard under Web Analytics for `rtd-system-map`
  (`docs/upkeep.md`, "Visits").

The deployed page uses plain ES modules under `public/js/sheets/`:

- `main.js`: startup, sheet transitions, selection, theme, offline loading and framing.
- `style.js`: sheet scales, palettes, map sources and layers.
- `pick.js`, `say.js`: hit testing, route cards and screen-reader wording.
- `address.js`, `view.js`: share links and keeping picked places visible.
- `public/js/color.js` and `often.js`: shared colour and frequency helpers.

`scripts/build-data.mjs` still builds the shared transit data, then
`scripts/sheets.mjs` draws the sheets with `scripts/lib/sheets.mjs`.
Shared size and frequency modules remain inputs to that data build. The Live
relay and protocol are retained for the planned smooth-zoom features.

The Classic application is archived on `classic-archive`, rather than shipped
from `public/`. `qa/classic/js/` retains only the renderer dependencies needed
by unit tests and frozen-build recall. `qa/drawn/` reads those fixtures or an
old frozen build's original `public/js/` layout; it does not model the current
sheets. Its historical browser checks require an explicit archive target.

`qa/checks/` checks the deployed sheet map in light and dark: page health at
each scale, route selection, theme changes, reload, Escape and old-link
redirects. `qa/sheets.mjs` and `qa/a11y.mjs` retain the longer sheet and
accessibility checks. `npm test` runs unit tests without a server. Nightly
checks exercise sheet-map health; the branch workflow stays disabled until
explicitly enabled.

---

This page is the "Architecture" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#architecture).
