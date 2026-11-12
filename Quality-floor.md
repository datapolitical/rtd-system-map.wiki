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
