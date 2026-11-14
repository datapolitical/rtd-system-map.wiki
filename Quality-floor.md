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
    other three, about half its weight, follow one at a time once that view
    is drawn, nearest first, and a zoom asks for its sheet straight away.
    Its HTML asks at once for the modules, `meta.json`, `sheets.json`, the
    opening sheet, the tile index and the glyphs the opening view letters
    with; the glyphs are served as protobuf so Cloudflare compresses them
    (`public/_headers`). Measured 2026-11-12 on slow 4G (390 px phone, 4x
    CPU): drawn at 5.9 s, was 8.9 s; opening view settled at 6.5 s, was 12 s.
  - Once a sheets view is at rest, the page loads every other sheet's tiles
    for that view, and the tiles of each whole zoom between the sheets, into
    MapLibre's cache (nearest zoom first, again after each move), so the
    first step to a sheet draws at once instead of showing bare ground.
  - While it loads, the sheets page shows a picture of the view it opens on,
    with a "Loading…" line over it, and fades to the map once the map has
    drawn that view (or at once, if a button is pressed first). The pictures
    (`public/poster/`, one per theme for a phone and for a wider screen, about
    60 to 150 KB each) are taken from the live site by `scripts/poster.mjs`,
    after each change to how the sheets look and daily
    (`.github/workflows/poster.yml`), so they are the map the page then draws.
    The page centres the picture as the map is centred, and shifts it as the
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
- **Accessibility:** WCAG AA contrast for text, visible keyboard focus, every
  action reachable by keyboard, motion reduced when the user prefers it, and
  nothing identified by color alone.
- **Resilience:** if the live feed fails, the map still works and says live
  data is unavailable. If ArcGIS is down, the site uses the last built
  snapshot.

---

This page is the "Quality floor" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#quality-floor).
