- **Stable names:** a sheet keeps the station-name positions chosen by the
  build while it is panned. Screen edges and controls crop the drawing;
  they do not trigger alternate positions or abbreviations. Place names
  have a fixed centre anchor. `qa/labels.mjs` compares label pixels at the
  same world positions before and after pans on all four sheets.
- **A picked route looks right:** `qa/pickcheck.mjs` picks every bus and
  rail route on every sheet and counts gaps in the picked line, stubs under
  a stub's length beside the rest of the line (a route drawn whole as one
  short part is listed as small, not counted), self-overlap, turns sharper than a set angle over a
  short run, station names over the picked line, and a pick link that does
  not frame the whole route. Each fault count is 0, or each remaining case
  is explained in #117. The browser report also records cropped names as
  information; cropping at screen edges and controls is expected while
  panning a fixed drawing.
- **Speed:** a usable map in under 2 seconds on a mid-range phone over
  typical 4G (170 ms latency, 9 Mbps, a 4x slower CPU), with slow 4G (150 ms,
  1.6 Mbps) as a stretch. Measured 2026-11-05 on a 390 px phone: line-end
  signs on screen at 1.5 s and rail at 1.7 s, settled at 2.4 s; on slow 4G,
  rail at 5.5 s. The opening view downloads about 760 KB, which alone takes
  nearly 4 s at 1.6 Mbps. Load data for interactions (trips, stop names) only
  when needed. Pause live updates when the tab is hidden. How:
  - The page loads only `meta.json` (a few KB: bounds, rail lines, counts)
    before creating the map. The key is built from it.
  - Map layers are added as soon as the style is parsed, not on the map's
    `load` event, which waits for every basemap tile.
  - GeoJSON is passed to MapLibre by URL, so it downloads and parses in the
    map's worker, off the main thread.
  - Bus stops (the largest file) load only when the map first reaches zoom
    14, and are drawn from 15. The shared-street labels (`busnames`) are
    built but have not been loaded by the page since 2026-11-06.
  - `directory.json` (every route's ends, hours and stations) loads after
    the first draw, since it's only needed once something is tapped.
  - The schedule summary loads after the map first draws, and a route's
    timetable only when its panel opens. Live feeds are fetched only while
    Live is on (or a stop panel is open) and the tab is visible.
  - The sheets page (the front page) loads only the sheet it opens on. The
    two next to it follow as soon as that view is drawn (the map's worker
    reads them, off the main thread), and the rest one at a time, nearest
    first, once a step either way from that view is ready (below), or 10
    seconds after the reader first touches the page or that view has been
    drawn for 5 seconds; a zoom asks for its sheet straight away.
    Its HTML asks at once for the modules, `meta.json`, `sheets.json`, the
    opening sheet and the tile index. The glyphs the opening view letters
    with are fetched by a script at the top of its head and handed to the
    map (`addProtocol`), not preloaded: on an iPhone Safari appeared to fetch
    the preloaded glyphs again when the map asked, so they came last and the
    opening view waited for them. The glyphs are served as protobuf so
    Cloudflare compresses them (`public/_headers`). Measured 2026-11-12 on slow 4G (390 px phone, 4x
    CPU): drawn at 5.9 s, was 8.9 s; opening view settled at 6.5 s, was 12 s.
  - Once a sheets view is at rest (from the opening on), the page loads the neighbouring sheets' tiles for that view, and the
    tiles of each whole zoom between them, into MapLibre's cache (nearest
    zoom first, again after each move), so the first step to a sheet draws
    at once instead of showing bare ground. Every zoom at once was about
    twice the work, all of it handled on the phone's main thread.
  - No step goes to a sheet before its drawing and those tiles are in. A
    tap on + or −, or a double tap, waits for them with a "Loading…" line
    at the top of the screen, then steps; a pinch or a scroll stops at the
    edge of the sheet shown (in, short of the next whole zoom; out, at the
    sheet's own zoom), shows the same line, and steps on once they are in.
    While a step waits, its own tiles are the only ones asked for. After 8
    seconds (a dropped connection) the step goes ahead anyway, and on that
    sheet no step waits again. Measured on a 9 Mbps connection (local copy,
    412 px phone): a step 0.3 s after the opening waited 1.2 to 1.5 s and
    drew no blank frame, where the page before drew 9 or 10 blank frames.
    Those tiles start loading at the opening, not at the first touch, so
    the next sheet is finished as soon as on the page before.
  - MapLibre builds a GL program for each kind of layer and each mix of
    paint values that are fixed for the layer or vary by feature, and
    building them holds up the first drawing. Every line, circle and symbol
    layer gives its colour, width and opacity per feature, with the same
    values, so the opening needs 10 programs, not 17 (`style.js`, SAME).
  - MapLibre's stylesheet doesn't hold up the first paint: the page uses
    none of its controls, and the picture covers the map until it is drawn.
  - Each sheet's route lines (a route's whole path, drawn only for a picked bus route) are a
    file of their own, `sheet-N-routes.geojson`, asked for at the first pick, or at the opening when
    the address picks a bus route (#193). They were about 40% of every sheet's bytes: the opening
    sheet went from about 92 to 51 KB sent, sheet 4 from about 1.09 MB to 0.68 MB. The offline copy
    still keeps them, so a pick works with no signal.
  - While it loads, the sheets page shows a picture of the view it opens on,
    with a "Loading…" line over it, and fades to the map once the map has
    drawn that view (or at once, if a button is pressed first). The pictures
    (`public/poster/`, one per theme for a phone and for a wider screen, about
    60 to 150 KB each) are taken by `scripts/poster.mjs` at the end of every
    build, from the site just built (`scripts/poster-build.mjs`), so they go
    live with the drawing they show. The hourly check alerts when the basemap
    has a new tile build; `npm run build:sheets` then takes new pictures. A fingerprint of the opening drawing
    and its rendering code is captured with the pictures, along with the
    basemap tile version. The picture stays
    hidden unless its fingerprint matches the current `sheets.json`; a stale
    picture cannot jump to a different drawing. The page centres the picture as the map is centred, and shifts it as the
    map's bounds shift the view on a very wide screen. A link to another view,
    or an address forcing a theme, gets the line on plain ground instead.
  - MapLibre and the Overpass font are served from the site itself: no extra
    connections to a CDN or Google before the map can start.
  - Symbols are drawn on canvases kept in memory, not on the GPU
    (`willReadFrequently`), because each is read back as pixels for the map
    and the key, and a read off a GPU canvas waits for the GPU. That wait
    was over half the page's opening main-thread time (#105).
- **Offline:** after the first visit, a service worker keeps the page, the
  map data, and the schedule, so the full map, other times, and scheduled
  departures work with no signal (underground at Union Station, say). Live
  says it's offline. Basemap tiles already seen are kept up to a size cap.
  This is dependable only once the site is on the Home Screen, where
  Safari's seven-day deletion of a site's storage does not apply (see
  ["Installed on a phone"](Installed-on-a-phone)).
  The sheets page has this from v1.0 (`public/sw.js`, #14): its page,
  scripts, styles, font, glyphs, route directory and the four sheets' data go
  to the network first. A failure or 2.5-second stall uses a saved copy;
  a slow successful response still refreshes it for the next visit. A new deploy
  reaches everyone online on their next load and nobody is held on an old
  version (a cache-first copy with versioned names would need a build step to
  name every file, and would show the old version once after each deploy).
  Basemap tiles are cache-first, since their addresses name the tile build,
  up to 3000 tiles, oldest dropped first. The worker is registered only after
  the opening view is drawn and the reader has it (the first touch, or 5
  seconds), so it never slows the first load; the files that
  load fetched are handed to it then. Navigation preload keeps it from
  delaying later loads. The Live relay and other pages are never touched.
- **Accessibility:** WCAG AA contrast for text, visible keyboard focus, every
  action reachable by keyboard, motion reduced when the user prefers it, and
  nothing identified by color alone. On the sheets page (#14) a screen reader
  hears it all: the map's canvas is labelled and Tab moves on from it; the
  − / + buttons are named, and the dots between them say "Sheet 2 of 4";
  each route button on the card is "Route 15" or "W Line", pressed or not,
  and each stop letter is "Stop A" before its routes. The card is a region
  with a heading, next after the map, and a polite live region says what
  changed: the card's title and how many routes it offers when it opens, the
  sheet on a step, "Route 15 shown, the rest faded" or "Cleared". A × in the
  card's corner (or Esc) closes it as a tap on empty ground does, and
  returns focus to the map. The card's quieter text (`--note`) and a route
  button's ring (`--rim`) meet AA (4.5:1 and 3:1) in both themes; a line's
  label on the card takes whichever of near-black and white reads better on
  its colour. Nobody can tap a chosen spot on the canvas without seeing it,
  so next after the map a button, "List what's in view", lists what the
  sheet draws on screen (#135): its stations and stops, each opening its own
  card, and its rail lines and bus routes, each picked as on a card. It is
  out of sight until a keyboard reaches it, like a skip link, so the map
  shows no extra control; the canvas's label names it, and closing a card
  opened from it returns focus to it. `qa/a11y.mjs` checks the tree,
  axe-core, the live region and that keyboard path in headless Chromium; a
  real VoiceOver pass on a phone is a person's check.
- **Resilience:** if the live feed fails, the map still works and says live
  data is unavailable. If ArcGIS is down, the site uses the last built
  snapshot.

---

This page is the "Quality floor" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#quality-floor).
