*RTD's changes flow through automatically*

**In short:** derive the network from RTD's data, rebuild and look before
publishing, and never let a bad update break the site.

When RTD edits its map or publishes a new schedule, nobody should have to
touch the code for routine changes: new or retired routes, a new rail line,
recolored lines, moved stops, new Park-n-Rides, a new runboard, or RTD
pointing its map at different services. The build draws them all from RTD's
data as it is. Since 2026-11-24 a person starts that build and looks at the
result before it goes live (Rule 2): a new map from RTD's data is where a
drawing fault first shows, and it is ours to fix before riders see it.

## Rule 1: nothing about the network is hardcoded

The code knows how to draw *kinds* of things, never *specific* things.

- **Sources are discovered, not listed.** The build starts from the one ID
  that defines RTD's official map, the Experience Builder item
  `4a812ebf793646be945b7d58dcfbb794`. It follows that item to its current web
  map, then to the feature layers the web map uses, identifying each layer by
  its role (routes, stations, facilities, stops, FlexRide, boundary) from the
  service's own metadata. If RTD points its map at a new web map or new
  services, the build follows.
- **Rail lines, their letters, and their colors come from the data:** the
  route layer plus GTFS `route_color`. A new line appears with its official
  color and bullet without a code change.
- **Side-by-side rail is computed, not assigned.** The build finds where lines
  share track and works out each line's position in the bundle from the
  geometry. Nothing lists which lines share which corridor.
- **Categories come from attributes.** Bus styling is driven by computed
  frequency and by ArcGIS `TYPE`/`SERVICE` values. An unfamiliar value falls
  back to the plain local-bus style and is reported in the build log; it
  never breaks the map.
- **Prominence follows rules, not lists.** For example, "stations served by
  rail show at low zoom." Never a list of station IDs (RTD's own web map
  hardcodes one; we don't copy that).
- **Frequency is recomputed on every build** from whatever schedule RTD
  currently publishes. Representative dates (a typical weekday, Saturday, and
  Sunday) are chosen from the feed's own calendar, skipping holidays and
  one-off exceptions, so a new runboard needs no configuration. They come
  from the schedule in effect when the map is built, not one the feed carries
  for later. Live is
  worked out in the page from the published schedule and calendar, so the
  time of day, holidays, and service changes need no configuration either.

Tables of current values in this document (layer URLs, rail colors, counts)
are a snapshot for reference only. The code must not depend on them.

**Facts are never set by hand. A visual fix for one named place may be**
(Chris, 2026-11-10; until then every cleanup had to be a general rule, which
meant writing an algorithm for any network to tidy a single station).

- *Facts* are routes, stations, frequencies, colors, names and what stops
  where. They come from RTD's data on every build, as above, with no
  exceptions.
- *A visual fix* moves or reshapes what is drawn at one place, within the
  limits "It looks designed" sets: some meters, never onto another street or
  past a station. It cannot add, remove or rename anything.
- Fixes live in one small file the build reads. Each names its place by
  RTD's own ids and records a fingerprint of the geometry it was written
  for. When RTD changes that place the fingerprint no longer matches, the
  fix is skipped, and the build log says so. A stale fix can never draw, so
  RTD's changes still flow through with nobody involved.
- A general rule is still preferred where one place is a case of a pattern.

The file is `scripts/visual-fixes.json`, read by the sheet build. Each entry
must explain the visual fault and link its issue. A missing RTD id or changed
geometry fingerprint skips and reports it; malformed entries and conflicting
pins stop the build. The first supported entry pins a station name's side by
RTD station id. Its optional inclusive `zooms: { "from": ..., "to": ... }`
range covers every zoom between its ends; without one, the pin lasts the
label's whole life. A station id that more than one source feature carries is
ambiguous and skips like a missing one. `sheets.json` reports live and skipped
entries (`applied: false`: the build resolves pins but draws none of them). Applying
those pins to the zoomable map's lettering plan waits for #234 and #156;
until then the register stays empty and every cleanup is still a rule in the
build.

## Rule 2: we rebuild; Cloudflare only publishes

```
every hour   timer on our machine (refresh/watch.mjs)
               │  ask RTD: has anything changed?
               │  (Experience, web map and layer edit dates; GTFS file hash;
               │   the basemap's tile build)
               │  compare with /data/meta.json on the live site
               ▼
   changed?  ──yes──> one phone alert; nothing is rebuilt

when we choose   npm run build:data on our machine (download, checks, sheets,
                 place names, loading pictures) ─> look at it ─> npm run deploy
                   └─> publish check, then wrangler uploads public/ to
                       Cloudflare Pages (from main: the live site)
```

- RTD changes its schedules three times a year (January, May, and late
  August or September), and republishes a feed or edits its map now and then
  in between. Each new map is built here, its pictures checked, and anything
  the new data draws badly fixed before it is committed. The alert says what
  changed and is sent once per change.
- The data is built here and uploaded, not committed (`public/data/`;
  `public/index.html` is committed).
  `npm run deploy` runs the publish check (`npm run build`,
  `scripts/publish-check.mjs`), which downloads nothing, and uploads
  `public/` to Cloudflare Pages with wrangler; a merge publishes nothing. It
  fails, and the live site stays as it is, when a file is missing or the built
  data was not made by the code going live: each build records a hash of the
  modules that made it (`scripts/lib/fingerprint.mjs`), the data build's in
  `meta.json` and the sheets' in `sheets.json`, and the loading pictures must
  show the current drawing. A change to the sheets or the page's drawing code
  needs only `npm run build:sheets` (redraw from the data on disk, new
  pictures), so a drawing fix doesn't bring in RTD's newer data with it.

- ArcGIS reports change dates directly: the Experience and web map items have
  `modified`, and each feature service has `editingInfo.lastEditDate`.
- RTD's GTFS download sends no `Last-Modified` or `ETag` header, but its bytes
  are identical between downloads. The checker downloads the file (about
  11 MB) and compares its SHA-256 hash with the last build's.
- `meta.json`, published with each build, records the version of every source
  the build used. The checker compares against it; the only state it keeps
  is which change it last alerted on.
- Live vehicle data needs none of this. It is always current.
- Until 2026-11-24 a Cloudflare Worker ran this check and called a Pages
  deploy hook, so Cloudflare rebuilt the whole map from RTD's data on every
  change and on every push (about 12 minutes each). See the decision log.

## Rule 3: a bad update never breaks the site

The build checks the data before it deploys:

- Every source downloaded and parsed.
- Counts are plausible: routes, stops, and stations are within a reasonable
  range of the live site's `meta.json`. A sudden drop to zero means a broken
  download, not a network change.
- At least 95% of ArcGIS routes match a GTFS route.
- Every rail line has a color.
- At least half of the map's stations have trains (see "Station service").

OpenStreetMap's shapes are checked the same way (#69). A station or hall whose
box OSM doesn't answer for (an error or a timeout) keeps the last good build's
shapes, roofs included: the committed data's, or on a checkout without it
the published site's. The count checks compare with the
same last good build. So OSM being down costs nothing, and a build fails when:

- OSM answers with much less than before: the stations' shapes (platforms,
  canopies, buildings, hall roofs) or the bus halls, above or below ground,
  fall by more than 30% or to none.
- OSM is down and there is no last build to fall back on either.

A smaller change, such as one station's platforms redrawn or removed in OSM,
is taken as a change in the place and drawn. The drills are in
`qa/drills/mock-fetch.mjs` (`DRILL=osm-down`, `osm-empty`, `osm-half`,
`osm-down-cold`).

If any check fails, the build fails and writes nothing, so there is nothing to
commit and the live site keeps the last good version. A temporary outage at
RTD means building again later. A failure that lasts means RTD changed
something structural, such as renaming fields or retiring the map.

Cloudflare's deployment-failure notification emails the owner when the
publish check refuses a push.

The footer shows when the map data was last updated ("Map data from RTD,
updated Oct 30"), so a stale map is visible to everyone.

---

This page is the "Zero maintenance: RTD's changes flow through automatically" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#zero-maintenance-rtds-changes-flow-through-automatically).
