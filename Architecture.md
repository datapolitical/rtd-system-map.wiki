```
refresh Worker (hourly cron) ── RTD changed? ──> Pages deploy hook
                                                      │
build (npm run build)              Cloudflare Pages site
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

- Static site with no backend beyond the Live relay and the refresh Worker.
  Live tiers are computed in the page from the schedule summary and the
  clock, so the server never does per-visitor work. The relay is one Durable
  Object that polls RTD while anyone has Live on and pushes to every page
  over WebSockets, so RTD sees at most four requests a minute however many
  people are watching, and the site's cost is a request per connection, not
  per poll (see "Live data").
- MapLibre GL JS for the map, plain ES modules, no framework. MapLibre
  rather than Leaflet because the basemap is vector tiles we restyle, shared
  track depends on `line-offset` (parallel lines a fixed pixel distance apart
  at every zoom), labels need collision handling, and WebGL keeps thousands
  of features smooth on phones. Version 6, which ships as ES modules (a main
  file and a worker, about 360 KB with brotli). Older versions are smaller
  but carry an unpatched attribution XSS (fixed in 6.4.1) and get no fixes.
  The page preloads the main module and starts the worker early.
- `npm run build` discovers, fetches, checks, and writes the data; `npm run
  dev` runs the site locally with `wrangler pages dev`, and `npm run
  dev:live` the relay beside it, which the site finds on its own.
- Updates are automatic (see ["Zero maintenance"](Zero-maintenance)).

The page is plain ES modules in `public/js/`, served as they are (no
bundler), one concern to a file, so a change to one concern is a change to
one file:

- `main.js`: startup only. Makes the map, its controls and framing (["Opening
  state"](Interface#opening-state), "Layout"), the theme switch, and wires the other modules to it.
- `network.js`: RTD's network as map layers: each line's colors in both
  themes (`railStyle`), lines and areas (`transitLines`), stations, signs,
  letters and names (`transitMarks`), their zooms, and the data sources.
- `symbols.js`: every picture the map draws on a canvas, by image id
  (stations, bullets, signs, vehicles, shields, icons), drawn on demand.
- `legend.js`: the key (["The key"](Interface#the-key)), drawn from the layers and `symbols.js`.
- `sizes.js`: rail widths, station mark sizes and the zooms marks change at.
  No DOM or MapLibre, so the build imports the same file
  (`scripts/lib/stationmarks.mjs`) rather than a copy kept in step by hand;
  it sits in `public/` because that is served with no copy step.
- `basemap.js`: our basemap's layers on OpenFreeMap tiles ("Basemap").
- `palette.js`, `color.js`: every color in both themes, and the rules that
  keep RTD's colors legible (["Dark mode"](Map-design#dark-mode), ["Rail line colors"](Map-design#rail-line-colors)).
- `shared.js`: bus tiers, frequency words and formatting both the map and
  the panels use.
- `highlight.js`: fading the rest of the network when a route is open.
- `select.js`, `panel.js`: what a tap opens, the panels' words, and the
  panel container (["One tap model"](Interface#one-tap-model)).
- `search.js`: the search box ("Search").
- `edgeletters.js`: a line's letter where it enters the screen.
- `evaluate.js`: style expressions worked out for one zoom, for the key.
- `live.js`, `realtime.js`, `age.js`, `track.js`: Live: the button and
  vehicles, the relay's protocol, the pill's words, and on-track checks.
- `tabbable.js`: Tab order for Safari.

Checks on the page live in `qa/checks/`: Playwright Test specs that open the
site in headless Chromium (an iPhone 14 profile, light and dark) and measure
what the map draws, one spec per "Done when" line of milestone 3 (`npm run
check`, against a running `npm run dev`). `npm test` stays pure Node for the
build's own modules. The specs are the record of what each step measured;
the detectors that look for faults nobody has named yet (a line that breaks,
marks that overlap, a letter missing) are the next thing to add there.

---

This page is the "Architecture" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#architecture).
