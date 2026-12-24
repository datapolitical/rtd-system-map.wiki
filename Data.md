**In short:** RTD's ArcGIS layers and GTFS supply the network, schedules and
live vehicles; OpenStreetMap supplies the ground and place search.

All data is public. The network, its schedules and its live trains come from
RTD. Two things come from OpenStreetMap:

- **The basemap** (streets, water, parks, place names), as OpenFreeMap's
  vector tiles, served by the site itself ("Basemap"). `npm run build:basemap`
  reads the district's tiles out of OpenFreeMap's weekly planet file (one
  PMTiles file anyone may download, read by range requests rather than tile by
  tile from its tile server), keeps only what the style draws at each zoom,
  and writes them gzipped to `basemap/` (about 34 MB, committed). It runs by
  hand, like the RTD data; every build unpacks it into `public/tiles/ground/`.
- **The shapes of stations**, read by the build from OpenStreetMap's map API
  (`api.openstreetmap.org/api/0.6/map`, a box around each station): rail
  platforms, the canopies over them and station buildings
  (`scripts/lib/structures.mjs`, "Stations"), and the halls of RTD's bus
  stations with their roofs (`scripts/lib/footprints.mjs`, "Terminals").
  Nothing about a station's shape is written down here: a station draws what
  OSM has, and one with nothing in OSM is drawn from RTD's data alone.

Nothing depends on a private key, a private server, or the departures project
on mini. The credit names both sources.

## Map geometry: RTD's own system map

The same ArcGIS feature services that RTD's official Experience Builder map
uses. All are public, return GeoJSON, and allow requests from any site. The
build discovers them from the Experience item on every run (see Rule 1). The
table below shows what that discovery currently finds, as of 2026-11-01 (web
map `941d6614b0cf4ece851cad9960e295e7`).

Base: `https://services5.arcgis.com/1fZoXlzLW6FCIUcE/arcgis/rest/services/`

| Layer | Service / layer | Notes |
|---|---|---|
| Bus and rail routes | `RTD_GIS_Current_Runboard/FeatureServer/4` | 131 routes. `TYPE` is LOC, REG, SKY, CNR or LRT (LRT includes commuter rail). `SERVICE` gives the category. |
| FlexRide zones | `RTD_GIS_Current_Runboard/FeatureServer/7` | 13 polygons |
| Rail stations | `RTD_GIS_Current_Runboard/FeatureServer/1` | 77 stations |
| Facilities | `RTD_GIS_Current_Runboard/FeatureServer/0` | 131: Park-n-Rides, transit centers, stations. Parking spaces (`AUTOS`) and fees. |
| Bus stops | `RTD_GIS_Current_Runboard/FeatureServer/2` | 7,555 stops. `BSID` matches the GTFS `stop_id` for 7,497 of them. |
| RTD boundary | `RTD_GIS_Boundaries/FeatureServer/0` | Use the web map's own filter (currently `BND <> 'IN'`) |
| Landmarks | `RTD_Search_Layers/FeatureServer/1` | 371 landmarks, for search. Found through the Experience's search data source. |

Where RTD's web map applies a filter to a layer, the build reads and applies
that filter instead of copying it into our code.

The stops layer is not complete: a stop the timetable calls at that it leaves
out is added from GTFS, at the feed's position, with the drawn lines that call
there (#1203, `qa/1203-missing-stops/REPORT.md`).

The boundary layer RTD's map shows is a mask: a large rectangle with the
district cut out of it. ArcGIS's GeoJSON output lists that cut-out as a
separate polygon, so the build rebuilds polygon nesting from the geometry
for every polygon layer.

The build step downloads these and saves simplified GeoJSON, so the site
doesn't depend on ArcGIS staying up.

**Rail is drawn from GTFS shapes, not from RTD's map.** RTD's map draws some
rail lines twice on slightly different paths, with tail track past the last
station and connecting spurs, so line ends looked wrong and shared track
couldn't be found. Each rail line is drawn from the shape its trains most
often use in each direction on a typical weekday, simplified to about a
meter. A line with no shapes keeps the map's geometry. Then the build:

- keeps a line's track once: the longest direction whole, the other only
  where it goes somewhere the first doesn't
- drops kinks where a shape doubles back over less than 100 m (at a stop or a
  switch), which offset lines would turn into spikes
- cuts the track at each line's end stations, removing tail track
- moves each station onto its lines' track when it's within 200 m, since
  RTD's station points can sit a platform's width off it

## Frequency and schedules: RTD's GTFS feed

`https://www.rtd-denver.com/files/gtfs/google_transit.zip` (about 11 MB).
RTD updates it with each runboard and sometimes between runboards. The build
records the feed's `feed_version` and file hash in `meta.json`.

One non-RTD feed is drawn beside RTD's: the City of Boulder's HOP, run by
Via Mobility Services, whose GTFS Passio publishes is listed official in
Mobility Database (source 2395) with no stated licence
([docs/hop-source.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/hop-source.md), #353; decision
`docs/decisions/2026-12-14-extra-feeds.md`, #347). `npm run build:data`
downloads it and records it in `meta.json` (`sources.hop`), and draws the
HOP — both directions as one line — through the same pipeline as RTD's
routes, credited to the City of Boulder, operated by Via, in its card, the
Key and the footer: never as RTD's. A general parser
(`scripts/lib/extra-feeds.mjs`) takes one config entry per added feed, so
another agency's routes can be drawn the same way later. The feed's
unstated licence stays an open item with the City/Via.

**How frequency is measured.** For each route and direction, take the typical
(median) gap between departures at one representative place within a time
window; a rail line's place is its busiest stop, a bus route's is described
under "Bus routes are measured by stretch". A tier is set by the less
frequent direction. When trips bunch, the average gap stands in for the
median: if the average is more than 1.5 times the median, the average is
used (`BUNCHED` in `scripts/lib/gtfs.mjs`). The threshold comes from the
November 2026 feed, where genuinely bunched pairs ran at 4 times the median
or more and ordinary timetable drift stayed under 1.4. The average also stands
in when the middle half of the gaps spans more than a quarter of the median
(`SPREAD`, #333): a timetable alternating a short and a long gap has a median
longer than its average, so the median would report the worst gap as the
typical one. JUMP on Sunday (25 and 35 minutes, two buses an hour) read 35,
over the 30-minute tier's edge, where its rider interval is 30. Route 8's Broadway
stretch is the one that changed: "every 7 min" became every 30. The window
follows the time the map shows:

| Time shown | Window |
|---|---|
| Weekday daytime (the full map, the default, decided 2026-12-13, #233) | 9am to 3pm on a representative weekday |
| Saturday, Sunday (secondary, opt-in in the Key, #11) | 9am to 3pm on a representative date |
| Weekday evening (secondary, opt-in in the Key, #11) | 7 to 10pm on a representative weekday |
| Live | the next 90 minutes of today's service |
| A day and time you pick (not built) | the 90 minutes from then, on that date's service |

Times are Denver's, whatever time zone the device is set to. Representative
dates come from the feed's calendar (see Rule 1). Live and a picked time use
the real calendar for that date, exceptions included.

**How this compares with RTD's and DRCOG's measures.** The map's measure is
for riders: how often one line comes at one time of day. It is not RTD's
service standard, and the README says so where RTD's staff will look first.

- RTD's *Transit Service Policies & Standards* (revised July 22, 2016, the
  latest version found, see Sources) sets minimum frequencies by service type
  and time of day, "by corridor (multiple routes sharing a segment)" (Table
  1). Its weekday midday is 9am to 3pm, the same window as ours; its peaks
  are 6 to 9am and 3 to 6pm (our "Rush hours only" test uses 3 to 8pm). Rail
  and BRT: every 15 min weekdays 6am to 6pm, every 30 weekday evenings and
  Saturday, every 60 on Sunday and late at night. Local buses: every 30 at
  peaks; every 30 or 60 at midday, by ridership; every 60 evenings and
  weekends. It defines no "frequent" label. Section 2.3.4 says RTD schedules
  on the clock (every 60, 30, 15, 10, 7.5 or 5 min), so our tier breaks at
  15, 30 and 60 sit on RTD's own scheduled frequencies.
- DRCOG's Metro Vision plan calls a stop high-frequency when it has 96 or
  more departures on a typical weekday (an average of every 15 min across
  the day), counted at the stop.

Where the map differs: it measures each route alone (combined frequency on
shared streets is open, see "Corridors by combined frequency are not
built"), and it shows one window, so all-day standards and the map can
disagree about the same route.

| Tier | In the window | How it's drawn |
|---|---|---|
| Frequent | every 15 min or better | bold, full ink |
| Every 30 | 16–30 min | medium |
| Hourly | 31–60 min | thin, light |
| Infrequent | more than 60 min, or a single trip | thin, light (the same look as hourly) |
| Not running | no departure in the next hour (Live, picked time); no trips in the window (the other typical times, #11) or that day (weekday midday) | hairline, faint, no tag |

Hourly and infrequent stay separate in the data (`tier` keeps both) but share
one look and one row in the key, "Every 31 min or more", because the 30-minute,
hourly and less-than-hourly looks could not be told apart on screen.

In the typical views, a route that runs that day but not in the window is
described by when it does run:

- **Rush hours only:** trips both before 9am and between 3 and 8pm. Drawn
  thin, dashed, and faint.
- **A few trips:** any other part-time pattern. Drawn thin, dotted, and faint.

In Live, the same routes are simply running or not, and their panel says
"Rush hours only".

"Rush hours only" is a promise about *when*, so it is used only when the
route really runs in both rush periods. A route whose only trips are early
in the morning is "A few trips"; calling that rush-hour service would mislead.

Every frequency shown to riders says when it applies. Some examples:

- "Every 10 min now"
- "Every 15 min, weekdays 9 to 3"
- "Not running now, starts 5:12 am"
- "No more trips today"

The route panel also shows weekday peak, evening, Saturday, and Sunday
frequency, plus first and last trips, so one number is never read as all-day
service. The peak rows are RTD's own periods, 6 to 9am and 3 to 6pm, and the
evening row is 7 to 10pm (`WINDOWS` in `scripts/lib/gtfs.mjs`; #22). Each is
measured as midday is (the typical gap, the bunching rule, the less frequent
direction), at the stop with the most departures in that window, since a
route's rush-hour trips may not pass its busiest midday stop; where several
stops tie for busiest, the least frequent of them sets the figure, so the
stated frequency holds at every one (#1210). Rush-hour
service often runs one way only, in to the city in the morning and out in
the afternoon. Where only one direction comes twice or more in a window, the
row gives that direction's frequency and says "one direction"; a window with
one trip says "1 trip", and with none "No trips". These figures are in
`directory.json` only (`wk_am`, `wk_pm`, `wk_eve`, `wk_one`, and the hours
themselves in `windows`), so the drawings do not change. Each route entry also carries
`aliases`: the other codes RTD publishes for that route (its GTFS route names for the family
the map draws as one line, such as 228A for the 228 or FF1 for FF), so search finds the code
a rider's timetable prints and leads to the grouped route (#696).

**Bus routes are measured by stretch, not once per route.** A bus route can
come every 15 minutes in one place and a few times a day in another: the
Flatiron Flyer family was drawn as every 15 minutes all the way to Aurora,
where only a few trips a day run, and routes 83, 225, 228, AB, AT and NB had
the same error. So the build (`scripts/lib/stretches.mjs`):

1. cuts each drawn bus line into 50 m cells
2. matches the cells to GTFS shapes (within 50 m, on a similar bearing).
   A shape can pass a cell twice: a loop, or a tail past the last stop where
   the bus runs back empty along the street it came in on (the airport
   routes do). Each trip pattern takes its closest pass that lies between
   its own first and last stops
3. measures the weekday 9am to 3pm gap in each direction at one
   representative place for each stretch, the middle of the stretch's longest
   run; the worse direction sets the tier
4. merges runs shorter than 600 m (300 m at a free end) into their neighbour

In `routes.geojson` each bus feature is one stretch with its own `tier`,
`wk`, `sa`, `su`, trip counts, and first and last times. It also carries
`route_tier` and `route_wk` for the whole route, and `stretch` (0 is the
longest). A stretch's tier can be `none`: no weekday service there, weekend
only. Today 31 of 108 bus routes are split. `directory.json` keeps one
whole-route entry per route. Rail is not split.

Known limit: the worse direction sets the tier even where it is a couple of
stray trips on a one-way roadway. The AL's last 0.8 km into the airport
carries 16 inbound trips a day, hourly, and 2 outbound, so it is drawn "rush
hours only"; the hourly line beside it reaches the terminal. Ignoring a
direction with under a quarter of the other's trips was tried 2026-11-06 and
not adopted: it also relabelled pieces of the 169L, 225 and FF where neither
reading is clearly better.

**What the build publishes for this.** The build doesn't fix one answer. It
publishes:

- **The weekday daytime tiers** on the route lines themselves, as now, so
  the full map draws with nothing else loaded.
- **Shared-street labels** (`busnames.geojson`, built and tested, not loaded
  by the page since 2026-11-06; see ["Bus routes"](Map-design#bus-routes), "Numbers"): where several
  routes share a street (within 35 m, within 25 degrees of bearing), one
  label run naming them, strongest tier first and then in number order, at
  most four, with a "+" for the rest. Fields: `pills`
  (`"0:frequent 15:frequent 9:slow +:more"`: each route's look, the two main
  tiers and one look for every slower tier, so a route's hourly and
  rush-hour stretches share a row), `text_main` (the routes every 30 minutes
  or better, as text), `more` (1 when the row doesn't name every route),
  `routes`, `tier` and `n`. This is naming only: the drawn lines are the
  streets of `streets.geojson` (see ["Bus routes"](Map-design#bus-routes)).
- **Stops** with `lines`, the drawn map routes that actually stop there
  (families mapped to the drawn code, so FF1 is FF), and `heading`
  ("Northbound", "Southeast-bound", and so on). Stop popups used to list
  routes that pass a stop but do not stop at it, with no direction. A stop
  only trains call at carries `platform`: it is a platform of its station,
  which the station's mark stands for, and is not drawn as a stop (the small
  dot is a bus stop, and these stood on the rail line beside the mark).
- **`meta.json`:** besides source versions and bounds, `window` (`{"from":
  "09:00","to":"15:00"}`, from which the page words "Weekdays, 9am to 3pm"),
  `rail[].ends` (each line's two end names, from what trains there say
  they're going),
  and `counts.busnames`. `tiers` counts the routes with at least one stretch
  in each tier.
- **FlexRide zones** carry `url`, which is null for every zone today: RTD's
  layer and GTFS have no per-zone link. The page falls back to RTD's general
  FlexRide page (a named constant in `public/js/select.js`).
- **A schedule summary:** each route's departure times at its reference stop,
  for each direction and service pattern, plus the calendar with its
  exceptions. It loads in the background after the map draws, so Live
  switches instantly. (The other typical times, #11, are measured in the
  build into the tiles themselves, like weekday midday, so they switch
  with no download at all.) It must stay small: tens of KB
  compressed, measured on every build.
- **Per-route timetables:** compact stop patterns with trip start times and
  offsets, one small file per route. They load when a stop, station, or route
  panel opens, and give scheduled departures where there's no live
  prediction.

The page works out the tiers for any moment from the summary. In Live it
recomputes every minute and fades a line to its new tier when it changes.

## Departures: every stop's timetable, in small files

The build writes every stop's departures from the feed's `stop_times.txt`
to `data/departures/` (`scripts/lib/departures.mjs`; #13): one small file
per group of stops and an index, so a card fetches a few kilobytes, not the
timetable. A trip's last stop is not a departure, nor is a stop where it
only sets down; a stop where trips only end is marked, and its card says
"Trips end here". Each departure belongs to a pattern (the map's route, the
name on the bus, where it is headed, and the service it runs on), and the
index carries the feed's calendar and its exceptions and each rail station's
platforms. The page works out "next" itself for today's real date
(`public/js/panel/departures.js`): the services running today, and
yesterday's that run past midnight, in the timetable's own time zone
whatever the device is set to. So a holiday shows its own timetable, and
nothing is rebuilt each day. Measured on the November 2026 feed: 791,758
departures at 7,468 stops in 128 files, 2.8 MB in all and about 460 KB
compressed, the largest 58 KB; `qa/departures.mjs data` recounts every
stop from RTD's raw file by a second reading.

A card shows the next two departures for each route and destination within
three hours, soonest first, at most six rows, trains first at a station,
as clock times ("9:41pm"): a count of minutes is kept for RTD's live
predictions. It is headed "Next departures, scheduled" and redrawn each
half minute, so a bus that has left drops off. Stops in RTD's stops layer
that its timetable does not carry (64 in November 2026) say "RTD's
timetable lists no trips here".

When the timetable at a stop has ended (#1198), the card says so instead of
reading as a quiet hour: "The schedule may be out of date: this map's
timetable runs through <date>. Check RTD's site for current times." The date
is the latest service end among the card's own lines' services, so another
feed running later (the City of Boulder HOP beside RTD's) does not hide it.
Before 3 a.m. the service day in progress is yesterday's, so its last trips
still show. A date before the feed starts keeps the plain "doesn't cover
today" line.

The panel is its own code and reads nothing of the sheets; the sheets' page
only says which stop or station a card is for (`leaves` and
`showDepartures` in `public/js/sheets/main.js`).

**Live times on a card.** While a stop's or a station's card is open, the
page asks the relay for RTD's predictions for that card's stops, and only
those (`public/js/panel/live.js`; the relay's side is under "Live data").
There is no Live button on the sheets: an open card is what asks.

- A prediction takes the place of its own scheduled departure, matched by
  trip, and reads as minutes ("4 min", "Now") with the live mark, the amber
  dot of ["Visual tokens"](Map-design#visual-tokens). From an hour away it reads as a clock time, still
  marked. A scheduled time stays a clock time with no mark. So a late bus
  stays on the card past its scheduled time, and one that left early drops
  off.
- A call RTD marks skipped, or a cancelled trip, is left out: its scheduled
  time would be wrong.
- The card always says which kind it shows. With any live time its heading
  is "Next departures, live" and a line under the rows says "Minutes are
  RTD's live predictions. Clock times are scheduled." With none it is "Next
  departures, scheduled".
- Nothing stale is shown as live. Predictions count as live only while the
  relay has answered in the last 50 seconds, RTD's feed could be read, and
  the feed's own time is under two minutes old (`fresh` in `live.js`).
  Otherwise the card is the timetable, and after 20 seconds without live
  times, or at once when the relay says RTD's feed failed, it adds "Live
  times aren't loading. These are scheduled."
- A relay that knows nothing of predictions, or no relay, leaves the
  timetable: the page works with either.

**Alerts on a card (#13, 2026-12-14).** The same card connection carries
RTD's in-effect alerts, in either view: a stop's or station's card asks for
its stops' predictions as above, a line's card asks for alerts alone
(`{"watch": [], "alerts": true}`), and the relay answers with the alerts it
holds (`public/js/panel/live.js`, `alertsFresh`). An alert belongs on a card
only where RTD names it: a stop it lists, or a route it lists (resolved
through the same learned alias table as the map's marks). Nothing stale is
shown: the relay sends alerts only while its own fetch is under twice the
minute cadence old, and the page only while they keep arriving; while only
cards watch, the relay refreshes its stored alerts on that cadence itself
and never fetches vehicles or TripUpdates for them (`live/src/worker.mjs`,
`refreshAlertsOnly`). The card caps the alerts in a scrolling list, in the
departures list's own pattern. A vehicle's lateness on its panel is the
same match the card makes: the vehicle's trip's prediction at its next
stop against the timetable there (`scheduled` beside each live time in
`public/js/panel/departures.js`), said only when matched.

To match by trip the build keeps each departure's trip id beside its time,
in files of their own (`data/departures/trips-N.json`, about 1.7 MB
compressed in all, 13 KB a file) that only a page showing live times reads.
A trip's id is stored as its distance from the smallest id
(`index.tripBase`). The same trip runs every weekday, so a prediction
belongs to the departure of its trip scheduled within 90 minutes of it.
Measured 2026-11-27: RTD's TripUpdate feed held 375 trips, all in the
timetable, at 5,571 stops, with absolute times and no delays, and marked
159 calls skipped.

## Station service: also from GTFS

RTD's station layer lists every station, including ones with no trains right
now. Today ten stations on the downtown loop and Welton Street (16th &
California, 16th & Stout, 18th & California, 18th & Stout, 20th & Welton,
25th & Welton, 27th & Welton, 30th & Downing, Theatre District, Colfax at
Auraria) have no rail trips at all, but RTD's map draws them like every other
station. Service will return to them, so the build must notice both the loss
and the return on its own.

On every build:

1. Find GTFS stops served by rail trips and group platforms by their
   `parent_station`. Each group keeps its child stops and the lines that call
   at each, so the map can mark a station at more than one platform (see
   "Platform groups" under "Stations").
2. Match each group to the nearest station on RTD's map within 300 m.
3. For each map station, check the feed's calendar (with its exceptions):
   - **Served:** trains call there in the next seven days. Its lines are the
     rail routes that call there in that window.
   - **Returning:** no trains this week, but the feed has trains there on a
     later date. The map says "Trains return Nov 23".
   - **No current service:** no trains anywhere in the feed.

When RTD's feed brings trains back downtown, those stations draw as normal
stations on the next build, with no code or data change. The build reports
GTFS rail stops that match no map station, and fails if fewer than half of the
map's stations are served (a broken join, not a network change).

## Trains that aren't a line

RTD's feed can list trips under a line that RTD doesn't advertise. Today it
has five early-morning "D Line" trains a day, all southbound from Englewood
to Mineral, stopping only at C Line stations: trains getting into position
for their first runs. Drawn as a line, they put a D on the map that riders
can't use.

So a rail line whose trips all run in one direction, and which stops only
where another line also stops, is not drawn, listed, or shown at stations.
The build reports it ("not drawn, one-way trains on other lines' track: D").
A line that runs both ways, or serves a station no other line does, is drawn
as usual, so a real D Line returns to the map on its own.

Routes are matched between ArcGIS and GTFS in this order:

1. By route number or ID: ArcGIS `ROUTE` against GTFS `route_short_name` or
   `route_id`. For example, the map's `FREE` is GTFS route ID `FREE`, whose
   short name is `FreeRide`.
2. As a family RTD draws as one line, such as `FF` for FF1 to FF5. Family
   members share the map route's prefix and have exactly the same route name.
   A route RTD's map draws on its own is never another's family member. A
   family's frequency is measured across all its members, as riders on the
   shared trunk experience it, unless the family is drawn as separate lines
   (below).
3. Map routes that share a code with a FlexRide zone (`BMFX` and so on) are
   on-demand service with no timetable. The zone layer draws them, and they
   are left out of the route lines and the match check.

The build reports any map route that still doesn't match, and stops if more
than 5% don't. It reports any GTFS route RTD's map doesn't draw (none today)
without stopping.

**Family members that are lines of their own are drawn apart.** Where two or
more members of a bus family each go more than 500 m from every other
member's way and each run all day (on the typical weekday, in each direction,
never more than 3 hours between departures from 9 to 6), each of them is its
own route: its own line, clipped from RTD's line to where it runs, its own
frequency, lists, pick, card, directory entry and departures. Any other
member stays with the rest of the family as one more line; a family with only
one such member, or none, stays one line. Each separated line keeps the map's
code as `code`, so a search for it finds them all, and RTD's stop lists are
rewritten to the lines whose trips call there (`scripts/lib/forks.mjs`, with
no route named). The build prints each family it separates. A street's list
names each separated line that runs there; only where a list naming all of a
family can't be set does it give their common name, the map's code, once
(`scripts/lib/common-names.mjs`), and a pick or a tap still means both. Line
styles are the same as any bus route's (#306).

**An old name still works.** An address or saved link naming a route the
sheets no longer draw is looked up as a `code` in the directory: where one
drawn route carries it, that route is picked ("BOND" for the Bound); where
several do (a family drawn apart), the map opens at the link's view with a
card that offers each, nothing picked, since picking one for the reader would
be a guess. Search for the code finds them all. Where one of the separated
lines goes by the code itself, the code is that line.

**Routes go by their timetable names.** ArcGIS `ROUTE` is RTD's own code
for a route, and it is not always the name riders know: the map layer's
`BOND` is the Bound, `FMR` the MetroRide, `FREE` the FreeRide, `LD` the LD1.
Everything a rider reads (map labels, panels, the Lines list, stops,
stations, search results) shows the name on the bus and the timetable, by
this rule in the build (`riderNames`), with no list of routes:

- A map route that matches exactly one GTFS route takes that route's
  `route_short_name`.
- A family drawn as one line keeps the map's code, which is the part its
  members' names share (FF for FF1 to FF5).
- A route keeps the map's code if the timetable name has a space (routes are
  listed with spaces between them) or another route already goes by it.

The map's code is kept only as `code` in the route's directory entry, so a
search for "BOND" or "FMR" still finds the route. RTD's stop layer lists
routes by the map's codes; the build translates those too. The build reports
each change ("shown by their timetable name: BOND as Bound, ...") and
`meta.json` lists them under `renamed`. Checked 2026-11-06: four routes
change, and the other 113 already had the same code in both sources.

## Live data: RTD's GTFS-realtime feeds

`https://open-data.rtd-denver.com/files/gtfs-rt/rtd/VehiclePosition.pb`, plus
`TripUpdate.pb` and `Alerts.pb` in the same folder. Keyless and updated about
every 30 seconds. VehiclePosition is about 32 KB and covers about 380 vehicles
with route, trip, position, heading, and occupancy. TripUpdate is about 340 KB.

These feeds don't allow cross-site requests (no CORS headers, and the
browser's preflight check gets a 403), so the page can't read them itself. The
site relays them, and the relay pushes rather than being polled: one
Cloudflare Durable Object (`live/`, class `LiveRoom`) fetches the feeds
while anyone has Live on and sends each change to every open page over a
WebSocket (`/live/stream`, a Pages Function that hands the socket to the
object; same-origin only). The object polls RTD for vehicles every 10 seconds
(see "Vehicle positions: GraphQL first" below), sends the cards' predictions on the
same 10-second beat (the TripUpdate feed itself is read at most once every 15), asks for
alerts once a minute, stores the latest decoded state, and stops polling when
the last page leaves, so RTD sees a fixed, small number of requests a minute from the
whole site, and nothing at all when nobody is watching. A page that connects
gets the current state at once; one that sees nothing new gets a small tick
so it knows the relay is alive. The object decodes the protobuf
(`live/src/gtfsrt.mjs`, a hand-written reader of the few fields used, no
dependencies) and sends compact JSON, so the page has no decoder to load.

This replaced the first plan, a pull relay (a Pages Function per request with
a 10-second edge cache). That costs a Pages Function invocation for every
poll by every viewer, about 240 an hour per person with Live on, against a
free allowance of 100,000 a day. A push relay costs about one request per
page per visit plus a fixed four a minute, however many people are watching;
the nextride departures board uses the same shape of relay.

RTD's realtime feeds name some routes differently from its GTFS: its trains
report as 101E, 103W, 107R and so on where GTFS says E, W and R, and some
bus variants (83L, FF1, AB3) report under names GTFS folds into one route.
The build reads the vehicle and trip-update feeds and learns the table from
the trips both feeds name (`scripts/lib/realtime.mjs`), writing it to
`meta.json` as `live.routes`; nothing is listed by hand, and a feed that's
down at build time teaches nothing that day without failing the build. The
page puts a vehicle on its route by that table, and for an id the build never
saw, tries the pattern the table shows (the leading number removed) if that
names a route on the map; otherwise the vehicle isn't drawn.

**Vehicle positions: GraphQL first, public feed as the fallback** (decided
2026-12-09). When the Worker has the secret `RTD_GRAPHQL_API_KEY`, it reads
vehicles from RTD's GraphQL `vehiclesInBounds` (`live/src/graphql.mjs`) every
10 seconds (`VEHICLE_POLL_MS`), in seven tiles that cover the district. Those
positions are about three times fresher than the public feed (each vehicle
reports every 10-15 seconds against about 30) and carry headsign, direction and
occupancy; the relay passes on the same columns as before. The key is the one
RTD's NextRide app uses, not a public API, and can be rotated without notice;
browsers are refused by it, so only the relay calls it. It lives only in
Cloudflare's secrets, never in the repo, a fixture or a log. Rules:
- **One source per cycle.** If there is no key, or any tile errors, times out
  (10 seconds) or comes back `truncated` (a query silently stops at 500
  vehicles), the whole cycle uses `VehiclePosition.pb` instead; the two are
  never mixed. With no key the relay behaves exactly as it did before.
- Each cycle logs one line: `live vehicles: source=graphql count=N`, or
  `live vehicles: source=public reason=no-key` or
  `reason=graphql-failed detail=<what> (tile <name>)`. A truncated tile's name
  says where the grid needs splitting.
- Only vehicles with a trip are drawn (GraphQL also returns parked and garage
  vehicles, about 713 against about 380). A `2070` timestamp means "no fix time":
  the vehicle is kept, dated to the snapshot, and listed in the snapshot's
  `uncertain` ids. GraphQL's `routeId` is the route's short name, which differs
  from GTFS for a few routes (BOUND where GTFS says "Bound", route id BOND), so the
  build adds each GTFS route's short name and the last part of its NextRide
  `route_url` (upper-cased) to `meta.live.routes` (`routeNames` in
  `scripts/lib/realtime.mjs`; derived, never listed by hand). The page logs each
  realtime route name it can't place once per page load, and the relay logs each
  GraphQL route name it sees once per object start (names only). `*LX` routes are
  unpublished tripper buses with no headsign and are not on the map.
- **Back-off.** After a 401/403 or a bad reply (a rotated key), GraphQL is skipped
  for 5 minutes, doubling to 30 while it keeps failing, and the public feed serves
  meanwhile (log: `reason=backoff`). The first 401/403 aborts the other tiles'
  requests. This is the vehicles' back-off: a bad reply to a trip request holds
  only that trip (Trip stops, below). The wait is in memory, so a restarted object tries once straight away.
- The snapshot's `at` is never more than 60 seconds ahead of the relay's clock,
  so one vehicle with a bogus future time can't date the whole snapshot. The
  `uncertain` list is sent but nothing in the page reads it yet.
- Polling still stops when nobody has Live open, so at most 8,640 alarm runs a
  day, inside Cloudflare's free plan. TripUpdate and Alerts are unchanged.
- **Backup-feed alerts** (`live/src/alerts.mjs`, decided 2026-12-09). The relay
  keeps the last 30 vehicle cycles' sources in Durable Object storage and
  pushes Chris a Pushover when at least 24 of the last 30 fell back to the
  public feed (whatever the reason; one bad request never alerts), then
  nothing more while it stays bad. After 30 GraphQL cycles in a row it sends
  one recovery push and resets, so a later outage alerts again. A polling gap
  over 10 minutes clears the window. Sends are time-boxed at 5 seconds, run
  after the cycle has published, retry at most once a minute after a failure,
  and never log the Pushover token, user key or request body. Without
  `PUSHOVER_APP_TOKEN`/`PUSHOVER_USER_KEY` alerting is off (logged once per
  object start) and the relay behaves as before.
  A back-off cycle (above) counts as a fallback cycle, carrying the failure that
  started it. The state is written at most once per cycle, and only when the
  push bookkeeping or the count of fallback cycles changed or five minutes have
  passed, so a steady run costs about 300 writes a day, not 8,640. A pending
  alert still unsent when GraphQL has been back for 30 cycles is dropped, so it
  can't arrive after recovery. A failure in alert bookkeeping is logged and
  never fails the cycle. Known behaviour: an outage that lasts through a polling
  gap over 10 minutes (nobody has Live open) clears the window and the "already
  alerted" flag, so it can alert again when polling resumes.

- **Trip stops** (`live/src/trip.mjs`, decided 2026-12-20). Over the page's
  Live WebSocket (any socket, viewer or card) the page sends
  `{"type":"trip","tripId":"<id>"}`; the relay answers on that socket only with
  `{"type":"trip","tripId":"<id>","stops":[{"stopId","stopName","stopSequence","status","predictedArrival","predictedDeparture","scheduledArrival","scheduledDeparture","lat","lng"}],"at":<ms>}`,
  or `{"type":"trip","tripId","error":"<short reason>"}` (`unavailable`,
  `timeout`, `too many requests`). Stops come from RTD's GraphQL `tripTimes`
  (same key, header and 10-second timeout as the vehicles; the key never reaches
  a log or a message). `status` is RTD's `tripStopStatus`; times are epoch
  milliseconds as RTD sends them, or null; an unknown trip is `stops: []`.
  If RTD's schema refuses the departure fields the query is retried without them
  (departures null). A failure that is neither the key's (401/403) nor a timeout
  is retried once, 250 ms later, inside the same request (decided 2026-12-20,
  #1047). A 401/403 starts the vehicles' key back-off for every trip at once
  (5 minutes, doubling to 30). A bad reply that survives the retry holds only
  that trip for 60 seconds (a repeat tap gets `unavailable` without a call to
  RTD; the memory is size-capped like the cache); three different trips in a
  row ending in a bad reply, with no success between, start a short wait for
  every trip, 30 seconds doubling to 5 minutes, and any success resets the
  count and the wait. A call's outcome counts once however many sockets waited
  on it. Every refusal is logged with its reason (`no-key`, `backoff wait=Ns`,
  `held wait=Ns trip=ID`, or the failure detail), so an `unavailable` reply is
  never silent; a bad reply's line also names its kind (`not json`, `graphql
  errors`, `no data`, `times not a list`) and the trip id, and a GraphQL error's
  code or type only when it is a short identifier (never RTD's message or
  anything that could carry the key). One shared cache per trip for 15 seconds
  (`at` is when RTD was asked), at most 200 trips, and one in-flight call per
  trip however many sockets ask, retry included. Each socket may ask for a trip
  once every 2 seconds. A GraphQL vehicle row also carries its headsign as
  element 12 (after `VEHICLE_COLUMNS`; the page ignores it).
- **Vehicle row fields (live/src/graphql.mjs).** Elements 0-11 are
  `VEHICLE_COLUMNS` (id, route, trip, direction, lon, lat, bearing, at,
  occupancy, stop, status, stop_sequence); 12 is the headsign or null; 13 is
  GraphQL's `directionName` (as RTD sends it, such as "North" or "Inbound")
  or null. Element 3, GTFS-RT's numeric direction, stays null from GraphQL.
  Occupancy (element 8) is GTFS-RT's number 0-8, mapped from RTD GraphQL's
  names in order: Quiet, MildlyFull, ModeratelyFull, VeryFull, Crowded, Full,
  NotAcceptingPassengers, NoDataAvailable, NotBoardable (the names are in
  rtd-departures `src/lib.mjs`, checked there against RTD's schema; the
  GTFS-RT spec's names such as ManySeatsAvailable are still accepted but RTD
  does not send them). An unknown or missing name is null.
- **No-trip vehicles, only on request.** GraphQL also reports vehicles with
  no trip (deadheading, between runs, parked). A socket opened with
  `?all=1` (`/live/stream?all=1`, passed through by `functions/live/stream.js`)
  is sent them in the same `vehicles.list`, as rows with element 2 (trip)
  null; element 1 (route) is RTD's value or null. The relay knows no garages,
  so none are left out: the page filters. Every other socket, including this
  map's, is sent only trip vehicles, byte for byte as before: the no-trip
  rows are kept apart from the stored state (`live/src/worker.mjs`,
  `NOTRIP_KEY`) and added per socket. Delta messages to an `all` socket carry
  elements 12 and 13 too, and a route or trip that became null is sent as an
  empty string; other sockets' deltas still carry only the twelve columns.
- **Inferred routes, only on request (`?all=1`).** RTD sometimes sends a bus
  with no trip, or with a Loop Extra route (`MLX`, `CCLX`, ...) that appears
  in no feed. The relay guesses the route such a bus is running, with the
  rules and thresholds of Next Ride's server (rtd-departures
  `src/trip-inference.mjs`), ported to `live/src/inference.mjs`. A row gets
  three more elements, only on `all` sockets (rows with no guess are
  unchanged, and elements 1 and 2 are never altered):
  - 14, `inferredRouteId`: the route id the vehicle feeds and the page's
    colours use ("C", not GTFS's "101C"; derived from `routes.txt` at build
    time, not listed);
  - 15, `inferredHeadsign`: the matched trip's headsign or null;
  - 16, evidence: `{ source, confidence, tripId, ... }`. `source` is
    `gtfs-rt-tripupdate` (RTD's TripUpdate feed names this fleet number on a
    trip running now; `fleet`, `startsInMin`; confidence high), `gtfs-block`
    (the bus's last real trip, within the hour, is followed by a trip of the
    same block that is running or about to start and the bus is at it;
    `startsInMin`, `previousRouteId`; medium) or `movement` (the last 15
    minutes of positions follow a static shape on a running trip that has no
    bus: `followedKm`, `deviationMin`, `tripHasNoVehicle`; medium, or low when
    other routes also fit). `retained: true` marks a guess kept by hysteresis.
  Candidates are rows with no trip or no route, and Loop Extra rows: a route
  not in the GTFS the index was built from, a trip not in it, an empty
  headsign and direction "Unknown". A page shows the guess marked as one
  (Next Ride: badge "101E?" style, dashed outline, "Likely Route X to Y").
  A bus is left unguessed when it is parked, its fix is old, the TripUpdate
  read is over 5 minutes old, its shape fits no running trip, the trip
  already has a bus, or several routes fit about equally.

  How it runs: after each cycle's message is sent and the next alarm set,
  and only while an `all` socket is connected, `live/src/infer-run.mjs`
  feeds the cycle's rows to the matcher (the TripUpdate feed is read at most
  every 30 s, with a 3 s timeout) under a 4 s cap, so it never delays the
  vehicle cycle. Its answer is attached to the next cycle's rows, one cycle
  (10 s) behind. Position history, last-trip memory and hysteresis live in
  object memory. The object is dropped from memory soon after the last page
  leaves, and at every deploy, so the first two are also stored: once a minute
  while pages are open and once more when the last one leaves. A new object
  reads them before its first pass, and they age by the same rules (15 minutes
  of positions, one hour for a last trip). Guesses are not stored: a bus that
  was out of sight for more than two minutes has to be seen on a trip's street
  again before what it did earlier counts. The index
  (`live/src/trip-inference.json`, about 9.4 MB, 1.5 MB gzipped, git-ignored)
  is built from the GTFS `build:data` already downloads, or alone with
  `node scripts/trip-inference-index.mjs` (`npm run deploy:live` does that and deploys the relay); it holds shapes (3 m simplified),
  per-trip timing profiles, block ids, calendars and the published route
  names. It is bundled into the relay and loaded once, on first use, and
  prepared once per isolate: the bundled module outlives a Durable Object, so
  each object the isolate starts shares the one prepared index and route
  table, and the raw arrays are dropped once it is prepared (128 MB). History,
  last trips and matcher state stay per object, and each object checks the
  feed's last day on its own. Rebuild it and redeploy the relay (`npx wrangler deploy --config
  live/wrangler.toml`) when RTD publishes a new schedule; past its last
  service date inference turns itself off. The relay has no garage list, so
  a parked bus is excluded only by the not-moving rule.

## Live data: the relay is the source of truth (`?all=1`)

Chris decided 2026-12-20: what is happening on the network is worked out on the
relay side; a page only draws. This applies to the rows and messages sent to a
socket opened with `?all=1` (Next Ride's map). Every other socket, including the
map's own, is sent exactly what it was before: fourteen-column rows, no route
table. New data is only ever extra columns after the existing ones, which a page
that does not know them ignores.

**Row columns.** Every vehicle row on an `?all=1` socket is 23 wide
(`ALL_COLUMNS` in `live/src/infer-run.mjs` is the list the tests read):

| # | column | meaning |
|---|---|---|
| 0-11 | id, route, trip, direction, lon, lat, bearing, at, occupancy, stop, status, stopSequence | as in the map's decoder. Route and trip are RTD's, except on a *known* row (below). |
| 12 | headsign | GraphQL's; on a known row with none, the known trip's headsign |
| 13 | directionName | GraphQL's ("North", "Unknown"...) |
| 14 | inferredRouteId | the route a no-trip bus is *guessed* to be running (the page marks it as a guess), else null |
| 15 | inferredHeadsign | |
| 16 | evidence | `{source, confidence, tripId, ...}` for the guess, else null |
| 17 | tripSource | null = the trip (or absence of one) is as RTD's vehicle feed gave it; `"vehicle-position"` or `"trip-update"` = the row had no trip and the named feed says which running trip this fleet number has. The row's route and trip (columns 1, 2) are then that trip's, and it is **known, not inferred**: no "?" |
| 18 | atGarage | true when the bus is at a facility (below) |
| 19 | garageName | `"Platte"` for the Platte yard (the page draws one count), else null |
| 20 | freeRideTarget | `"union"` or `"civic"`: the end a FreeRide is heading for. For a FREE vehicle RTD gave the route for, and for a bus with no route that is *guessed* to be a FreeRide (column 14 is `FREE`) once the relay is fairly sure; else null |
| 21 | delaySec | seconds late (negative: early) for the bus's own trip, else null |
| 22 | positionUncertain | true when the position carries no real fix time (the row is dated to the snapshot) |

**Known trips (column 17).** For a GraphQL row with no trip, the relay looks its
fleet number (the GraphQL label) up in VehiclePosition (`vehicle.label`), then in
TripUpdate (`vehicle.label`). A label of `""` or `"0"` names no bus, and
`vehicle.id` is never used on its own. The trip is taken only if the schedule
index says it is running now and no other row already holds it (a trip never goes
to two buses). Measured 2026-12-21: 1-6 of about 68 no-trip rows have one per
snapshot. Rows neither feed names keep going through inference (columns 14-16:
block continuation, then movement matching; `live/src/inference.mjs`).

**Inference is always current.** It runs on every vehicle cycle while any socket
is open (not only `?all=1` sockets), after that cycle has been sent and the next
alarm set, so it can never hold a cycle up (4 s cap; a pass that outlives the cap
keeps running and its answer is kept). Its latest answer lives in the object and
is in the very first snapshot a new `?all=1` socket gets; the object works it out
before that snapshot when it has none yet (3 s cap).

**Garages (18, 19).** `live/src/facilities.json` holds RTD's facility footprints
and the four contract-operator yards (OpenStreetMap, verified against real vehicle
positions; ported from rtd-departures `RTD_FACILITIES`, which says how each was
found; Longmont and Englewood, whose lots OpenStreetMap does not draw, are boxes
around where buses stand parked). They are the one RTD fact here that no feed or GTFS carries, so they are
data, not code. A bus inside a footprint (20 m edge buffer, 100 m at Platte) is
flagged. Platte takes every bus inside it (RTD leaves route ids on buses staged
there). Any other facility takes only a bus that looks out of service: no route,
or direction `"Unknown"`. A deadheading bus away from a yard is never flagged and
stays on the map; there is no density rule.

**FreeRide target (20).** From the headsign when it names Union or Civic, else
from the bus's last six positions (kept in the object, five minutes after it
leaves): the end it moved at least 25 m closer to, by at least 10 m more than the
other. Kept while the bus sits.

A bus RTD sends with no route can be guessed to be a FreeRide (columns 14-16), but
the guessed trip's headsign alone is not trusted: a bus that has finished that trip
and sits at a terminal can only leave toward the other end. For such a row column 20
is filled only when the relay is fairly sure, in this order, and is null when none holds:

1. *Recent real movement.* The rule above, measured against the guessed trip's own
   two terminals (the first and last points of its shape in the schedule index, so
   no stop is named in code), over the positions since the bus last paused for a
   minute, and only while its position is still changing (changed within the last
   minute). Movement beats the guess.
2. *At a terminal* (within 90 m of a terminal point: RTD's terminal stops lie up to
   52 m from it, and the nearest ordinary stop on the street is 125 m from the Civic
   end). The other end, once the guessed trip should be over by the schedule, or has
   not begun, or the bus has sat there (within 15 m for a minute); while the trip is
   under way and the bus is still arriving at that trip's end, the end it is
   arriving at.
3. *Mid-street, no movement yet.* The guessed trip's headsign, only if the schedule
   index says that trip is under way now.

Rows with RTD's own `FREE` route are worked out exactly as before. The answer costs
about ten microseconds a cycle and no new request (the schedule index and the
guesses are already in the object).

**Delay (21).** RTD's TripUpdate gives predicted times and no delay figures
(0 of 421 trips on 2026-12-21), so the delay is the prediction at the first call
not yet passed minus the schedule for that call, from the same GTFS index
(trip start plus the call's offset; RTD's stop sequences run 1..N and match the
index). A delay RTD does give on the call or the trip is used as given. It is for
the bus's *own* trip (the row's trip, which may be a known one, never a guess),
and null when the prediction names another bus, the feed is older than five
minutes, the trip is cancelled, prediction and schedule are more than six hours
apart, or there is no schedule: never a guess. The TripUpdate feed is read at most
every 15 s, shared with inference.

**Route table.** One field, `routes`, on the first snapshot of an `?all=1` socket
and on each full snapshot after (every 30th update, so a change reaches a page
within minutes; the table itself changes only when the map's data is rebuilt):
`{ columns, rows }`, columns `id, shortName, longName, routeType, mode, kind, of`.
It lists every route id a row can carry: the GTFS routes under the id the vehicle
feeds use (`"C"`, not `"101C"`), with their GTFS short and long names and
`route_type`; `mode` is `rail` (types 0-2), `bus` (3), `ferry`, `cable`,
`gondola`, `funicular` or `other`. `kind` is `""`, `"alias"` (GraphQL's upper-case
short name where it differs from the id, e.g. `BOUND`, with `of` the real id,
`BOND`) or `"loop-extra"` (the division ids such as `MLX`, long name "MOG Loop
Extra"; the divisions are RTD's own naming, in `live/src/loop-extra.json`, since
no feed carries them). It is built by `scripts/lib/trip-inference-index.mjs` from
the GTFS `npm run build:data` already downloads (`gtfsRoutes` in the bundled
index), so it follows every rebuild. **No colours**: colour is each page's own
display choice. Bustang routes (CDOT's separate GTFS, not in RTD's) are not in the
table.

Cost: the added work on the vehicle cycle itself is the row columns, 0.4 ms per
700-row cycle (bounding boxes keep the polygon maths to the few buses near a yard).
Everything else runs after the cycle is sent. The TripUpdate decode (about 20 ms) now
happens every 15 s while a page is connected, rather than every 30 s while an `?all=1`
page was.

## Fault reports: the page reports its own faults (#305)

The continuous map watches itself while it moves and posts at most one
report per kind per page load (`public/js/sheets/faults.js`, beside the
map in `main.js`; `?faults=off` in the address, or the `__rtdFaultsOff`
flag set before the page loads, turns it off entirely, and the map is then
exactly as it was). Scripted checks that open the live or preview site set
that flag through `qa/lib/faults.mjs`, so a test browser's failed request
never pages Chris (#1183); checks of fault reporting itself keep it on
against the local stub. The kinds are `transit-gap` (the
#304 rule: base map drawn, no `rail-*`/`bus-*` transit, sampled on render
frames while the camera moves, sustained over 3 frames), `tile-failed` and `tile-slow` (a tile
request that fails or takes over 3 s), `data-failed` (a data file's request
fails: the report names the file, such as `data/departures/index.json`),
`js-error` (a JavaScript error or
unhandled rejection; only the error's name is sent), and `stall` (the
camera moved but no frame arrived for 5 s). A report carries only: the
kind, zoom, centre (rounded to 3 decimals), the drawing, tiles loaded
and pending, theme, viewport size, the browser family (Chrome, Safari,
Firefox, Edge, Samsung, Opera or other — never the full user agent), the
build commit from `/deploy-manifest.json`, and for tile and data kinds a short
detail (the file's last path parts) and duration; the alert text names that
file. No personal data, no
IP address (the collector buckets its rate limit by a hash of the
address and never stores it), no cookies, no message text.

Reports go to `/faults`, a Pages Function forwarding to the LiveRoom
object beside the Live relay (`live/src/faults.mjs`), which allowlist-
validates (4 KiB cap), dedupes by kind and build, rate-limits per
reporter, and keeps reports for 14 days (at most 200) so one can be
pinned as a find in `qa/recall/finds.json` on its build. A kind seen for
the first time, or a burst of 8 in 10 minutes, pushes the same Pushover
the Live watcher uses, at most once an hour. This serves Principle 1
(nothing a rider acts on is wrong — a silent fault is how wrongness
would otherwise go unheard) and changes nothing on the map (Principle
5: the watcher draws nothing and adds no marks).

What each feed is used for:

| Feed | Used for |
|---|---|
| VehiclePosition | Vehicles on the map, with heading and occupancy |
| TripUpdate | Predicted departures in stop and station panels (built 2026-11-27, below), and how late a vehicle is |
| Alerts | Alert marks on the map, and alert text in panels |

**Predictions for a card's stops.** A page with only a stop's or a
station's card open connects as a card (`/live/stream?for=card`) and says
which stops it shows (`{"watch": [...]}`, at most 40). It is sent those
stops' predictions and nothing else (`kind: "stops"`): each call's trip,
time and route, and the trips RTD says will skip the stop. It is not sent
the vehicles. The object asks RTD for `TripUpdate.pb` only while some card
is watching a stop, at most once a poll, and reads it into memory, not
storage (it is 340 KB). A feed it cannot read is said (`problem`), never
sent as empty predictions. An empty watch list means the card closed; when
no card watches and nobody has Live on, polling stops as before. Vehicle
positions are asked for only while someone has Live on, not for cards.

The page listens only while Live is on and the tab is visible; a hidden tab
closes its socket and reconnects, getting the current state at once, when it's
looked at again. A dropped connection is reopened with a growing wait, up to
half a minute, spread so a relay restart isn't met by every page at once.
Predictions (TripUpdate) are not relayed yet; they will be asked for per stop
over the same socket while a stop or station panel is open. Vehicles jump
to each update, updates landing while the map moves too; there is no movement
between reports ("Smooth in use"). A vehicle whose own
report is more than two minutes old is not drawn, and when the newest feed the
relay has is that old, Live says positions aren't loading and shows the map
without them. A departure is called live only when it comes from a prediction.
Otherwise it's scheduled, and looks it.

## Addresses

Street-address search uses Photon (`photon.komoot.io`), an OpenStreetMap
geocoder that allows cross-site requests, limited to the Denver region. RTD's
own address layer covers only RTD facilities.

---

This page is the "Data" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#data).
