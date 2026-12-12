- **Stable names:** a sheet keeps the station-name positions chosen by the
  build while it is panned. Screen edges and controls crop the drawing;
  they do not trigger alternate positions or abbreviations. Place names
  have a fixed centre anchor. `qa/labels.mjs` compares label pixels at the
  same world positions before and after pans on every sheet.
- **A picked route looks right:** `qa/pickcheck.mjs` picks every bus and
  rail route on every sheet and counts gaps in the picked line, stubs under
  a stub's length beside the rest of the line (a route drawn whole as one
  short part is listed as small, not counted), self-overlap, turns sharper than a set angle over a
  short run, station names over the picked line, and a pick link that does
  not frame the whole route. Each fault count is 0, or each remaining case
  is explained in #117. The browser report also records cropped names as
  information; cropping at screen edges and controls is expected while
  panning a fixed drawing.
- **Smooth in use:** once the map is up, it never makes a rider wait
  (Principle 2). The benchmark is the departures map Chris uses: each bus
  there is a page element that slides with the map, so a pan runs none of its
  code. This map must feel at least as smooth.
  - Nothing we run is tied to the camera while it moves. Live and Go draw
    every vehicle they know about in the map's own layers, off screen too, so
    panning onto a bus finds it already there. Choosing what to draw from the
    view and redrawing after each pan is not allowed. Anything that depends
    on zoom (a marker's size, which marker) is a style expression, not code
    run on `move`.
  - A Live or Go refresh (every 5 s) costs under one frame (16 ms) of
    main-thread time with the CPU slowed 4x, and one timer drives both, so
    the map redraws once per update.
  - During a pan or zoom no task of ours runs over 50 ms (the browser's own
    "long task"); once it stops, the settling work stays under one frame.
  - Entering a mode settles in one camera move.
  - The buses keep moving while the map is panned or zoomed (Chris,
    2026-12-12: "I think the buses should move while you're panning, if
    that's possible, to do well"). Each feed update lands at once, in the
    middle of a gesture too; nothing waits for the map to stop. A vehicle on
    or near the screen glides to its newly reported position over about a
    second, along a straight line between two reports. It never runs ahead of
    what RTD reported (Principle 1). Off-screen vehicles jump, and so does
    every vehicle when the rider prefers reduced motion. The glide must not
    redraw every vehicle on every frame (Classic did, with `setData`): it
    updates only the moving vehicles near the view (MapLibre's
    `updateData`), or moves them on the GPU. It holds the budgets above. If
    it can't on the slowed CPU, vehicles jump instead, and updates still
    land mid-pan.
  - Measured by the interaction check (#471): phone size, CPU slowed 4x, the
    Mac's GPU; scripted pans and zooms in Network, Live and Go downtown, a
    minute of refreshes, and entering Go. It reports long tasks, dropped
    frames, each refresh's cost, and whether vehicles moved during a pan. A change to Live, Go, panning, zooming or
    the modes runs it before merging; a result over budget fails.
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
  - The sheets are cut into vector tiles when the site is published
    (`scripts/tiles.mjs`, `public/tiles/sheet-N/`), by the same library and
    options MapLibre used to cut their GeoJSON on the phone, so the drawing
    is the same to the pixel and the phone only reads tiles: no sheet's
    whole file is downloaded, parsed and indexed (sheet 4's was 4.85 MB).
    Each sheet has tiles only at the zoom it is drawn from. A list in a
    feature (a label's offset) can't go in a tile, so it goes in as its
    text and the style looks it up in `sheets.json` (`lists`). An address
    naming a route checks it against the routes `sheets.json` lists.
    Every tile, the sheets' and the ground's, comes from the site itself and
    is fetched by the page (`addProtocol`), so the service worker sees it.
    After integer tile rounding, the build omits consecutive equal vertices
    from bus and rail strokes and picked route lines (#193), just as
    MapLibre's line parser does. Solid rail paths also omit exactly collinear
    interior points that continue in the same direction: endpoints, bends,
    reversals and separate parts stay put, with no tolerance or precision
    change. Bus paths retain their collinear points because they carry dashes
    and along-line symbols. All properties, features and separate label paths
    are retained. Rail and bus collision reservations, shields and plane
    symbols are included in the before/after pixel checks.
    Its HTML asks at once for the modules, `meta.json` and `sheets.json`,
    and a script in its head fetches the opening view's tiles, which the
    poster names (`data-early`), before the map is made. The glyphs the opening view letters
    with are fetched by a script at the top of its head and handed to the
    map (`addProtocol`), not preloaded: on an iPhone Safari appeared to fetch
    the preloaded glyphs again when the map asked, so they came last and the
    opening view waited for them. The glyphs are served as protobuf so
    Cloudflare compresses them (`public/_headers`). Measured 2026-11-12 on slow 4G (390 px phone, 4x
    CPU): drawn at 5.9 s, was 8.9 s; opening view settled at 6.5 s, was 12 s.
  - The opening requests only the visible drawing's tiles, except a whole-district
    opening also prepares its first local drawing for lettering coverage during
    a fast cold zoom. Opening preload
    responses are shared by all their sources, with a separate transferable
    buffer for each consumer. The page stages nearby drawings' tiles in
    MapLibre while the camera moves, as soon as their tile zooms can cover
    the view. The first-visit offline handoff reads tiles only from the HTTP
    cache; an absent entry waits for a later controlled request.
    At a drawing boundary, the outgoing lines and labels stay together until
    the incoming transit and streets cover the viewport. Only one drawing
    contributes transit, streets and label placement in a frame. If a fast move outgrows the
    previous drawing's coverage, the page can use a coarser covering drawing
    while the preferred tiles arrive. Pinch and scroll leave the camera at
    their resulting zoom. The plus and minus buttons ease by one level, up to
    the camera limits. A separate button fits the whole district.
  - MapLibre builds a GL program for each kind of layer and each mix of
    paint values that are fixed for the layer or vary by feature, and
    building them holds up the first drawing. Every line, circle and symbol
    layer gives its colour, width and opacity per feature, with the same
    values, so the opening needs 10 programs, not 17 (`style.js`, SAME).
  - MapLibre's stylesheet doesn't hold up the first paint: the page uses
    none of its controls, and the placeholder covers the map until it is drawn.
  - The Overpass font swaps in when it arrives; until then "Loading…" is in
    the phone's own font, not hidden.
  - Each sheet's route lines (a route's whole path, drawn only for a picked bus route) are tiles
    of their own, `routes-N`, whose layers show from the first pick, or at the opening when the
    address picks a bus route (#193). They were about 40% of every sheet's bytes.
  - While it loads, the sheets page shows RTD's rail lines on the map's
    ground, each in its own colour (as the map draws it in that theme) and
    where the map will draw it on the opening view, with the "Loading…"
    line at the top. The whole network is visible at first paint. Its ink
    builds once from the hub, each run timed by its distance from the hub,
    and settles into a finished drawing before MapLibre starts (#261). The
    finished lines and loading label hold until the map has drawn that view
    (or the rider moves off it); then the sketch fades and the map lands on
    the same lines. With reduced motion the lines are whole and still from
    first paint and the sketch clears immediately when the map is ready.
    The sketch is part of the page (an inline SVG of
    about 14 KB, 4 KB compressed), so it is on screen with the first
    bytes and asks for nothing: the map's downloads have the whole
    connection from the start (#222). `scripts/sketch.mjs` writes it from
    the built rail lines, the opening view and the map's colour rule
    (`railInk`), as part of the build's picture step; the publish check
    fails if it is not of the built lines. A link to another view gets the
    line on plain ground. The build no longer takes loading pictures of
    the opening view (the page stopped asking for them in #249; stopped
    writing them in #250): `scripts/poster.mjs` still records the opening
    view and its tile zooms (`data-view`, `data-early`), the drawing
    programs, and the drawing and ground fingerprints the publish check reads.
  - MapLibre and the Overpass font are served from the site itself: no extra
    connections to a CDN or Google before the map can start.
  - Symbols are drawn on canvases kept in memory, not on the GPU
    (`willReadFrequently`), because each is read back as pixels for the map
    and the key, and a read off a GPU canvas waits for the GPU. That wait
    was over half the page's opening main-thread time (#105).
- **Offline:** after the first visit, a service worker keeps the page, the
  map data, and the schedule, so the full map, other times, and scheduled
  departures work with no signal (underground at Union Station, say). Live
  says it's offline. Tiles already seen are kept up to a size cap.
  This is dependable only once the site is on the Home Screen, where
  Safari's seven-day deletion of a site's storage does not apply (see
  ["Installed on a phone"](Installed-on-a-phone)).
  The sheets page has this from v1.0 (`public/sw.js`, #14): its page,
  scripts, styles, font, glyphs, route directory and tiles go
  to the network first. A failure or 2.5-second stall uses a saved copy;
  a slow successful response still refreshes it for the next visit. A new deploy
  reaches everyone online on their next load and nobody is held on an old
  version (a cache-first copy with versioned names would need a build step to
  name every file, and would show the old version once after each deploy).
  Tiles (each sheet's, its route lines' and the ground's) are kept up to
  3000, oldest dropped first: offline, the map draws the places already
  looked at, and at rest the page loads the neighbouring sheets' tiles for
  that view, so each place looked at is kept at every sheet near it. Until
  2026-11-25 every sheet's whole drawing was kept, so the drawing worked
  anywhere offline over bare ground; now the drawing and the ground go
  together. The worker is registered only after
  the opening view is drawn and the reader has it (the first touch, or 5
  seconds), so it never slows the first load; the files that
  load fetched are handed to it then, and those each later rest fetches
  until it takes over. Navigation preload keeps it from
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
