**In short:** four drawing rules serve the principles: trains in color, buses
in ink; name what can be read as named; every mark earns its place; no name
covers a line.

Four rules shape the drawing, and each serves one of the numbered principles
at the top of this document (see ["Principles"](Principles)): trains in color, buses in ink
serves 3, so frequency and mode read at a glance; name what can be read as
named serves 4; every mark earns its place serves 5; and no name covers a
line serves 3, since the lines carry how often service comes and a name can
move where a line can't.

The V2 principle: **trains in color, buses in ink.** Rail is the only color
on the map, so a rail line can be found at a glance. Buses are drawn in a
single dark ink, and how often they come is shown by weight and darkness.
Everything else (streets, parks, water, labels) steps back.

The second principle is **name what can be read as named**. A label is on
the map only where a reader can tell at a glance which line or place it
belongs to (Imhof's second aim, ["Where the labeling rules come from"](Map-design#where-the-labeling-rules-come-from),
below):

- Rail carries its letter along the line, on the line itself, at least once
  a screen. Only below zoom 9.75, where there are no letters along the lines
  yet, the letter sits at each end instead: both at once said the same thing
  twice. The letter is the whole label: where a line goes is in the key, the
  Lines list and the line's panel, not on the map.
- Buses carry their routes beside the street, from zoom 12 (Chris,
  2026-11-10: the map must show which route is which, without a tap, at the
  zoom where a rider is choosing a bus). The list names every route on that
  street, so it is tied to one street, not to one line picked out of the
  lines sharing it; from zoom 14 the street's name may lead the list. Three
  earlier schemes that tried to tie a number to one line came off the map
  (see ["Bus routes"](Map-design#bus-routes), "Numbers"). Below zoom 12 a tap says which route it
  is: no number is better than one that can't be read as named. The lines'
  weight says how often a bus comes at every zoom.
- A station's name sits within about two ems of its mark, or isn't drawn at
  that zoom. The one exception is the hub where most lines end (Union
  Station), whose name may go further out until every station is named.

The earlier form of this principle, "name what you draw" (every line
identified at the zoom where it appears), put numbers on the bus lines from
2026-11-02 to 2026-11-06. They were read but not understood, which is a
label failing at its one job.

The third is **every mark earns its place**. A label is on the map at a
given zoom because someone looking at that much of the city needs it, not
because there's empty map to put it in. The test for each one: would a rider
miss it? If not, it waits for the zoom where they would. Applied
2026-11-06, after the phone's opening view named four stations on the empty
north end of the N line and almost none downtown, repeated each line's
letter three or four times, and set town names where they read as stations:

- **A label's side is chosen once across the drawings (#331).** The build
  records the sides each drawing can actually set — for a station name, a route
  list and a street name alike — and chooses one side for the label's whole
  life, then records any forced change with its reason. Where the wider
  drawing's place is still clear on that side, it is kept, so a name does not
  cover its own line letters.
- **Station names go to the ends of the lines.** Until zoom 11 the only
  stations named are where a rail line ends (the build marks them, `end`;
  Union Station among them), the station with the most routes first: at
  the metro zooms the question is where the trains go. The first rule,
  naming the stations where six or more routes meet (bus routes counted),
  was dropped the same day it was applied: on Chris's phone it named
  Decatur-Federal, Alameda, I-25 / Broadway, Englewood and Olde Town Arvada
  and left Union Station and every line's end bare, which read as a random
  handful, because the count is of lines a reader can't see at that zoom.
  Union Station, where more lines end than get a sign (`hub`), is the one
  name these zooms must have and the one with the least room beside it,
  so until 11 its name alone may sit further out, in the first clear space
  around the knot of lines. Every station is named from 11, the busiest
  first. Every station can be tapped at any zoom.
- **A line's letter is in every phone view of it, and never three times in one.**
  A phone view is 390 x 844. Two copies of one line's letter are kept out of a
  box just under half that each way (380 x 422 px at the drawing's own zoom),
  so a gap between copies is under the view's span: wherever a rider looks at a
  line, a letter is in the view. Two such gaps cannot both fit a view, so a
  view holds at most two copies; a third is refused outright, because a bend
  can let three pass the pair rule. Two copies is the calm cost accepted:
  Principle 1 (a rider can name the line) is above Principle 5 (no repeat)
  (#951). Until 2026-11-06 a line alone was lettered every 200 px, which put
  three C's on one phone screen; to 2026-11-07 every 700 px, which was 990 px
  at the far end of each zoom and left the W and T crossing a phone with no
  letter; then 190 to 420 px by drawing, which repeated the same letter up to
  five times in a view. The build places them (see "Rail bullets").
- **Places are named by cities until zoom 11.** Towns and villages start
  there, in the same small capitals as cities, so a place name is never
  taken for a station.
- **FlexRide zones start at zoom 11.** Further out their outlines are boxes
  around nothing and read as city limits.
- **Highway numbers:** until zoom 11, only the main Interstates (one or two
  digits). Spurs (I-270) and US routes start at 11.
- **A button shows only while it does something.** "Whole network" hides
  while the whole network is on screen.

The fourth is **no name covers a line**. The lines are what the map is of,
and a name can sit a little to one side where a line can't. Chris asked for
this 2026-11-06 ("Aurora could go a little further down ... to avoid sitting
on top of the 15"). How it works (`public/js/basemap.js`, "keep-out"
layers):

- Every rail and bus line that is drawn takes up its own room, and names
  are placed after it. Only what names a line sits on it: a rail letter or a
  bus number.
- Rail and the frequent buses are kept clear at every zoom. The lighter bus
  lines are kept clear from zoom 11.5: further out they are closer together
  than a word is long, so a name that had to clear them all would have
  nowhere to go.
- A name whose own point is taken moves to the nearest clear spot, up to
  3.4 em away (a city, town, neighborhood, landmark, airport or water name).
  If there is none, the name isn't drawn at that zoom: a line is worth more
  than a place's name. Today DENVER and AURORA are not drawn in the phone's
  "Whole network" view or a laptop's opening view for this reason.
- Street names sit beside their street, never on it, at every zoom. A name
  is only drawn on a stretch no bus line crosses, so most main streets get
  their name from about zoom 13.5.
- One exception: a station's name stays off rail and the frequent buses but
  can cross a lighter bus line. Downtown those are a block apart, and a
  station with no name is worse than a name across one of them.
- Highway shields give way to lines like any other name.

## Where the labeling rules come from

Chris, 2026-11-06, after the bus numbers came off: "there have to be best
practices that should inform what these rules should be." There are, and
the rules above are checked against them. What the literature settles, and
what it leaves to us:

- **Imhof's three aims** (1962, 1975), which every later placement rule is
  built on: names should be legible, easily associated with the features
  they describe, and should not overlap other map content, in that order of
  priority; and "names should not be evenly dispersed over the map, nor
  should names be densely clustered." The bus pills failed the second aim
  (a row of numbers beside a gray street belonged to nothing a reader could
  see); three C's on one screen failed the third and the density rule. So:
  a label that can't be unambiguously associated with its line is dropped,
  not nudged, and no name covers a line.
- **Point labels** (Imhof; Brewer, *Designing Better Maps*; Penn State's
  ranking of positions): up and to the right first, then the other corners,
  then the sides; "as close as possible to their symbols without touching
  them"; a point beside a line takes its label on the point's side. So:
  station names sit in the corners first, the name's nearest corner at most
  1.4 ems across and 1.4 down from the station (under two ems, about 25 px
  at zoom 14), and a name that would have to go further isn't drawn. The
  hub's name keeps the same distance, but is placed first, before every
  other name and before the frequent buses claim their room, because at the
  metro zooms the map must have it: it stays off rail and may cross a bus
  line. From zoom 15 there is room, and it stays off rail and the frequent
  buses like every other name, with one more ring (1.8 ems) to find its
  place in: the lines end at the hub's mark, so the ground past their end is
  on no line. (Until 2026-11-07 it could go six ems out and sat a quarter of a
  phone's width from the knot, in empty space.)
- **Line labels** (Imhof): follow the line; if repeated, the copies are
  evenly spaced; on long lines in dense networks a label "may be repeated
  occasionally," and "too much repetition can be overwhelming." So: a
  letter at least once a screen, evenly, on shared track at the same rate
  per line as alone.
- **A list with no spaced place** (#321): where spacing leaves a run
  homeless, its list may still be set grown along its stretch, only where
  the figures' stretch carries every route it names, clear of neighbouring
  lists' figures and of station-name ink (Principles 1 and 4 over 5). The
  page lets those tagged lists stand over padding alone; every other list
  keeps off. Measured on RTD's data (2026-12-14): 15 lists gained at
  zoom 12 and none lost, the Nine Mile list among them.
- **Transit maps name their termini** ("Route termini should be clearly
  marked, especially if trains or buses refer to those endpoints on their
  signboards," Railway Technology on transit map design; Nöllenburg & Wolff
  2011 make non-overlapping station labels a hard constraint and prefer
  horizontal labels kept to one side of a line). So: at the metro zooms the
  stations named are the ends of the lines and the hub, and they win every
  collision; every station from zoom 11, which is also where Mapbox Streets
  begins its transit stop labels.
- **Frequency maps are read by tracing lines** (Walker; TriMet's 2015 map,
  whose base labels are a brown close to the background; Spokane's). Walker
  on his own Seattle map: "I try to keep the labels to a minimum, sufficient
  to connect the dots." So: labels exist to connect dots (which line, where
  it ends, where am I), not to annotate every stretch.
- **Bus numbers work only with an unambiguous line.** Halifax's redesign
  draws one black line per street with one box of numbers for it; the
  Glasgow taxonomy of bus maps notes that numbers beside lines make readers
  "read the number above each line to tell routes apart," which only works
  when each number has its own line; a 2021 study (MDPI, IJGI 11(6):338)
  found map-style bus layouts impose more cognitive load than linear ones.
  Our pills sat on streets shared by two to four routes of different tiers,
  the known-bad case. So: numbers only where each is tied to
  one line or one street — Halifax's one line and one box per street is the
  form the sources support, and ours, beside each bus street from zoom 12.
- **Density by zoom** is an industry convention, not a measured rule: Mapbox
  tiers its data by zoom and shows transit stops from 11; the Google and
  Apple transit patents keep line colors at every zoom and hold station
  detail for high zooms. No source gives a tested spacing for repeated
  labels or a tested zoom for bus numbers, so those numbers (700 px, zoom
  11) are ours, and are judged on the fixed phone views below.

What the literature does not have: a controlled test of where route numbers
belong on a street-geography bus map, and a public TfL standard for bus
maps (its published standards cover line diagrams and stop graphics).

**How a label change is judged.** Before and after, the same four phone
views (390 × 844, dark where the night screenshots came from): the metro at
10.5 over downtown, the west side at 10.7, the south at 10.2, downtown at
14.3 (`node views.cjs` in the session scratchpad takes them headless). The
change gets a file in docs/decisions/ that says what the views showed.

## Hierarchy (strongest to quietest)

1. Rail lines, in their official hues, always heavier than any bus, with a
   white casing
2. Bus streets, by how often a bus comes along them with every route
   counted: the busiest (every 10 minutes or better) in full ink, as wide
   as or wider than rail close in, but under it and in no hue
3. Stations and Park-n-Rides
4. In Live, vehicles and alert marks
5. Quieter bus streets, lighter and thinner by class, and part-time routes
   dashed or dotted
6. FlexRide zones, as a light hatch with a dashed edge
7. Lines not running at the time shown, as faint hairlines
8. Basemap: streets, water, parks, labels, the same inside RTD's district
   and out, to the edge of the pannable rectangle

## Basemap

Our own style on OpenFreeMap's vector tiles (`public/js/basemap.js`), not
Positron with tweaks. Its colors are quiet (pale cool-gray land, soft blue
water, white streets with light casings) so the network leads. Its words
carry the sense of place:

- **Street names** on main streets from zoom 12, darker than the rest, so you
  can find an intersection; smaller streets from 14.5. They sit beside the
  street rather than on it (1.3 em off, 1.45 em by zoom 17), so they don't
  cover the bus line down its middle, and are drawn only where no line
  crosses them (see "no name covers a line"). In practice most main streets
  are named from about zoom 13.5.
- **Interstate and US highway numbers** in quiet gray shields: the main
  Interstates from zoom 8.5, spurs and US routes from 11
  ("east of I-25" is how people say where they are). The shield shape keeps
  them from being read as bus route numbers. A shield never sits on a bus
  line that is drawn, at any zoom: a bus route that runs up a highway
  would wear that highway's number, and a bus line with a shield on it
  reads as the highway. So where buses run on a highway, its shield gives
  way to them (I-25 through central Denver has none from 10; US 6, I-76,
  I-270 and US 285 none at 11 over the metro, where they had three to
  five a phone screen). From 11.5 the lighter bus lines' own room does
  this, as for every name; below it, copies of that room are placed just
  before the shields and street names and hold back only those. Interstates have their own
  shield and fade out from 14.5 to 15. US highways have a notched US-route
  shield, so "40" on Colfax doesn't read as a bus tag, and fade out from 13
  to 13.5. State highway numbers are not drawn.
- **Neighborhood names** in plain sentence case, from zoom 12. A place whose
  name is a served station's label (the Union Station neighbourhood, the
  Central Park suburb) is left out: the map reads the served stations'
  own labels from `data/stations.geojson` when it loads and passes them to
  the basemap's place layer, so a place never reads as a second name for the
  station (from 2026-11-08; nothing is written down about any one place).
  **City names**,
  and town names from zoom 11, in
  small, letter-spaced capitals in the same quiet gray, the convention for a
  name that covers an area rather than marks a point, so "DENVER" reads as
  background and not as a place to tap. At every zoom a city name gives way
  to the lines, stations and station names, and is set beside its point (up
  to 3.4 em off) rather than on the lines that meet there; with nowhere
  clear that near, it isn't drawn (see "no name covers a line"). City names
  fade out from 12.5 to 13.5 and town names from 13.5 to 14.5 (the "Denver"
  label used to sit on Colfax and Broadway through 14.5).
- **Water names** skip intermittent water bodies (this removed an
  OpenStreetMap joke name on a gravel pit).
- **Street level, zoom 15 and up (#387).** Street names are bold, 12 to 14 px
  and brighter from the drawing that serves zoom 15 (zoom 14's is as it was), so the streets around a stop read at a glance (they still sit
  beside their street and give way to line labels and station names). A bus
  stop shows the way its buses go with a mark ahead of its ring, along the
  street it sits on. The direction is GTFS's: the way the trips that call there
  go (the build, `travelDirections`); a stop where they disagree (a terminal, a
  loop), or that is on no street, has no mark, not a guess. The build then
  takes the street's way at the stop, the end the buses face. Landmarks are RTD's own
  list (the Experience's search layer, `RTD_Search_Layers`), names only in a
  warm italic, placed after every other name so each gives way to the rest: the build drops those
  the map already names as stations or facilities and doubles, ranks the rest
  by the bus stops within 250 m, and shows the best-served third from zoom 15,
  the next from 16 and the rest from 17.
- **Landmarks people give directions by** from zoom 14: hospitals, campuses,
  stadiums, museums, theaters, libraries, city halls, and the larger parks
  (parks in green italics). Names only, no icons.
- **Landmark grounds** are tinted, both themes: a hospital's, a campus's or a
  stadium's grounds, and the airport, in a pale warm wash. Which grounds count
  is a rule over OpenStreetMap's tags, not a list of places: an OpenMapTiles
  `landuse` area whose class is `hospital`, `university`, `college` or
  `stadium`, or an `aeroway` area whose class is `aerodrome` (the airport). A
  new or renamed place RTD serves is picked up the next time the ground tiles
  are rebuilt. The wash stays close to the land's lightness, so a transit line
  drawn over it keeps its 3:1 contrast.
- **Buildings** from zoom 16: only the major ones. Ordinary building outlines
  are dropped; what stays are the buildings tall enough to be points of
  reference — a `render_height` of 24 m or more, OpenMapTiles' reading of OSM's
  `height`/`building:levels` tags. Nothing names a building: a new tower shows
  on the next tile rebuild.
- **Relief** for the foothills, soft hillshade from free elevation tiles,
  because "the mountains are west" is how the region orients itself. It loads
  after the network so it never delays it. **Planned:** no hillshade layer
  exists in the build or style yet; the classic map's hillshade is not ported.

It drops what competes with transit: basemap railways (they look like RTD's
lines), POI icons, road colors, and ordinary building outlines.

## Rail line colors

Each line's hue comes from GTFS `route_color` on every build. Several
official colors are too light to see against a light map: a map line needs a
contrast of at least 3:1 against the land color, and today A (1.85), G (1.67),
R (1.45), C (2.07) and W (2.94) fall short. White letters on the A, G and C
bullets fail too (2.06, 1.86 and 2.30).

So each line keeps its official color as its fill, and gets a thin outline in
a darker shade of the same hue (OKLab lightness × 0.72, and never under 3:1
against the land). The outline gives the contrast; the fill keeps the brand.
Darkening the fills themselves was tried first and failed: G and C both turned
the same brown and R went olive. Each bullet's letter is white or ink,
whichever has more contrast. A new line with a light color is handled the
same way, in the browser (`public/js/color.js`). Current official values, for
reference:

| Line | Official | Line | Official |
|---|---|---|---|
| A | `#57C1E9` | N | `#9F26B5` |
| B | `#4E9D2D` | R | `#C4D600` |
| C | `#F79239` | T | `#B71318` |
| D | `#008348` | W | `#009DAA` |
| E | `#552683` | G | `#F6B221` |

Some lines are close in color (B and D, E and N). Rail is never identified by
color alone: every line carries its letter in a round bullet, along the line
from zoom 9.75 and at each end below it (see ["Symbols"](Map-design#symbols)).

## Rail frequency

Rail stays heavier than any bus at every tier. 15-minute rail is full width;
30- and 60-minute rail is a step thinner; rail with only a few trips or
rush-hour trips is dashed and drawn *beneath* full-service rail, so on shared
track the line that actually runs wins. The exact weights are settled on
screen in V2 step 3.

## Stations

| State | How it's drawn |
|---|---|
| Served | no mark below zoom 9 (stations a few pixels apart read as noise); from 9 to 10.25 a small tick across the track, or a dot (see "From far out"); from 11 a white capsule with an ink edge laid across the track, as wide as the lines it serves and half a line's pitch past each of them, so it crosses every line that stops there and never reaches one that passes without stopping (a circle where one line stops), turned to the track's direction, crossfading with the tick from 10.25 to 11. The hub has a ring from 9.75 |
| Returning | hollow gray ring and gray label, both from zoom 13. Panel: "Trains return Nov 23" |
| No current service | hollow gray ring and gray label, both from zoom 13. Panel: "No train service right now" |

The state comes from GTFS on every build (see "Station service"), so stations
that lose or regain trains change on their own. The key shows the gray
station only when at least one station is unserved.

**From far out (zoom 9 to 11).** One mark per cluster of stations, square
to the lines it spans, and one mark that says "this is where the lines
meet". The build decides each station's mark from the drawn track
(`scripts/lib/stationmarks.mjs`, with `test/stationmarks.test.mjs`), so a new
station, line or split needs no change:

- *The tick spans its lines only where they run together.* A tick is turned
  across the lines it serves only if, for the tick's own length either way
  along the track, the lines stay the same distance apart as drawn (within
  a pixel), checked at zooms 9, 10 and 11. Where they part within that
  length (a split, a line easing out of a pack) the station is a dot
  instead. The tick is turned to the track's direction over that whole
  stretch, not at the one point the station stands on, so on a bend it isn't
  crooked. On RTD's network today this makes Pecos Junction (B and G part
  there), Auraria West, Empower Field, I-25 / Broadway, Alameda,
  Belleview and RidgeGate Parkway dots; 41st / Fox, where B and G still
  run together, a tick square to both.
- *Stations too close to tell apart collapse to the strongest.* A station
  waits (`tickFrom`, in quarter zooms) until it is the longer mark's length
  plus 4 px from every stronger station along the track. Stronger is more
  lines, then the hub, then more routes. A station waits only for one that
  every one of its lines also stops at, and the end of a line never waits,
  so no line loses its mark where it stops alone or where it ends. Every
  station has its mark again from 11, with the capsules.
- *The hub has a ring.* The place where the most lines meet (`meet`; Union
  Station) is found from the data, not named. From 9.75, where its name and
  the lines' letters arrive, it is drawn as a ring as wide as a tick across
  its lines plus 12 px of the widest zoom (about 17 px at 10), not turned,
  since lines leave it every way. Nothing else is a ring that size. It
  crossfades into its capsule from 10.25 to 11, as ticks do.
- *Edges are drawn for the size they're seen at.* Station marks are drawn at
  the widest zoom's spacing and scaled with the lines, to under half size at
  9. A tick's edge is 1.1 px before scaling (about half a pixel at 9 to 11),
  a capsule's 1.5 (0.8 px at 11, 1.5 at 16), the ring's 2.6. At 1.6 px on a
  6 to 8 px tick, the edge was most of the mark, and a dark-mode tick (dark
  fill, light edge) read as a light pill. Ticks across lines are 10 px
  before scaling (5 at zoom 10), a dot 8.

**Platform groups.** A station whose lines stop in places too far apart for
one mark gets a mark at each group, joined to the station's own mark by a row
of dots, the walk between them. Union Station is the one place this happens: its light rail ends on the
west side and its four commuter lines end 273 m east, where RTD's single point
for the station cannot stand for them. The build finds the groups from the
GTFS child stops it already collects under each station (`parent_station`) and
knows nothing about a station, a platform or a line
(`scripts/lib/platforms.mjs`, with `test/platforms.test.mjs`):

- *One group or two.* Child stops up to 100 m apart are one place whatever
  lines call there, since two sides of one platform are one platform. Up to
  250 m apart they are one place when a line calls at both, since RTD puts a
  line's two directions' platforms up to 200 m apart along the street. Beyond
  that, or at that distance with no line in common, they are two. A stop
  between two others makes one group of all three, so a long platform is not
  split in two.
- *One group or two, by track.* Lines of one place whose drawn tracks are
  more than 20 m apart where they stop are two groups (`splitByTrack`): one
  mark can't stand across both tracks, and the line left out ran past the
  station with no mark on it. Peoria is the case: R ends at its own platform
  and A passes 30 m north. Lines that share track are drawn on one path and
  are never split.
- *Where a group's mark goes.* In this order. (1) In line with the hall:
  where a bus terminal's hall lies between a station's groups, the marks
  stand where the hall's long axis crosses each group's track beside its
  stops (`walkAxis`; the axis is carried 80 m past each end of the hall, and
  a hall counts when it is at least twice as long as it is wide), so the two
  marks, the walk between them and the hall are one straight line. Union
  Station's two marks are at the two ends of its bus concourse, and the walk
  runs down the middle of it. The marks used to stand at the lines' ends,
  one at the north end of the light-rail platform and one at the south end
  of the train hall, and the walk between them ran at an angle across the
  hall: "you would never draw it that way if you were just drawing this by
  hand". A mark on the walk lies along it, not exactly across its own lines,
  when the two are within 25 degrees (`alongWalk`), so the marks at the two
  ends of the walk are parallel and in one line with it; the light rail
  comes in 14 degrees off square to the concourse, and its mark was tilted
  that much against the other. (2) At the lines' end, where every line of the group ends there, so
  each runs the length of its platform and ends at the mark. (3) Abreast of
  the station's own mark, where the platform reaches that far (within 40 m of
  one of the group's stops), so two marks of one station stand side by side
  (Peoria). (4) Otherwise on the track beside the group's stops, and only
  when the stops are nowhere near the drawn track at the lines' ends, so it
  never stands in the air. A line that ends at the group ends at its mark
  (`endAtMarks`), never past it. It is a station mark like any other, the
  same image at the same size, turned across its lines, as wide as the lines
  that stop there, so a group reads as a station, not a new kind of thing.
- *When it comes.* A group whose lines run on through waits until its mark
  clears the station's own (`clearFrom`), so a group a few metres from the
  station never doubles it, and a group that never clears gets no mark. A
  group its lines end at does not wait: the lines end at its mark, and with
  the mark held back they ended at nothing (the light rail at Union Station
  at zoom 13). It is marked from zoom 11, where stations become capsules, and
  overlaps the station's own mark until it is clear of it; further out the
  hub's ring stands for both. `tickFrom` is a whole zoom, and the map shows
  the mark by a filter on it: a paint property that reads both the zoom and
  the feature is worked out at whole zooms and blended between, so a mark
  due at 13 was nothing at 13 and a ghost until 14. The mark and the walk
  take their room before any station's name, the hub's included, which sat
  on the second mark. The station's own mark stands for the group its point
  is on, if it is on one.
- *One station.* A row of dots from the station's mark to each group's, in
  the station's edge ink (dots 1.4 px across at zoom 10, 2 at 13 and 2.6 at
  16, a little over two dots apart), says the marks are one place and the way
  between them is on foot. It was a hairline at 55%, which read as a scratch
  across the blocks. No name sits on the dots (`keep-out-walk`). The name is
  still drawn once, on the station's own mark.

Union Station and Peoria have more than one group in RTD's feed today. The build
reports every station it marks at more than one group, so a change in RTD's
data shows in the build's output instead of going unnoticed. At zoom 15–16.6
Union Station's line letters stay in one row per group rather than one
combined row (Chris, 2026-12-14, #584; `docs/decisions/2026-12-14-584.md`).

**The station's real shape.** A station is a place with a building, platforms
and a roof, and at the zooms where it is bigger than a mark the map draws
those, from OpenStreetMap, at build time (`scripts/lib/structures.mjs`, with
`test/structures.test.mjs`). Nothing about a station is written down: the
build asks OSM for the box around the station's own platform stops and picks
the shapes by tag and by where those stops are, so a station RTD adds, moves
or loses draws itself.

- *A platform* is a `railway=platform` area holding or touching one of the
  station's platform stops. A platform tagged `public_transport=no` is not
  one (Track 3 at Union Station, out of service).
- *A canopy* is a `building=roof`, `man_made=canopy` or `amenity=shelter`
  area over a platform, and *the station building* is a
  `building=train_station` area touching one. A block that happens to be
  called "... Union Station", such as an apartment tower or an office, carries
  none of these tags and is never drawn: the match is on tags and stops, never
  names.
- *Lines run the platform's length.* Where a line ends at a station whose
  platforms OSM draws, it runs along the platform it stops at to the
  platform's real end, instead of stopping at RTD's single point
  (`extendLineToPlatforms`). At Union Station that fills the train hall with
  A, B, G and N and the light-rail platforms with C, E and W. A station with
  no platform in OSM is left exactly where RTD's data puts it.
  The line runs on parallel to its platform, from where it meets it, to
  abreast of the platform's far end (`platformEndFor`). Bent toward the
  platform's middle line it kinked just before its mark; carried straight on
  along its own bearing it drifted across the platform, where RTD's line
  comes in a few degrees off it (the airport, 4 degrees over 120 m: "not
  parallel with the platform which is obviously wrong"). A line that only
  crosses a platform (more than 30 degrees off it) is not turned along it.
- *Under the roof.* A roof at least 10 m wide and 600 m2 is a hall, not the
  awning along a platform: it is drawn like the station building (kind
  `hall`), whole, and where one stands over the end of the platform (its
  middle abreast of a point 5 to 60 m short of the lines' end) the station's
  mark is on the track abreast of the roof's middle and the lines end there.
  The airport's A line ends under its canopy, 15 m short of the buffers; run
  to the platform's very end it came out past the canopy's tip. The pale
  wash a canopy gets made a hall's roof paler than the building the basemap
  draws there, so it looked as if the roof had been taken away.
- *The mark is at the end of the line.* A train runs the whole platform it
  stops at and stops at its head end, so the platform's far end is the one
  away from the side the line came in on. A station a line ends at is marked
  there, at the line's end, one line or several, whether or not other lines
  run on through it: Westminster's mark is at the far end of its platform,
  and Lincoln's, where T ends and E and R run on, at the south end of its
  platform. Lines that end at a station from the same side end together, in
  one row (ends within 60 m of each other, `ROW_METERS` in the build), and
  the mark is drawn across the row. A mark left back at the stops had the
  line cut there, short of the platform drawn beside it, and the rest of the
  platform showed past the mark like the ghost of the line.
- *A line ends at its station's mark.* Where the mark stands short of the
  line's end all the same (a platform group's mark in line with a hall, see
  "Platform groups"), the line is cut where the mark crosses it (`endAtMarks`
  in `sharedtrack.mjs`), so no line runs on past the station it ends at. A
  piece wholly past the mark goes; an end with no mark of its line within
  150 m, or a mark more than 25 m off its track, is left as it is.
- *Nothing stands past the mark.* Where every line at a mark ends there, the
  station's platforms and the roofs over them are drawn only as far as the
  mark (`platformsToMarks`; 2 m past it, so they tuck under it), and one
  wholly past it is not drawn; the station building is left whole. A rail
  letter past the mark, on the side the line doesn't come from, is not drawn,
  nor one within 24 px of the mark at the zoom the letter comes in, which
  crowded it.
- *The station's point moves to its building.* A station whose OSM has a
  station building takes the platform group nearest that building as its own
  point (`geo.stations`), so its mark, its ring and its one name stand at the
  station's building and hall, not at whichever platform RTD's point fell on.
  Union Station's name is on the train hall and the historic building; the
  light-rail platforms carry a group mark joined to it by the transfer line.
- *Drawn quiet.* The building is a faint neutral fill with no outline, the
  same as a bus hall, so it never reads as a line round its block; the
  platforms are a step off the land; the canopy is the palest wash on the map,
  over them. Platforms and canopies arrive at zoom 14.2, where they are more
  than a smudge; the building from 13, with the halls. The roofs the build
  finds over the bus halls are in the same layer (`structures`), drawn the
  same way, and the Key has a row for platforms and their roof.

## Shared track

Where lines share track (today, for example, C, E and T in the south, and
A, B, G and N leaving Union Station), they are drawn as parallel lines, never
on top of each other. When trains return downtown, the loops run on one-way
couplets (California and Stout, Welton), so each direction is its own track:
the algorithm must treat a line's two directions on separate streets as one
line, not as two lines sharing a corridor.

**Reading right comes before matching the survey** (the Objective's "it
looks designed", applied to rail). RTD's geometry is exact: each line on its
own track, stopping at its own platform, drawn with a corner every hundred
meters or so. Drawn exactly, that looks wrong, and a rider reads the look.
So the build may nudge a line a little (tens of meters, never to another
street or past a station) where that makes the picture say what is true:
lines on the same track are one pack, lines that end at one station end
together, and track curves. By a rule in the build wherever the place is one
case of a pattern; a fix for one named place goes in the fixes file "Rule 1"
describes, never into the data. (Chris, 2026-11-06: "It's more important
that it visually
makes sense. And if that means nudging things a little bit so that they line
up properly, that's actually better (within reason).")

The build works this out from the geometry every time
(`scripts/lib/sharedtrack.mjs`):

1. Clean each line's path: drop spikes, a stretch that runs out and back
   over itself, and a sideways hop of a few meters between two tracks (RTD's
   T line had both at I-25 / Broadway, drawn as a blob). Then level the ends:
   lines whose ends are within 150 m of each other and run the same way
   (within 20 degrees) end at one station, at platforms staggered by a
   train's length. Each is carried on to where the furthest of them stops,
   square across the track, so the ends line up. No line is cut short. At
   Union Station the N was drawn about 75 m short of the A, and B and G
   about 7 m short. Lines that end facing each other (light rail and
   commuter rail at Union Station) are left alone.
2. Find where two or more lines run within 20 m of each other, point by point
   along each line. Sharing carries across: if C is within 20 m of E and E
   of T, all three share the track there, even where C and T are 25 m apart.
   Runs shorter than 200 m are smoothed away.
3. Group the shared runs into *places*: runs of the same set of lines that
   touch. The same lines can share track in more than one place.
4. Decide, for each pair of lines, which is on the left. Each place says
   which side each line leaves toward, measured over 1.2 km past each end.
   A pair is ordered once for all the places it runs through in a row, on
   what those places say together, so two lines never swap sides between one
   place and the next and never cross where a third joins or leaves (E and R
   stay side by side south of Lincoln, where the T ends).
4b. Order the whole network at once (issue #16, LOOM's idea from Bast,
   Brosi & Storandt 2018, reimplemented in `scripts/lib/lineorder.mjs`;
   the #15 benchmark found LOOM's exact ILP too slow for the build, so
   this is a deterministic hill-climb, not an ILP and not LOOM's code).
   Each place is a bundle (an edge), each handover between consecutive
   places along a line a node. From step 4's orders, moving one line to
   another position in one bundle is kept only when it lowers LOOM's
   penalty at that bundle's two ends: same-segment crossings x4, fork
   crossings x1, separations x3 for buses; rail runs 0 / 0 / 1, so on
   rail the pass may only remove separations and may never raise a
   crossing count. A line that ends at a place must sit outside the
   lines that run on past that end (the periphery, or no-stubs, rule);
   a move that stubs one between two running-on lines is refused
   outright. Buses draw one line per street today (["Bus routes"](Map-design#bus-routes)), so
   they carry no bundle order for this pass to climb and their street
   lists stay in number order by design; the 4 / 1 / 3 weights are in
   `lineorder.mjs` for any future bus bundle, and the airport pair
   (#346) keeps its fixed side. The build logs the penalty before and
   after (`rail line ordering: ...`); on RTD's network at the time of
   writing that is same-segment 0 -> 0, fork 0 -> 0, separations
   0 -> 0, periphery 4 -> 0 in 3 moves and a few milliseconds.
5. Point every shared piece the same way, and save each line's slot in its
   place. The map turns the slot into an on-screen offset that stays the
   same width at every zoom.
6. Draw each place as one pack. Tracks side by side are anything from 0 to
   20 m apart (at Union Station B and G are on one, N and A on another 20 m
   away), so lines drawn on their own tracks, each a slot to the side, sat
   unevenly: two tight, a gap, two tight. Every line of a place is moved
   onto the middle of the place's tracks, where the slots space them evenly.
   A line that has started to leave counts for less and less toward the
   middle (from 20 m away to 40 m), so it doesn't pull the others after it.
   Where a line joins or leaves a pack, the piece with fewer lines swings
   between its own track and the pack's middle over 300 m, so the lines
   leave together and then part, with no sideways jump.
7. Round every line. Each point goes to the average of the path for 60 m
   either side, nearer path counting for more, so a corner in RTD's path, or
   one made by a line swinging into a pack, is drawn as a curve. A sharp
   corner is cut by a few meters. The ends of a line don't move.
8. Ease each line between slots. Where a line leaves others, it starts in
   the slot it had beside them and moves to its new one in steps of a
   thirty-second of a line's width (a sixteenth until 2026-11-11: at a phone's
   pixel density each step showed as a notch in the line's edge), over up to
   1.5 km, finishing before the next
   station, and over all of that room: the move used to finish as soon as
   the other lines were 250 m away, which at a junction where they turn
   sharply aside is within 300 m, and a slot sideways in 300 m is a kink at
   zoom 11 (10 px along, 6 across) that read as the line breaking (C south
   of I-25 / Broadway, where E and T turn east). Only the piece with fewer
   lines moves; lines still together stay put. So a line never steps sideways at a junction, and isn't drawn over
   another while their tracks are still close. The one exception is where
   the line that leaves does so by ending: a station's mark lies across the
   pack at that very place, so the lines that run on take their own places
   abreast of the end (`atLineEnds`), under the mark, and are straight on
   both sides of it. Eased over the next few hundred metres they bent away
   from the mark for no reason a reader could see (E and R south of Lincoln,
   C and E north of Alameda, where T ends: "they don't look straight",
   "jerky rather than clean and hand drawn"). The join check
   (`routeJoins`) allows a step abreast of another line's end.

9. Put the lines of a pack on one path (`aligned`). Steps 6 and 7 leave them
   up to a metre apart, most where one of them ends, and a metre is a pixel
   at zoom 16: one gap in a pack came out wider than the next (T beside E and
   R at Lincoln). Each line is moved onto the path of the lines before it, in
   the order of their names, where it shares their track: all the way within
   1 m, less and less out to 2.5 m. The lines are written to six decimals
   (0.1 m) and keep every point more than 0.1 m off the straight line past
   it; at five decimals and 0.5 m each line was rounded and thinned its own
   way. On RTD's network 2026-11-11 the mean distance between two lines'
   paths where they share track went from 0.36 m to 0.06 m, for 64 KB more
   rail data.

Checked on RTD's network 2026-11-06: no two joined pieces of a line differ by
more than a sixteenth of a width, and no two lines within 20 m of each other
are drawn less than 0.88 of a width apart. In the pack leaving Union Station
the four lines are within 0.8 m of one path all the way (they were up to
20 m apart). `test/sharedtrack.test.mjs` holds these rules on a made-up
network.

Where a line ends, it ends on a mark: at Union Station the four commuter
lines end 273 m from RTD's one point for the station, so the build marks their
platform group and joins it to the station's own mark (see "Platform groups"
under "Stations"). Nothing in the shared-track work treats the place
differently.

A new line, a rerouted line, or a new shared corridor is handled with no
changes. Never fix a corridor by hand-editing data or hiding a line, and
which lines share which track is a fact, never listed: improve the algorithm
first. (This is a studied problem; see LOOM by Bast, Brosi and Storandt.)
Where one place still draws badly, a visual fix for it may go in the fixes
file "Rule 1" describes, tied to RTD's data so it drops out when RTD changes
the place (#64). Geometry edits still need an applying build pass; the
register's first supported override is a station-name pin.

## Bus routes

**Each street a bus runs on is one line, and its width says how often a bus
comes along it, every route on it counted together.** Chris, 2026-11-08: "the
trunks are not gonna work... show the frequency of the section of road and
just have it scale up, so it's a single line but very thick". A downtown
street with twelve routes is one very thick line; a street with one hourly
route is a hairline; a route's own weight no longer exists on the map. The
build (`scripts/lib/streets.mjs`, from the per-stretch departures
`stretches.mjs` measures) does this:

- **One street graph from RTD's own lines** (#80). RTD draws its bus routes
  on one street network: routes that share a street share its line (on
  2026-11-10, where another route ran within 50 m of a route it was within
  1 m for 86% of the length; most of the rest is the two carriageways of a
  divided road, 12 to 24 m apart, each carrying every route on that road).
  So the build doesn't guess which routes run together: it joins RTD's
  lines where they meet. Vertices within 1.5 m are one node, a node lying
  on another line's segment splits it, and each edge between two nodes
  carries the route stretches drawn along it (`streetGraph`). A street is a
  run of edges with one set of stretches (route, tier and headway), through
  every node where that set goes straight on, so a crossing street doesn't
  cut it, and cut where a route joins or leaves (`runsOf`). Each street is
  drawn once, so nothing overlaps and nothing darkens: on RTD's line, or,
  for a divided road out to zoom 16, down the middle of its two
  carriageways (see "Readable geometry, on the street graph").
- A street's buses per hour are the rider's rate, not a sum: the weekday
  9am–3pm departures of every all-day route on it, merged each way along
  the street, the busier way counting (a one-way street has one). The gaps
  between the merged departures are the waits a rider can get, and the
  street is as fast as the gap that nine in ten gaps are at or under — the
  90th percentile, an hour over it (`rate`). The class is read from that
  wait rounded to whole minutes, the number the street's panel shows
  (`classOf`), so a 15-minute route whose stop times come out a few seconds
  over 15 is still "every 11 to 15". So the wait the map promises
  is a wait it keeps: evenly spaced buses give their plain headway, two
  every-30 routes that leave a minute apart stay "every 30" (nine waits in
  ten are the long gap), two that interleave are "every 15", and a bunch of
  four buses is one bunch, not four times the speed. Summing routes, and
  the interleaving rule of the corridor prototype (`feat/v2-finish`,
  `corridors.mjs`: routes add up only where the longest wait is at most 1.5
  times the combined median gap), were rejected because both credit a
  street with buses a rider cannot catch. The cost is honest: the top class
  is now rare, because a downtown street with 25 buses an hour over nine
  routes whose timetables leave holes of more than three minutes reads
  "every 4 to 5", which is what a rider there waits nine times in ten. A run has one set of routes, so its rate is read once, from each
  all-day route's measured cell nearest the run's middle on its own line
  (`stretches.mjs`), and a width can't flicker along a street.
- Part-time routes (rush hours, a few trips) are listed on the street but
  add nothing to its rate, and keep their own dashed and dotted lines.
- Six classes, each a width and a key row (`public/js/frequency.js`,
  `STREET_CLASSES`); discrete rather than continuous because the key must
  be able to name every width, and six steps of about 1.4 times are the
  most a reader can tell apart. Width grows about with the square root of
  frequency at the overview and faster close in, so the busiest downtown
  streets are unmistakable at 14 and up without swallowing the overview. A
  class that holds for under 200 m with the same routes, or one step from
  its neighbour where routes join one after another, takes its neighbour's
  class (`CLASS_MIN`), so a width doesn't flicker along a block.
- Each shared run carries its routes (`routes`, `n`, `bph`, `hw`, `cls`),
  so a tap on a street names every route along it and the highlight follows
  the open route through every street it uses.
- Streets meet at the graph's nodes: a branch starts on the trunk's own
  line where its route leaves it, at the same point the trunk's run ends,
  and street lines have round ends, so a turn shows no notch at its corner.
  A loose end whose own route has another line within 30 m ahead of it
  (within 60 degrees of the way it came in), or within 15 m in any
  direction (where the bus turns round), stops short of where its buses
  go: a gap in RTD's lines, or a terminal loop drawn open. A short edge
  joins it to that line (`closeGaps`). A street is simplified between
  junctions only, so a node where another line meets it (a branch, a
  part-time route's dashed line) stays exactly where it is and that line
  still meets the street. The build reports the loose ends
  left, and those within 30 m of their own route's line (`streetGraph` in
  meta.json): 4 and 2 before loops were tidied, and about 35 and 25 since
  (2026-11-11), most of them short ends at the Park-n-Ride or station they
  serve.
- **Strands.** From zoom 13.5, a hairline a shade off the ink runs along
  the inside of a shared street between each pair of routes, like the
  strands of a cable, so a reader can see that several routes run there
  without the street breaking into separate lines (Chris: "you can draw a
  very thin dividing line inside the line or something... you can indicate
  the fact that there are multiple lines without having to have like
  visibly separate lines"). No land shows between strands. A seam is drawn
  only where each strand would be at least 2.6 px wide at that zoom, so a
  four-route every-10 street gets its seams at 17, a two-route one at 14.
  Every route on the street has a strand, part-time ones too (`pt`, after
  the all-day ones), and a seam that bounds a part-time strand is dashed.
  Until the strands have room, a part-time route rides beside the street
  from 14, a dashed hairline a shade off the ink with 2.2 px of land between
  it and the street's edge (so it reads as a second line beside the first,
  not as the first line's edge), on a street at least 25 m long (on the few
  metres where a route turns round or two junctions nearly meet, a dash
  that short is a speck); the gap is measured from the street's edge
  at that zoom and grows with the strand, so the two never touch. Chris, on
  round three: "the dashed part-time strand rides the edge of the solid line
  instead of sitting beside it."
  Streets with more than six routes don't get strands (Chris: "something
  special on the places where there's just like too many lines to have a
  divider"): a core line a third of the width, in the strand color, runs
  down the middle instead, which says "many" without counting.

*One-way arrows*: the build marks a street `oneway` where departures one
way are no more than 15% of the other's, read once for the whole run, and
draws it the way its buses go (`streets.mjs`). A divided road drawn as
one line reads both carriageways' buses, so it is two way. Drawn as its
two carriageways (from zoom 16, or where the merge leaves a pair alone),
each reads one way but the road is two way: a one-way run with a twin (a
one-way run of one of its routes the other way, parallel and within 60 m,
the widest median the build treats as one road) carries no arrows. The page draws chevrons from
zoom 14 (`street-oneway` in `network.js`), about 300 px apart: one glyph at
one size on every street, a light chevron in the arrow tint cased in the
darkest street ink, so it reads inside a wide line and over a hairline
alike and two arrows never differ (round two's chevron-in-the-line and
arrowhead-on-a-hairline came in pairs of two sizes on 15th). None on a
one-way piece under 250 m, where it would sit at a junction. Two-way
streets have no arrows. The Key has a row for them.

*Readable geometry, on the street graph* (`streets.mjs`; #81, #82). RTD
draws each bus as driven: both carriageways of a divided road, round a
cloverleaf's circle, a lap round a block to turn back. Drawn as they are,
several routes doing that at one place are a knot (Chris, round two: "I
can't tell which bus goes which direction, where it's making turns"). The
graph is tidied once for every route on a street, so the streets still
meet (tidying each route's line alone, as round two did, left shared
streets that no longer met):

- *Divided roads* (`carriagewayCentres`): two lines 4 to 60 m apart,
  parallel within 20 degrees and square across, sharing three-quarters of
  their all-day routes (or the routes of one all on the other and each
  measured running both ways on both lines: routes that run up one
  carriageway only, as the 10, 16 and 20 do on Federal by Colfax, don't make
  it two roads), along 60% of an edge and 100 m in all, not
  measured running the same way (those are lanes), are one road. Each node
  moves halfway to the other carriageway and the lines are joined again,
  up to three times (a highway drawn as two carriageways and an express
  lane). The road is one two-way line out to zoom 16, smoothed to 8 m, and
  its two carriageways from 16 in, where one line would sit in the median
  off both (Chris, 2026-11-11). The build tags each street that differs
  between the two graphs `zoom: 'far'` or `'near'`; a street the same in
  both is drawn once at every zoom.
- *Ramps* (`simplifyLoops`): a stretch of one set of routes between two
  junctions, 2.5 times longer than the straight line between them, its
  ends within 100 m and no wider than 220 m, is the turn from one road to
  the other and is drawn straight. Where riders board on it (a bus stop
  within 30 m of it and more than 60 m from its ends) it stays as drawn:
  the bus leaves the street to stop there. The same rule at three times
  the straight way, ends within 300 m and reach within 500 m, where a
  frequent line (headway 20 minutes or better) uses the stretch, is a
  *lap* round the block: where nobody boards on it and no place is served
  by it, it is drawn straight; boarded or place-served, it stays as drawn. A *spur* (one
  loose end) under 300 m curling at least 1.6 times the straight way to a
  place it serves ends at the place along the spur; an ordinary L-turn
  and a spur nobody boards on stay as drawn. A ramp drawn straight across
  a concourse is the exception to "turns are drawn square": there is no
  street grid inside a bus concourse to be square to.
- *Loops*: a stretch that leaves a junction and comes back to it, no
  farther from it than 220 m, is a turn there. If riders board on it (a
  stop on it, or a station or Park-n-Ride within 60 m of it), it is the
  terminal loop of the station or Park-n-Ride within 250 m and becomes a
  short end, the shorter way round to its point nearest that place, so the
  line ends at the place; with no place near, at its stop farthest out. A
  short end that doubles back on the street it came along within 40 m (a
  barb) stops at the tip. A loop no rider boards on goes, and a stem under
  120 m with it. Not a stretch under 60 m (a street corner), nor a loop
  that is all of its line (a circulator).
- *Widths near stations*: a street's class holds into a station's junction,
  not just along a chain. The `CLASS_MIN` chain stops where more than two
  streets meet, which is exactly a station's junction, so within 250 m of a
  station or Park-n-Ride a piece under `CLASS_MIN` that shares a route and an
  endpoint with a neighbour one class stronger takes that neighbour's class,
  so the width doesn't step down at the place riders transfer. Only the class
  changes, and only toward a measured neighbour one step away; a long street
  keeps the frequency measured on it.
- Every count of the streets at a junction follows the graph as it is
  tidied (edges are emptied and added as ramps are drawn straight): counted
  from the graph as it first was, a ramp drawn straight was missed where it
  ended, and the street beyond it taken for a loop's stem and dropped.
- Gaps are closed before loops are tidied (a terminal loop RTD draws open
  is one), and again after, onto a line ahead only (a ramp whose circle
  went stops short of the road it led onto). Each pass that merges a divided
  road's two ways into one centre builds the graph again from RTD's pieces,
  so the graph is tidied again after every pass: a terminal loop a pass
  brings back is made a short end too (#102; the 120's loop at Eastlake /
  124th had come back as a spike).
- A street with only part-time routes is drawn from the graph too, as their
  dashed or dotted line (`n: 0`, `tier`), so it meets the streets it joins
  and moves with a divided road.

*Route accuracy* (`qa/accuracy.mjs`, `npm run check:accuracy`; #117): every
sheet's bus lines are checked against both of RTD's sources, its route layer
(the lines the sheets are drawn from) and its GTFS trip shapes. The two agree
to a metre (p99) for every route, so a difference between the map and either
is the map's. For each sheet the check reports pieces carrying a route on a
street it doesn't take, stretches of a route with no line carrying it, and how
far lines sit from their route, and fails on any fault. "Near" on a sheet is
what it draws as one street: the fold distance (`busMerge`) plus a street's
width plus 30 m. What a sheet may leave off or draw simpler, by design:
- a loop, ramp or divided road the street graph draws simpler (above), within
  250 m of the route's own street, on every sheet;
- a short end that leads nowhere, with a terminal loop too small to read as a
  ring drawn as the point where it meets its street, only while it is both
  under 25 px (a loop under 24 px across) and under 250 m on the ground
  (`busEndKeep`): a rider must see where the bus goes, so on sheets 1 and 2
  an end of 250 m or more is drawn however few pixels it is, and a ring is
  gathered to a point only while half round it is under 250 m. An end whose
  loop was drawn simpler is kept when a stop of its routes is within 320 m
  plus 250 m of it;
- a route's end led to its station's mark (within 110 m);
- two ways round a strip drawn as one street only where the way not drawn
  lies within the street drawn (the fold distance plus a street's width): a
  route is never drawn on another real street, even if keeping it on its
  own adds a small jog;
- a junction branch is kept when a shared connector and two different
  single-route legs would otherwise fold its route onto both legs, and both
  legs leave its own RTD source guide by more than 2.5 pixels; a missing guide
  leaves the ordinary strip rule unchanged. This guards the source-backed
  route 11 branch at Monaco/Leetsdale without applying a route or place rule;
- another branch is kept when both alternative streets are individually
  readable, exactly one end shares onward service with one alternative, and
  both alternatives leave the branch's source guide by more than 2.5 pixels.
  The test uses whole sides rather than how RTD cut them into edges; this
  protects the route 135 branch at Chambers/Quincy on zoom 10;
- one route's own branch is also kept where a leg of its three-sided junction
  is no longer than the slim-strip width plus one pixel: the branch lies
  within 2 pixels of its source guide, each of the two legs carries one other
  route and gets more than 2.5 pixels from that guide, and at most one end
  shares onward service with a leg. The branch is then held against the wider
  strips round the junction, and a leg route's single-route sides there may
  ease toward their source as below. This protects the route 135 branch at
  Chambers/Quincy and the route 11 branch along Mississippi at
  Monaco/Leetsdale on the widest drawing. The route 11 case is a recorded
  exception to source coverage: four neighbouring source samples (routes 10,
  3, 3L and PD) move just past the two-pixel tolerance, to at most 2.16
  pixels (decision log, 2026-12-04);
- one route's own branch is kept, not moved onto a chain of other streets,
  when it runs on none of the retained sides, those sides carry three distinct
  route sets (of one, two and two routes, one pair sharing none) and at least
  two sides leave the branch's source guide by more than 2.5 pixels. A
  neighboring single-route side may then move at most 0.15 pixels toward its
  own guide, only where no sampled point gets farther from it or drops out of
  two-pixel coverage. This protects the route 483 branch at Chambers/Pheasant
  Run on the widest drawing; the test is deliberately narrow because broader
  ones removed valid coverage elsewhere;
- a divided road drawn down its middle, and corners rounded within the fold
  distance. On sheet 4, 67% of drawn route lies on its street (within half
  its drawn width), 31% down the middle of a divided road and 2% rounded.
Anything else is a fault and is fixed at its cause, not allowed for here.

*Terminals* (`footprints.mjs`; `scripts/build-data.mjs`, `shortenAtHall`;
#82, #78): a terminal is where buses lay over — where RTD's lines end.
The build counts distinct bus lines whose GTFS last stop (either
direction, `lineEnds`) falls within 120 m of each bus-station facility
(class `BUS` or `STN`); at least three lines ending there makes it a
terminal candidate (`terminalCandidates`, `TERMINAL_MIN_LINES = 3`).
No name or drawing artefact (a dangling street end) decides it, so the
set moves with RTD's service, not with the drawing. A rail station
where buses end is not a bus terminal by this count: its shape is
already drawn as the station. Each candidate is
drawn as the hall its bus gates stand in, from
OpenStreetMap at build time (`terminalShapeOf`): its `amenity=bus_station`
hall, above or below ground; else the `public_transport=platform` +
`bus=yes` platforms at its gates; else the station building holding them;
else the building holding the most of its stops. A parking structure is
never the terminal, and at a rail station only a bus hall or bus platforms
are (the rail station is already the place). A hall above ground is a faint
fill with no edge (`bus-terminal`), one below ground a quieter fill a shade
under the land (`bus-terminal-under`; the paler wash it first had could
not be seen on the light map), from z13. A bus that boards in
a hall is drawn only as far as its edge: where its line comes to the hall,
goes away round the block and back (to and from the ramp), the stretch
between is the approach, not the route, and goes; and no line is drawn
through a hall. The halls are drawn beneath the bus lines, so a line ends
on its hall with its round end whole. A stop inside a hall is one of its
gates, shown from z17 (`stops-gate`); a stop within 80 m of a hall that no
drawn line comes within 30 m of (it stood on the approach) is shown with
the hall, not left as a dot beside nothing. Last build's halls stand in
for a station OSM doesn't answer for, with their stops marked as they
were: this folder's `terminals.geojson`, or on a fresh checkout (the daily
build) the published site's. The build says so in capitals and records it
(`halls` in meta.json: `drawn`, `fellBack`, `lost`), so OpenStreetMap not
answering never passes for a change in the place. A tap on a gate or a
stop over a hall opens that stop; elsewhere on the hall, its station. On 2026-11-11: Union Station Transit Center and Civic Center
(below ground) and Downtown Boulder.

Widths at zoom 9, 11, 13 and 16 in px, on the light ground (`#f5f3ef`,
`PALETTES.light.ground` in `public/js/sheets/style.js`); dark mode uses the
same steps from `PALETTES.dark`. A street's width is `busStreetWidth` from
`BUS_WIDTH` (style.js), and the build places lines at the same widths
(`busWide` in `scripts/lib/sheets.mjs`; `test/sheets.test.mjs` checks that the
two agree on the five sheets). Sizes run straight between the five sheets
(#155), so the columns are fractional sheet ids: z9 is 0.2 (a fifth of the way
from 8.75 to 10), z11 is 1.5, z13 is 2.5 and z16 is 4.

| Key row | Buses an hour | Ink | Width z9 / z11 / z13 / z16 | From zoom |
|---|---|---|---|---|
| Every 3 min or better | 20 or more | top | 4.06 / 5.2 / 6.5 / 8 | 0 |
| Every 4 to 5 min | 12 to 20 | top | 4.06 / 5.2 / 6.5 / 8 | 0 |
| Every 6 to 10 min | 6 to 12 | top | 3.12 / 4 / 5 / 8 | 0 |
| Every 11 to 15 min | 4 to 6 | mid | 2.23 / 2.86 / 3.57 / 5.71 | 0 |
| Every 16 to 30 min | 2 to 4 | quiet | 1 / 1.36 / 1.96 / 3.12 | 9 |
| Every 31 min or more | under 2 | quiet | 1 / 1.36 / 1.96 / 3.12 | 10.5 |
| Rush hours only (a route) | | mid, dashed | at least 1.64 / 1.9 / 2.1 / 2.6 | 11 |
| A few trips (a route) | | mid, dotted | at least 1.64 / 1.9 / 2.1 / 2.6 | 11 |

The Ink column is `busInk` (style.js): the `top`, `mid` and `quiet` OKLCh
tones in `PALETTES.busTone`, at `busHue`, the middle of the widest gap between
RTD's rail colours (so the hue follows RTD's palette, not a fixed hex). The
quiet step is a hairline on sheets 0 and 1; at the overview (sheet ids under
2, z9 and z11 here) it is drawn solid in the mid ink. An express street takes
the same width in the rose `expressInk`, an airport bus in the indigo
`airportInk`. A part-time-only street keeps its own dashed or dotted line in
the mid ink, at its class width but never under `WIDTH_FLOOR`.

Hierarchy against rail: rail is `RAIL` = 3 / 3.6 / 4.4 / 5.6 / 8 px on the
five sheets, which at these columns is 3.12 / 4 / 5 / 8. A street with a bus
every 10 minutes or better is exactly rail's width, and the busiest few
streets (a bus every 5 minutes or better) are 1.3 times rail on sheets 0 to 3
(4.06 / 5.2 / 6.5 against 3.12 / 4 / 5) and rail's width on sheet 4 (8 against
8). Rail still leads, by what width can't give: its saturated hue against the
buses' one hue, its white casing, and its place above every bus layer. The
middle step is rail over 1.4, and the quiet step is 1 px at sheets 0 and 1 and
rail over 1.6 twice from sheet 2.

The route tiers in the table above (frequent, every 30, hourly...) remain
what a route *is*, for its panel, its tag, its part-time line and the Lines
list; the map's bus lines are streets.

**Numbers.** The map must show which route is which without a tap, at the
appropriate zoom (Chris, 2026-11-10; see "What the bus lines say" under
"Objective"). It now does, from zoom 12 (`public/js/sheets/style.js`, the
`bus-number` and `bus-stack` layers, drawn only from sheet 2 — zoom 12 in
both that file's and `scripts/lib/sheets.mjs`'s `SHEETS`): beside each bus
street, on the side the build chose for that stretch, sits the list of
every route that street carries, in one row, or in two stacked rows where
one row is too long for its stretch, set clear of the line itself so no
figure is cut by it, and never laid across another street's line, so its
figures cannot read as that street's (#952). A stack's side is judged over
the whole band its rows
take, not the middle row alone, so a parallel street under either row
counts as crowding it; where neither side is clear, the list is set in its
shorter form in one row if that fits, else the street is not labelled on
that sheet and a tap gives the list. A list that leaves out routes the same
stretch carries ends in `+N`, so it never reads as the street's whole list;
a tap still gives the full list. A street carrying more than six routes is
lettered in pieces along it (#1100): each piece names up to six of them in
full, and the pieces together name every route the street carries, so no
block becomes a wall of digits and no route is left unnamed. Below zoom 12 there are no such
layers, the lines' weight says how often a bus comes, and a tap on a line
says which route it
is and where it goes. The list is tied to one street, not to one line
picked out of the lines sharing it, which is what the earlier schemes
could not do. From zoom 14 (`scripts/lib/sheets.mjs`,
`SIZES.streetNameFrom: 14`) that street's name may lead its list, and bus
streets are named beside the street from their stops, in room the numbers
left (`style.js`, `bus-street` from sheet 3). From zoom 16 each stop names
the routes that serve it. Numbers on the lines were tried three ways over a
week and pulled on 2026-11-06, when Chris's phone screenshots of downtown
showed that even the best of them could be read but not understood: a
reader could see "0 0L 83 +" and not know what it was telling them.

- *One number per frequent route, where it ran alone* (from the opening
  zoom): which routes got a number was whatever the packing left room for,
  so at the metro scale the 0L and 15L were named and the 15 and most trunks
  were not, and "FreeRide", a mile of shuttle, was named at a 30-mile view.
- *Rows of numbers knocked out of the line* ("0 • 15 • 15L +13", 11.5 to
  13): the dots read as stops, the box's outline was the color of the
  streets on the dark map, nobody can act on a count, and because every
  downtown block gains or loses a route the same three numbers sat in three
  boxes within four blocks.
- *Rows of pills, one per route, filled by tier* (from 13): the way bus maps
  number their lines, and still wrong here. Short rows are short because
  they run between intersections, so their one label sat on the
  intersection, covering the crossing line; one-way pairs (Broadway and
  Lincoln, Kalamath and Santa Fe) were labelled as two streets a block
  apart; and on the dark map a frequent pill and an every-30 pill were both
  near white, so the fill said nothing.

The scheme that passed ties every number to one street, shown from zoom
12, the zoom where a rider is choosing a bus, placed clear of the line
itself and shown to pass on the rubric's fixed views. Below that zoom a
tap says which route a line is, and no ambiguous number is drawn in its
place. Where routes share a street the build still reads the street as one
(`scripts/lib/busnames.mjs`: routes within 35 m and 25 degrees of each other
are one run, named strongest tier first, a route's per-tier stretches joined
end to end, neighbouring stretches with the same names merged); the file it
writes is not loaded by the page. The drawn streets come from
`streets.mjs`, and `scripts/lib/sheets.mjs` sets each street's routes
beside it.

**Streets by combined frequency are built** (above); the earlier plan to
count only stops both routes serve was dropped in favour of the rider's
rate, which asks only whether the buses interleave.

## By zoom level

Each bus tier fades in over about a zoom level rather than popping on.

| Zoom | Shows | Also in Live |
|---|---|---|
| Below 9 (the overview: a phone's "Whole network") | Relief (planned). Rail, with each line's letter at both ends and nothing else on it. Bus streets with a bus every 15 minutes or better, with no numbers. City names where they clear the lines. Main Interstate shields. No station marks, no FlexRide zones. | Alert marks on rail |
| 9–11.5 (phones open at about 10, laptops at about 9.4) | Station ticks from 9. The letter at each rail line's end stays until 9.75. Every-16-to-30 streets from 9, fading in. From 9.75: rail letters along the lines, in place of the ones at the ends, and the names of the stations where lines end. Streets with a bus every 31 minutes or more from 10.5. Stations are small ticks (or dots, where lines part) to 10.25, one per cluster; capsules from 11. The hub's ring from 9.75 to 11. From 11: every station's name, town names, FlexRide zones, Interstate spur and US highway shields, and part-time buses. | Train positions from 9.75, closed stations |
| 11.5–13 | Names keep off every bus line, not only the frequent ones. Main street names from 12, beside the street, where no line crosses them. Park-n-Rides and transit centers from 12.5. Bus route numbers along bus streets from 12 (see "Numbers"). | |
| 13–14.5 | Most main streets named from about 13.5. Closed stations, ring and name together, from 13. Bus-only halls are named beside them from 13 (#578). Landmarks from 14. From 14, bus streets are named beside the street, and a street's name may lead its route list. City names are gone by 13.5, towns by 14.5. | Bus positions, alert marks on bus routes |
| 14.5 and up | Smaller streets. Bus stops are loaded from zoom 14, when first needed, and drawn from 15. | Buses' route numbers, closed stops crossed out |
| 16 and up | Stop names, with the routes that serve each stop | |

## Symbols

Every symbol below is drawn once, by `addSymbol` in `public/js/symbols.js` or
by its layer's paint, and the key shows that same drawing at the size the map
draws it at its zoom (see ["The key"](Interface#the-key)). Nothing in the key is a second drawing.

- **Park-n-Ride:** a small slate "P" sign drawn as an icon, not a text
  square, set just up and to the left of its spot so it never covers a
  station. One size for all; the panel gives the number of spaces.
- **Line-end signs**, below zoom 9.75 only: each line's letter, alone, just
  past each end of the line. From 9.75 the letters along the line take
  over; a letter at the end beside one on the line a little way along was
  the same thing twice. No destination name: the letter says
  which line this is, and the end station is named by the same rule as any
  other station. Where the line goes is in the key, the Lines list and the
  line's panel. Lines ending together share one sign ("E R"). Where more
  than three end together (Union Station), there is no sign. The build
  picks which side of the end each sign sits on, all together: the
  arrangement that covers the least track and reaches least past the
  network's edges, with no two signs meeting at any scale from the smallest
  phone's opening view in to where signs give way. It still sizes that
  check for the wider sign with a name that the map used to draw, so
  letters have more room than they need. The page sets the letter 14 px
  from the end on that side. A phone's "Whole network" view shows every
  letter whole, from 360 px wide; its opening view is closer in and has the
  letters along the lines instead. Signs and rail letters claim their space
  first, then station names, then every other name. `meta.rail[].ends` still carries each line's end names,
  worded from the GTFS headsign without the line's own name ("W-Line Jeffco"
  becomes "Jeffco"), for the key and the Lines list.
- **Rail bullets** ride along each line from zoom 9.75, so a line can be
  named anywhere on screen, not only in the key. The build decides where
  (`lettersAlong` in `scripts/lib/sharedtrack.mjs`), once for each whole
  zoom from 10 to 16; the map shows the set for the zoom it is at (the
  zoom-10 set from 9.75, the zoom-16 set from 16 in).
  - A letter sits just past each fork (90 px), where a line leaves the
    others it shared track with: that is where the branches have to be told
    apart, and on this network, nine lines radiating from one station, it is
    the downtown view's only chance at a letter for each. Transit diagrams
    label lines at their branch points for the same reason.
  - Between the forks, letters come about every 380 px along the line,
    spread evenly: once a screen wherever the line is looked at, repeated
    occasionally (see ["Where the labeling rules come from"](Map-design#where-the-labeling-rules-come-from)). The 380 is the
    spacing at the middle of the zoom the set is shown for. The map can
    change sets only at a whole zoom (a filter sees the zoom as a whole
    number), and on screen the same letters are 1.4 times as far apart at
    the zoom's far end as at its middle and 0.7 times at its near end: 270
    to 540 px. A phone screen is 844 px tall and 390 wide, so a stretch of
    line as long as the screen is never lacks a letter. A new place is only
    added for a full spacing of extra track, not a half one, so a line alone
    on a stretch shorter than a spacing of track is named once, not twice
    (2026-11-08: rounding counted half a spacing over as a second place, and
    Union Station's tails, each a platform short, were named twice: a second
    B beside its first, with A, G and N between). (At 700
    the far end was 990 px: the W and the T crossed a phone with no letter.)
    A stretch with no fork is lettered from its middle out; one shorter than
    60 px gets none of its own. Until 2026-11-06 a place came up every
    100 px and a line alone took every other one, which put three C's,
    three T's or three E's on one phone screen.
  - On shared track the spacing is 380 px divided by the lines there, and
    the lines take turns: each place goes to the line whose nearest letter
    (on any stretch) is furthest away, but only among lines with no letter
    yet on this stretch, until every line on it has one (the stretch gets
    at least a place for each line, as far as they fit 28 px apart). So
    every line is named on every piece of track it shares, before any is
    named twice, and then at the same rate as a line alone. Each line's
    first letter on a stretch has `rank` 0 and the rest 1; the layer's
    `symbol-sort-key` is the rank, so where the map is short of room the
    first letters are drawn before the second ones. A line's letter claims
    its space before a station's name does (letters are placed before names
    in `lettersFirst`). A line with a letter of its own within a spacing
    (380 px) of a place counts as named there, on a neighboring stretch too:
    where branches bunch at the approach to a station (Union Station's), the
    same letter shows once, before the next station, and not twice
    (2026-11-08: the guard keeps its screen distance and gains a floor of
    200 m in metres, the whole approach a couple of branches bunch at. The
    screen rule alone, a third of a screen, left two B's 180 m apart with
    A, G and N between on the hall's approach at 16). Letters are kept
    clear of each other by
    28 px as the map shows them at the near end of their zoom (where the same
    meters are fewest pixels), not at its middle: at the middle they were 22
    px apart at the near end and the map drew one of two.
  - Each letter moves along its line, up to 60 px (120, if it must), to sit
    clear of stations (16 px) and of other letters (28 px). The map draws
    only one of two symbols that touch, so a letter placed on a station was
    a letter not drawn.
  - A line too short to have come up gets one letter mid-way along its
    longest stretch. So every line has a letter at every zoom
    (`test/sharedtrack.test.mjs`).
  - The letter sits on its own line, not on the middle of the track. The
    build gives each letter the side its line is drawn on (`sx`, `sy`, in
    line widths), and the map moves it there. On track four lines wide the
    gold G used to sit on the purple N.

  Letters are placed before station names, so lines keep their letters at
  middle zooms. A line too short to have come up anywhere gets one letter
  mid-way along its longest stretch, so every line has a letter at every
  zoom (the test above). The build can't know where the screen is, so a
  line that only clips a corner, or whose nearest letter is just off an
  edge, is covered by edge letters (below).
  Measured 2026-11-06 on a 390 × 844 phone: the opening view (zoom 10.1)
  has every line's letter once (the E twice); at 10.5 over the metro the W
  and G, which enter from the west edge, have theirs just off it; downtown
  at 12.3 every line but the N has one.

  **Edge letters** (`public/js/edgeletters.js`, layer `rail-edge-letters`,
  from the letters' zoom): after each move settles, each rail line on
  screen that has no letter drawn gets one, a little in from where it
  enters. Lines and where they run are read from what the map has drawn (the
  rail layer, and the letters drawn by `rail-bullets`), so nothing about the
  network is written into the code. Where the screen holds a line's visible
  length as several pieces, the longest takes the letter, 18 px in from the
  edge (the bullet's radius and 8 px, so it isn't clipped); a line wholly
  inside the screen with nothing to enter from gets it mid-way. Letters are
  kept 28 px from each other and from the letters already drawn: a line is
  pushed further along its track until there is room, and lines that enter
  together on shared track are done in route order so they stack the same
  way each time. The layer copies `rail-bullets` (image, text, size, offset
  by zoom, fade when a route is open) so an edge letter and an ordinary one
  look alike, and the build's `sx`/`sy` are worked out from the line's slot
  and direction on screen. It draws over other symbols (overlap allowed) but
  does not ignore placement, so station names placed after it keep clear.
  "On screen" means the part of the map no control covers: the search and Key
  cards, the Live, locate and whole-network buttons and the panel are read
  from the page, and the map less a full-width band for each of the top and
  bottom ones is where a letter counts, so a line seen only under a card gets
  none and a letter hidden under one does not name its line.
  It runs on a short debounce after `moveend`, again when the routes source
  reports its data, and on later frames until the drawing settles, only over
  the rail layer (1 to 2 ms at zoom 12 on the phone profile); it never waits
  for the map to go idle, because a slow renderer can draw frame after frame
  without ever reporting idle. A pass writes only when the letters change,
  and a letter already placed by this layer names its line, so the passes
  stop once everything on screen has one. Why not more letters in the
  build: a set is shown across a whole zoom, so the spacing runs 270 to
  540 px, and a stretch of a line under 300 px or a stub at the edge can
  fall between two (measured 2026-11-07: 16 of 20 random phone views;
  2026-12-15: 20 of 20 in light and 20 of 20 in dark with the edge pass).
- **Not running** (at the time shown): a hairline in the lightest bus gray,
  with no tag, so the network keeps its shape without claiming service.
- **Vehicles** (Live): a small rounded arrow pointing where the vehicle is
  heading. Trains in their line's color with the letter, on a thin ring of
  land color. Buses in ink (the light theme's text ink, near-white in dark)
  on a wide ring of the casing color, white in light and near-black in
  dark, 2.5 px all round, with the route number under it from zoom 14.5.
  A bus is almost always on a bus line, and in light its line is the same
  ink: with a hairline ring of land color (until 2026-11-07) an arrow on a
  frequent line read as a bump in the line, and downtown at 14 the buses on
  the 16th Street grid could not be counted. A fill other than ink was the
  other way, and was not taken: a white arrow with an ink edge is the
  station capsule's look, and the arrow should stay the strongest mark. So
  the ring is what cuts the arrow out of the line: 13.5:1 against a
  frequent line in light, 10.3:1 in dark, and wide enough to see at a
  glance.
  The body is 11 px across at 14, three times a frequent line's width. Two
  buses at one stop keep both arrows; the second number waits until they
  part. A train more than 200 m from its own line's track is drawn at 45%
  ("2. Live"). A vehicle running late says so in its panel, not on the map.
- **Alert mark** (Live): a small triangle on the line's bullet or tag, or on
  the station. It's identified by shape, never by a color that could be a rail
  line. A closed stop or station is crossed out. The exact color is settled on
  screen.
- **Highway shields:** see ["Basemap"](Map-design#basemap).
- **Transit centers:** a rounded square with a bus glyph. Never a "T", which
  reads as the T Line.
- **FlexRide:** a light diagonal hatch with a dashed edge, never green (green
  reads as a park).
- **Outside the district:** nothing. The basemap runs on unchanged to the
  edge of the map's pannable rectangle; the network itself shows where RTD
  goes.

## Visual tokens

| Token | Value | Use |
|---|---|---|
| Ink | `#17222E` | primary text |
| Ink 2 | `#4C5A69` | secondary text |
| Ink 3 | `#7E8B98` | tertiary text, disabled |
| Rule | `#E2E7EB` | dividers |
| Surface | `#FFFFFF` | panels |
| Wash | `#F1F4F6` | pressed states, chips |
| Focus | `#1F6FEB` | keyboard focus ring |
| Live | `#E89A00` | the Live button when on, and the mark beside live times only (amber, like an LED departure sign) |

Basemap tints (light theme; `PALETTES.light` in `public/js/sheets/style.js`):
land `#f5f3ef`, water `#d3e1ec`, parks `#e7ecdf`, roads `#e9e6e0` (streets
`#ebe8e3`, freeways `#e0dcd4`), main street names `#4a4f59`.

**Type:** Overpass, a descendant of Highway Gothic, the US road-sign face.
Weights 400, 600 and 800, tabular numerals. Scale: 13, 15, 17, 22, 28 px.
The site serves the font itself (from the `@fontsource-variable/overpass`
package), with no request to Google. Map labels use Overpass too: the build
generates MapLibre glyph files from the same font (`scripts/glyphs.mjs`), so
the map and the interface share one typeface. Of general punctuation they
hold only what a label can use (spaces, dashes, quotes, the bullet, the
ellipsis and a few more); the canvas would draw the rest from another font.

**Route bullets:** rail lines are a circle with the letter; bus routes are a
pill, a rounded rectangle filled in the tier's color for routes every 30
minutes or better, outlined in the slow tiers' color for the rest. They are
the only strongly colored elements in the interface itself.

## Dark mode

The Classic map follows the system setting (`prefers-color-scheme`). The
sheets start with that setting too, and have a 44 px circular sun/moon button
in the lower-right corner. It switches the map and interface together and
remembers the reader's choice locally. Until a choice is made, system changes
recolour the open map. Theme changes preserve the view, card and picked route.
A saved choice is applied before paint, including to the loading placeholder.
The button has a stable accessible name, [“Dark mode”](Map-design#dark-mode), and reports its pressed
state; its icon and tooltip show the mode a tap will choose.

- **One palette, two themes.** Every map color, including the symbols drawn
  on canvas (tags, shields, station capsules, signs, key swatches), comes
  from `public/js/palette.js`. Every interface color is a CSS custom property
  in `app.css`, with a dark set under the media query. No color literal sits
  in a layer definition.
- **The hierarchy is the same, inverted.** On dark land (`#0E141D`) the most
  frequent buses are the brightest and thickest, with the same widths and the
  same dashes and dots as the light theme (against the light land 6.2, 4.8 and
  3.7:1, busiest to quietest; #585).
- **Buses are a hue, not white.** On a dark map, near-white lines are what
  streets look like, and a white bus grid read as a street grid: the bus up
  I-25, with the 25 shield on it, read as the freeway (V2 review). So the
  dark tiers are one periwinkle, OKLCH hue 265, lighter and stronger by
  tier: `#90AAE1`, `#7D92BE`, `#5D6C89`. Against the land 7.9, 5.9 and
  3.5:1; against a dark road (`#131A25`) 7.5, 5.6 and 3.3:1, so even the
  quietest tier stands off the street it runs on. In the light the same
  steps are `#405990`, `#556B9A`, `#6D7D9F`: against the land 6.2, 4.8 and
  3.7:1; against a light road (`#E9E6E0`) 5.5, 4.3 and 3.3:1. Every tier,
  in the bus blue and in the express rose and airport indigo drawn the same
  way, stands at least 3:1 against both the land and a road in both themes
  (#585, replacing the quiet step's 2.4:1 light and 2.8:1 dark against the
  land, under which route 120 at #13/39.9146/-105.020 read as its road, old
  #34; `test/bus-tier-contrast.test.mjs` asserts it), and each step still
  stands at least a quarter again above the one below, so the quiet step
  gained contrast without joining the frequent ones. The one-pixel hairline
  the opening sheets draw the quiet step in stays nearer the land, as
  before: there it is the whole outer street grid. The hue is the light
  theme's navy ink (hue 251) turned a little toward violet, so the two
  themes' buses are one family, and it sits in the widest gap between rail
  colors: the A's sky blue is 226 and the E's purple, lifted, 303. It is not
  amber (Live) or green (parks). Frequent buses are no longer brighter than
  the rail lines (dark lightness 0.74, where the A is 0.76 and the G 0.81), so
  rail still leads. Roads keep their dark gray and draw under every bus line,
  and a highway shield gives way to any bus line drawn ("Basemap").
- **Rail colors still come from RTD's data.** In dark, a line whose official
  color is under 4:1 against the dark land is lifted in lightness, keeping
  its hue, until it reaches 4:1 (today the E, N and T). Brighter colors are
  left alone. The rule is applied in code; no line's color is written down.
- **Text** meets 4.5:1 in both themes, each label against what it sits on
  (land, road, water, park, shield). Five light-theme labels were under it
  until 2026-11-06 (neighborhood 3.9, minor road names 4.0, shield numbers
  3.0, water names 2.8, park names 4.2) and were darkened just to the line,
  so they stay the quietest text on the map. On 2026-12-19 (#948) place
  words, street and bus-street names, water names and landmark names were
  set to clear 4.5:1 on every ground in both themes, and the hall's length
  label got its own ink and a ground halo; place words remain quieter than
  city names and transit (`test/place-label-contrast.test.mjs`).
- A chosen route's casing is the dark land color instead of white, and the
  20% fade is unchanged.
- `color-scheme` and `theme-color` metas cover both themes.

---

This page is the "Map design" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#map-design).
