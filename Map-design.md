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
- Buses carry no number today, and must carry one from the zoom where a
  rider is choosing a bus (Chris, 2026-11-10). On a shared street a number
  beside the line can't be tied to one of the lines there, which is why the
  three schemes tried so far came off the map (see ["Bus routes"](Map-design#bus-routes), "Numbers").
  Until a scheme ties each number to one line or one street (#7), a tap says
  which route it is: no number is better than one that can't be read as
  named. The lines' weight says how often a bus comes at every zoom.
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
- **A line's letter appears at least once a screen,** evenly spaced along
  the line (270 to 540 px apart on screen, 380 at the middle of each zoom), so
  a line is named wherever it is looked at and repeated only occasionally.
  Until 2026-11-06 a line alone was lettered every 200 px, which put three
  C's on one phone screen; from then to 2026-11-07 every 700 px, which was
  990 px at the far end of each zoom and left the W and T crossing a phone
  with no letter. The build places them (see "Rail bullets").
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
  line. (Until 2026-11-07 it could go six ems out and sat a quarter of a
  phone's width from the knot, in empty space.)
- **Line labels** (Imhof): follow the line; if repeated, the copies are
  evenly spaced; on long lines in dense networks a label "may be repeated
  occasionally," and "too much repetition can be overwhelming." So: a
  letter at least once a screen, evenly, on shared track at the same rate
  per line as alone.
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
  the known-bad case. So: no numbers on the map until each can be tied to
  one line or one street; Halifax's one line and one box per street is the
  form the sources support.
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
change gets a decision-log line that says what the views showed.

## Hierarchy (strongest to quietest)

1. Rail lines, in their official hues, always heavier than any bus, with a
   white casing
2. Frequent bus routes, in full ink
3. Stations and Park-n-Rides
4. In Live, vehicles and alert marks
5. Less frequent bus routes, lighter and thinner by tier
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
- **Neighborhood names** in plain sentence case, from zoom 12. **City names**,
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
- **Landmarks people give directions by** from zoom 14: hospitals, campuses,
  stadiums, museums, theaters, libraries, city halls, and the larger parks
  (parks in green italics). Names only, no icons.
- **Relief** for the foothills, soft hillshade from free elevation tiles,
  because "the mountains are west" is how the region orients itself. It loads
  after the network so it never delays it.

It drops what competes with transit: basemap railways (they look like RTD's
lines), POI icons, and road colors.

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
| Served | no mark below zoom 9 (stations a few pixels apart read as noise); from 9 to 10.25 a small tick across the track, or a dot (see "From far out"); from 11 a white capsule with an ink edge laid across the track, as wide as the lines it serves and turned to the track's direction (a circle where one line stops), crossfading with the tick from 10.25 to 11. The hub has a ring from 9.75 |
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
   sixteenth of a line's width, over up to 1.5 km, finishing before the next
   station. Only the piece with fewer lines moves; lines still together stay
   put. So a line never steps sideways at a junction, and isn't drawn over
   another while their tracks are still close.

Checked on RTD's network 2026-11-06: no two joined pieces of a line differ by
more than a sixteenth of a width, and no two lines within 20 m of each other
are drawn less than 0.88 of a width apart. In the pack leaving Union Station
the four lines are within 0.8 m of one path all the way (they were up to
20 m apart). `test/sharedtrack.test.mjs` holds these rules on a made-up
network.

Known limit: the four commuter lines end at Union Station with no station
mark on them. RTD's data has one point for Union Station, and it sits on the
light rail end, 250 m away.

A new line, a rerouted line, or a new shared corridor is handled with no
changes. Never fix a corridor by hand-editing data or hiding a line, and
which lines share which track is a fact, never listed: improve the algorithm
first. (This is a studied problem; see LOOM by Bast, Brosi and Storandt.)
Where one place still draws badly, a visual fix for it may go in the fixes
file "Rule 1" describes, tied to RTD's data so it drops out when RTD changes
the place (not built yet, #64).

## Bus routes

Frequency is the main visual variable for buses: line weight and ink
darkness follow the tier table above. Frequent buses are nearly as dark as
text; each tier below is thinner and lighter, and dashed (rush hours) or
dotted (a few trips) where service is part-time. Every tier stays visible
against the land, so even the lightest bus line meets 3:1. Frequent buses are
a deep navy ink (`#1D3044`) rather than black, so a dense downtown grid
doesn't read as a solid block.

As drawn, on the land color (`#F4F5F6`), with widths at zoom 9, 11, 13 and 16:

| Look | Color | Width | Style |
|---|---|---|---|
| Every 15 min or better | `#1D3044` | 1.2 / 1.9 / 3 / 5.2 | solid |
| Every 16–30 min | `#3F5266` | 0.85 / 1.4 / 2.1 / 3.7 | solid |
| Every 31 min or more (hourly, less than hourly) | `#78848F` | 0.45 / 0.6 / 1 / 2 | solid |
| Rush hours only | `#78848F` | 0.5 / 0.7 / 1.1 / 2.1 | dashed |
| A few trips | `#78848F` | 0.6 / 0.9 / 1.4 / 2.5 | dotted |

The 30-minute, hourly and less-than-hourly looks could not be told apart,
and the key's swatches were in the wrong order, so the two slowest tiers now
share one look and one key row, "Every 31 min or more".

Each stretch of a route takes the tier measured for it (see "Bus routes are
measured by stretch"), so one route can change weight where its service does.

**Numbers.** The map must show which route is which without a tap, at the
appropriate zoom (Chris, 2026-11-10; see "What the bus lines say" under
"Objective"). It doesn't yet: the map carries no bus route numbers today.
The lines' weight says how often a bus comes; a tap on a line says which
route it is and where it goes, and from zoom 16 each stop names the routes
that serve it. Numbers on the lines were tried three ways over a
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

The rule from here: numbers come back, at the zoom where a rider is choosing
a bus, with a scheme in which a reader can tie every number to one line or
one street, placed clear of every line, and shown to pass on the rubric's
fixed views. Which scheme and which zoom are not decided; #7 researches how
other maps place route numbers and proposes schemes for Chris to choose
from. Until one passes, the map carries no number, not an ambiguous one.
Where routes share a street the build still reads the street as one
(`scripts/lib/busnames.mjs`: routes within 35 m and 25 degrees of each other
are one run, named strongest tier first, a route's per-tier stretches joined
end to end, neighbouring stretches with the same names merged), so a shared
street can be named once when a reason to name it is shown; the file it
writes is not loaded by the page.

**Corridors by combined frequency are not built.** Where several routes share
a street and its stops, riders can take whichever comes first, so two routes
every 30 minutes, evenly spaced, are a frequent corridor to a rider. The
plan was to draw the shared stretch once, weighted by combined frequency,
counting only stops both routes serve. That is still open (see ["Open
questions"](Open-questions)); today the map draws each route by its own frequency.

## By zoom level

Each bus tier fades in over about a zoom level rather than popping on.

| Zoom | Shows | Also in Live |
|---|---|---|
| Below 9 (the overview: a phone's "Whole network") | Relief. Rail, with each line's letter at both ends and nothing else on it. Frequent buses as lines, with no numbers. City names where they clear the lines. Main Interstate shields. No station marks, no FlexRide zones. | Alert marks on rail |
| 9–11.5 (phones open at about 10, laptops at about 9.4) | Station ticks from 9. The letter at each rail line's end stays until 9.75. Every-30 buses from 9, drawn lighter until their tags arrive. From 9.75: rail letters along the lines, in place of the ones at the ends, and the names of the stations where lines end. Hourly and less from 10.5. Stations are small ticks (or dots, where lines part) to 10.25, one per cluster; capsules from 11. The hub's ring from 9.75 to 11. From 11: every station's name, town names, FlexRide zones, Interstate spur and US highway shields, and part-time buses. | Train positions from 9.75, closed stations |
| 11.5–13 | Names keep off every bus line, not only the frequent ones. Main street names from 12, beside the street, where no line crosses them. Park-n-Rides and transit centers from 12.5. No bus numbers (see "Numbers"). | |
| 13–14.5 | Most main streets named from about 13.5. Closed stations, ring and name together, from 13. Landmarks from 14. City names are gone by 13.5, towns by 14.5. | Bus positions, alert marks on bus routes |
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
    line as long as the screen is never lacks a letter, and two letters of
    one line are never much nearer than a third of its height. (At 700 the
    far end was 990 px: the W and the T crossed a phone with no letter.) A
    stretch with no fork is lettered from its middle out; one shorter than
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
    in `lettersFirst`). A line with a letter of its own within 110 px of a
    place (on a neighboring stretch, in a knot of short ones) counts as
    named there, so downtown's second and third B don't take the room of
    another line's first letter. Letters are kept clear of each other by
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
  from the letters' zoom): when the map comes to rest, each rail line on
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
  It runs once after each move, only over the rail layer (1 to 2 ms at zoom
  12 on the phone profile), never while the map moves. Why not more
  letters in the build: a set is shown across a whole zoom, so the spacing
  runs 270 to 540 px, and a stretch of a line under 300 px or a stub at the
  edge can fall between two (measured 2026-11-07: 16 of 20 random phone
  views).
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

Basemap tints (light theme; `PALETTES` in `public/js/palette.js`): land
`#F4F5F6`, water `#BCD5E4`, parks `#E0EADB`, roads white with a `#DFE4E8`
casing, main street names `#4F5B67`.

**Type:** Overpass, a descendant of Highway Gothic, the US road-sign face.
Weights 400, 600 and 800, tabular numerals. Scale: 13, 15, 17, 22, 28 px.
The site serves the font itself (from the `@fontsource-variable/overpass`
package), with no request to Google. Map labels use Overpass too: the build
generates MapLibre glyph files from the same font (`scripts/glyphs.mjs`), so
the map and the interface share one typeface.

**Route bullets:** rail lines are a circle with the letter; bus routes are a
pill, a rounded rectangle filled in the tier's color for routes every 30
minutes or better, outlined in the slow tiers' color for the rest. They are
the only strongly colored elements in the interface itself.

## Dark mode

The site follows the system setting (`prefers-color-scheme`). There is no
toggle and nothing is stored. If the setting changes while the page is open,
the map and interface re-color in place and the map stays where it was.

- **One palette, two themes.** Every map color, including the symbols drawn
  on canvas (tags, shields, station capsules, signs, key swatches), comes
  from `public/js/palette.js`. Every interface color is a CSS custom property
  in `app.css`, with a dark set under the media query. No color literal sits
  in a layer definition.
- **The hierarchy is the same, inverted.** On dark land (`#161B21`) the most
  frequent buses are the brightest and thickest, with the same widths and the
  same dashes and dots as the light theme (12.3, 7.4 and 3.5:1 there).
- **Buses are a hue, not white.** On a dark map, near-white lines are what
  streets look like, and a white bus grid read as a street grid: the bus up
  I-25, with the 25 shield on it, read as the freeway (V2 review). So the
  dark tiers are one periwinkle, OKLCH hue 265, lighter and stronger by
  tier: `#A1BDF9`, `#7C92C1`, `#667493`. Against the land 9.2, 5.6 and
  3.7:1; against a dark road (`#2B343D`) 6.7, 4.1 and 2.7:1, so even the
  lightest tier stands off the street it runs on. The hue is the light
  theme's navy ink (hue 251) turned a little toward violet, so the two
  themes' buses are one family, and it sits in the widest gap between rail
  colors: the A's sky blue is 226 and the E's purple, lifted, 303. It is not
  amber (Live) or green (parks). Frequent buses are no longer brighter than
  the rail lines (lightness 0.80, where the A is 0.76 and the G 0.81), so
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
  so they stay the quietest text on the map.
- A chosen route's casing is the dark land color instead of white, and the
  20% fade is unchanged.
- `color-scheme` and `theme-color` metas cover both themes.

---

This page is the "Map design" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#map-design).
