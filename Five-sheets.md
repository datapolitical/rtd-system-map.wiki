**In short:** five drawings anchor the continuous map, from the whole district
to street detail. The page cuts between them and interpolates widths and type.

The five sheets are the cartographic anchors for the front page's continuous
map. The build draws the whole district at 8.75 and the network at every
whole zoom from 10 through 16. Each drawing serves from its own zoom to the
next drawing and is published as vector tiles. The camera can rest anywhere.
The page cuts between drawings and interpolates widths and type sizes. Rail
uses shared track centre lines with offsets in screen pixels, so a pack's
spacing and its station bars follow the zoom together. New stop and street
labels grow over half a zoom. Wording and sides are assigned by each drawing.

The sheets are `public/index.html`, the only deployed application. Classic is
preserved on `classic-archive` at commit
`811135ffe4230f598082667c7fda20994d1bd97d`; its source page remains at
`public/classic/index.html` on that branch. Main redirects `/classic/` and
`/classic/*` to `/`, preserving view fragments. The current page asks for
files from the site's root, including at addresses the host answers with it.

The trial remains on `zoom-154-merge` with its separate `/zoom/` entry point.
`npm run check` exercises the production page in both themes, including both
sides of drawing boundaries. Historical browser checks and renderer fixtures
live outside `public/`, under `qa/classic/`.

| Sheet | Zoom | What it adds |
|---|---|---|
| 0 | 8.75 | The whole district on one screen: every rail line and bus street, the hub and each line's far end named, the towns in RTD's district. |
| 1 | 10 | The network: rail lines whole, every bus street by how often a bus comes, the hub and line ends named. Tap a line for its routes. |
| 2 | 12 | Every station named, route numbers along bus streets. |
| 3 | 14 | Divided roads as one line, one-way pairs on their own streets, names of the main streets. |
| 4 | 16 | Every stop, buildings, platforms apart from each other. |

**Truth across zooms.** A zoomed-out drawing may leave information out, but
what it does show must not be untrue at a closer zoom. A bus line makes
claims about its route and corridor, the points it connects, its ends, its
shared streets and junctions, its branches and loops, and the routes named by
its labels. A closer drawing and the applicable GTFS shapes and trip endpoints
are evidence for checking those claims. Compare positions using a tolerance
expressed in pixels at the coarser drawing's zoom; an apparent difference
within that tolerance is not by itself a contradiction. A missing feature at
the closer zoom is not proof that the feature does not exist: check the source
data, and report missing or ambiguous evidence separately. In particular, a
geometric crossing alone does not establish a transfer or a junction, and a
shape endpoint alone does not establish that every trip terminates there.

The selected bus route is checked against its own RTD source guide after
street generalization, bridging and smoothing. Its path stays inside a
one-pixel source envelope at the drawing's zoom. Where the street drawing
leaves the envelope, the build draws the route's own source there, following
it only where one source path fits locally (source pieces are not joined
across unrelated parts), and keeps the street drawing everywhere else. Runs
and source links are emitted as separate touching pieces so a spliced line
cannot cross itself. A source link is taken only where its whole length
stays by that source. Where the source has no line near a stretch and the
route's stops are known, the street drawing stands and the stretch is
counted in the build's report (`sourceGap`), because RTD's guide has gaps
and a route's shape can stop short of a stop or loop past it; without stop
data the stretch is left out and the line breaks. With stop data, a short
tip at an end of a path also joins its neighbor so it is not a stub, and any
part left apart is tied along the route's own source. A secondary street
part wholly off the source is dropped; a route wholly off its source draws
its source paths, simplified by at most a quarter pixel, with duplicate
paths removed. A narrow out-and-back
retrace in the result is cut: it runs along ground the line already covers
and names no place the line does not reach, while a loop that encloses
ground stays. This applies to every route from the data. Visual review
remains required on the Mac.

**The whole district** (#152, #158). The page still opens at 10. The
whole-district button fits the network into the available view above the
zoom controls, with 44 px at either side. A turned phone or a resized window
fits it again if the rider has kept that view. An address can also open a
specific centre and zoom in the whole-district drawing.

- The letters under a name are held to the name in pixels, at its station
  (`held`, `px`, `em`), and drawn as a disc image the page inks with the
  line's colour (`letter-chip`). A letter set on the ground, as on the other
  sheets, drifts off its name once the sheet rests closer than it is drawn.
- It names the hub and each line's far end only: of the stations a line ends
  at, the one farthest from the hub (`nameFar`). A far end within
  `nameHubClear` (60 px) of the hub is left unnamed: the B and G lines end
  so near Union Station that their names stacked against its own, and one
  step in names them. Such a line's letter goes on the hub's name, since
  it ends there too (the B). Every far end's name carries its lines' letters in a
  row, since no letter fits on the lines at this scale; a line's letter is
  set on the line only where its far end goes unnamed. A name costs
  `nameSpill` for each pixel it reaches past the rail network's lines and
  stations, so names turn inward and the network fits the phone's width:
  Golden's name sits under its station on two rows, not 170 px west of it. Every place round
  the hub is nearer some other station than the hub at this scale, so a
  name's cost there grows with how much nearer (`nameStray` a pixel), and
  the hub's name stands where it reads as the hub's. A name set where its
  line leaves the frame pays no such cost: it names no station there. It
  stands level with that line, its arrow along it toward the end (#579),
  and the page holds it whole or not at all at the screen's edge: zooming
  in on a phone drops it — name, arrow and letters — rather than showing
  half a word past the line's drawn end. A station's own name keeps its
  built place at the boundary, as before.
- It names only the towns inside RTD's district, so Greeley and Loveland
  are not lettered over a map that doesn't reach them. The district is RTD's
  boundary layer turned from its mask into the cut-outs, with the places
  inside them that are not in the district as holes, simplified to 250 m
  (`districtShape`, about 10 KB in `sheets.json`). A town's name may stand
  to a side of its point, so Lakewood and Thornton find room between the
  lines. Denver and Aurora have none at this scale: their points sit among
  the lines, and Union Station names the centre.
- As on sheet 1, the quiet bus step is a hairline and the ground draws only
  freeways.

`qa/wholecheck.mjs <base>` checks it in a browser: framed on screens from
360 px wide to a desktop, resting where MapLibre's own fit of the frame
(32 px at the sides, 16 above and below) puts
it (and again when a phone is turned), centred to 2 px, every name and held letter the build
set drawn, towns only from the
district, + back to where the reader was, stepping out from the network's
far corners, links and their addresses, a wheel and a pinch, a tap and a
pick, the bounds put back on sheet 1, and the labels a screen reader hears.
At zoom 8.75 a pixel is about 140 m, and `npm run check:accuracy` finds bus
routes there a few pixels off their street, where streets closer than
`busMerge` are drawn as one; the other sheets are unchanged.

**Tap a route to highlight it** (#118). A tap on a street, its route numbers,
a line letter, a rail line, a station or a stop opens the card, which lists
each route there as a button. A tap on a line or a street that has only one
route picks that route at once and opens its own small card, since there is
nothing to choose between; a station or a stop keeps its own card. Picking one draws that route whole and every
other street and line faded; the same button, or a tap on empty ground,
clears it. A picked bus route is one ink and one weight from end to end (the
sheet's rail width, near-black in the light, near-white in the dark, no rail
line's hue) on a rim of ground, so it reads as one line however many streets
it takes; picking a line shows all its stops at every zoom, and place names step off
it rather than cut it. It is drawn from the route's own line on each sheet,
which the build composes from the street pieces the route takes
(`scripts/lib/routeline.mjs`): pieces whose ends meet are joined, gaps up to
`SIZES.pickBridge` closed, the main path taken end to end, a second street
kept only where it stands more than `SIZES.pickApart` off the main path (so a
one-way pair the sheet can't tell apart is one line, and an end loop stays),
dead ends shorter than `SIZES.pickStub` dropped, and every path smoothed over
`SIZES.pickSmooth` px, so a jog between near streets is a bend, not a stair
step, with round ends. The smoothing moves the line off its street by under
a line's width; check:accuracy measures the street pieces, which stay true,
and the smoothing is the only tolerance the picked line gets. No station
name sits on a picked bus route: where a route runs under a name, the build
gives the name (and its row of line letters) a second place off that route,
which shows only while that route is picked; where there is no such place
that reads as its own station's, the picked line runs on under a tight halo
round the lettering, and the name's row of line letters steps aside while
that route is picked, so the line reads unbroken and the name printed over
it. A picked route's card is two short lines: its number's chip and RTD's
name for it, then its two ends and how often it runs, all from the directory
(`pickCard`). While a route is picked, other lines' letters on their lines
are not drawn, since one on shared track would sit on the picked line; the
small letters beside station names stay. A picked rail line keeps its
own colour and its stations' bars; the other stations fade, and only half as
far while a bus is picked, so the places a bus passes still read. What is
faded is inked nearer the ground, not made see-through, so overlapping
pieces show no darker knots. Ground, streets' names and place names stay as
they are. The pick is MapLibre global state (`bus`, `rail`) that each sheet's
layers read, so it holds on every sheet and through zooms with no tile made
again (`public/js/sheets/style.js`, `pick.js`).

If the settled view has a picked bus but its composed line did not draw, the
map highlights that bus's matching street pieces already in the drawing on
screen (#288). The composed geometry takes precedence whenever it draws.

How it is built:

- **One procedure, run once per sheet.** `scripts/lib/sheets.mjs` draws a
  sheet from the build's own files (`routes`, `streets`, `stations`) and
  writes `sheet-<n>.geojson`. Its rules are sizes in phone pixels, so the same
  rule gives a different drawing at each scale. No rule names a place, a
  line or a sheet.
- **The build decides where things go; the page only inks them.** Rail pieces
  are joined into whole lines and set side by side; a station is one white bar
  across the lines that stop there; each line's letter sits where the line
  runs alone, or among its neighbours where it shares track for a long way;
  each station's name goes on the clearest side of its mark. A second track
  of the same line is not drawn, the shared track is rounded before lines are
  set beside it so a pack turns as one (lines on one track share one rounded
  track, and a line leaves it at the fork, not before), and a line ends square at its last
  station. A bend that moves the track less than about two thirds of a
  line's width (a line and its gap) is too small to draw on that sheet: the
  track is drawn straight through it, the station bars with it, and it
  arrives at its end the way it was heading. A turn that moves it further
  keeps its place, so the same S-bend that is gone on sheet 1 is drawn on
  sheet 2. Where a line at the side of a pack ends, it just stops: the lines
  beside it carry straight on in the places they had, until the lines on
  their track next change. They do not move over to the middle of the track
  as they do on the main map. Where a line in the middle of a pack ends, the
  lines either side close up. Track that runs on past a station no farther than a walk (600 m),
  with none of the line's stations beyond it, is tail track: the line ends
  at that station's bar. A line never ends at a station while another of
  its stations lies beyond, however little track is left. On the first sheet the hub and line ends are named large and other
  stations small, where a name has open ground.
- **Drawn, not traced.** Where the true position of a thing makes an ugly
  drawing, the drawing wins by a few pixels. A station bar is square across
  its lines. The platforms of one station where lines end are drawn parallel,
  and each ending line is led into its bar in a smooth curve so it arrives
  square. The curve never reaches back to the line's station before: there
  the line is where its track is, under that station's bar. Lines that end at one bar coming in from either side meet back to
  back on it, each set centred: that bar is drawn about half again as thick,
  with a thin divider down its middle, so the sets read as one station's two
  platforms and not as lines running through. Where two or more lines end
  together at a bar, no letter can sit on a line near it, so the station's
  name carries their letters in a small group beside it (a row beneath it
  where that is clear, else the clearest side that a phone can show), in
  balanced rows of at most four, each chip spaced by its disc as drawn, rim
  included: each side's lines
  together, by letter, the side with the first letter leading (a list, read
  as one, not the order the lines lie across the bar); a bar far from the station's first is named again with
  its own lines, and a near one puts its letters on the first name. A hall
  long enough is lettered down its length with what it is ("Bus concourse"
  where the data says underground, "Bus station" otherwise), and street
  names give way to it. From zoom 13 (the zoom-13 drawing, the earliest the
  whole-zoom redraw allows) a bus station that is not a rail
  station's (Civic Center, Downtown Boulder) is named beside its hall, as a
  station is, on whichever side has room once the route numbers are
  placed (#578; below 13 the hall stays unnamed). A place that shares a station's name is not
  lettered twice where that station stands at it (within 2 km); a station of the same name
  elsewhere is another place, and the town keeps its name (#1147). Places are named by rank: cities and towns on
  sheets 1 and 2, a city's neighbourhoods on 3 and 4 (its own statistical
  neighbourhoods before smaller ones), the most important first. A place's
  name gives way to rail, line letters and station names, but not to bus
  streets: it sits over them on its halo, and route numbers give way to it.
  The largest cities (Denver, Boulder, Aurora by the tiles' rank) are set a
  size up and a step clearer than the busiest bus street. A register entry
  ("... Historic District") is not a place name and is not set.
  From sheet 3 a bus street is named from its stops: the street most of
  the stops its routes serve along it give (RTD names a stop "Colfax Ave &
  Hudson St"; a stop that leaves the kind off, "Colfax & Elati", counts for
  the same street, and the name is set in its full form, so a sheet names a
  street one way), set beside the street like its route list, in a quieter
  grey, on a stretch no list is on, about once a screen (on sheet 4 a little
  more often than a phone is wide, so a street across the screen is named
  on it). Where a list's block holds both, the street's name leads the list
  ("Colfax  15, 15L"), the name in the names' grey; otherwise the name takes
  a stretch of its own, half a line of type clear of any list, sliding along
  its street to the nearest stretch between stop rings (which keep lettering
  off them) and inside one of the page's tiles (MapLibre may drop a label
  across a tile's edge). Route lists are placed first, and a list a name
  leads stays in its block, so a name never costs one. The streets between bus streets
  keep the ground map's names, shortened ("W 13th Ave"), on the centreline,
  at about 3:1. A ground-map name for a street one of our labels names on
  the screen (a bus street's name, a list it leads, a picked route's label)
  is hidden while that label shows, so a street is not named twice. Lines that end over a bus station's hall end at the
  wall they come in through, with their bar on it, not at a point inside the
  room. A corner of bus streets beside a hall's wall sits on the wall. A
  street's weight is its own buses'. Where streets gather into one (a
  street with more routes than a street it meets, every one of that
  street's among them, when those buses have no other street to take at
  the corner), the one they make is no lighter than any of them; each is
  judged by its own weight, so a weight is never handed on down a route
  from street to street. A stop whose
  ring would sit half under a rail line is not ringed. The two halves of a divided road are one straight line down the
  middle. A short break in a bus street between two ends that share a route
  is bridged, where the guide of a route they share runs between them: a
  loop's far side is not bridged across the block it goes round. A line weight holds for a few blocks: a short stretch takes the
  weight of the longer stretch of the same routes it runs into, so one
  service is never dashes of different weights. Where the list of routes
  changes the service does, and a short stretch is never drawn heavier than
  its own buses by a street of other routes: a heavy street does not run on
  past the corner its routes turn at. (A tick a few pixels long may lose
  its weight to the pale street it ends, and a blip between two stretches
  that agree takes theirs.) A run a tick long (under 14 px) that leaves a
  street at least as wide and ends at a fork of streets all drawn at most
  half its width takes the weight of the widest of them: on the opening
  sheet, where the quiet step is a hairline, a frequent piece between a
  corridor's corner and a fork of hourly streets read as a stub ending in
  nothing; now the corner reads as the fork it is. A short end that leads nowhere (under 25 px from its
  loose end to the first corner where streets part, however many pieces it
  is in, and under 250 m) is left off; this is the one thing not drawn.
  A turnaround loop too small to read as a ring is drawn as the point where
  its streets meet, and a street that runs straight through that point
  stays straight: the point is on it, not beside it. A turnaround drawn as
  a loop too slim to see into is one street out to its far end. Its way out
  and way back are paired by nearness, not by distance along each, so a way
  back that wanders a little longer still lies on the way out; the loop
  opens only where the two lie six pixels apart for more than eighteen, and
  a shorter bulge is drawn through.
  A street whose loose end stops a short walk (110 m) from a rail
  station's mark, heading for it, is led on to the mark: a route that turns
  round at a station ends at the station, not in the open beside it. Where
  the street reaches the mark past its end, it is led inside the bar to the
  outer line the bar crosses, half a pitch in, so the line still meets the
  capsule at the closing zooms of a drawing's band (#586).
  Routes that turn into a station are drawn reaching it on every drawing
  (#308). The rules above judge a turn into a station's bays by its length
  on the sheet, so on a wider sheet it passed for a barb or too small a
  ring, and the street it left seemed to drive past the station. Each
  station a drawing marks is held against RTD's streets: where one of its
  bus routes passes a stop of that route within 250 m of the station (the
  street within 60 m of the stop) at least 5 px and 30 m nearer than
  anything the drawing shows of the route, the way there from the drawn
  line is added from RTD's geometry, simplified to 2 px so a bay loop's
  wiggles don't smudge, no heavier than its lightest stretch or than the
  drawn line it leaves. The busiest ways are added first, so a quieter one
  is cut back to where it leaves them. Only parts that stand clear of the
  lines already drawn (6 px at their farthest) are added, so nothing is
  doubled into a braid, and nothing is added into a bus station's hall.
  Close in, where 5 px is only a few metres of a bay, the 30 m holds, so
  no scrap hangs off a loop already drawn. Under 5 px of gain, as at
  Southmoor on zoom 11, the line is left as it is.
  An end at a bus station's hall is not led on: that is where its buses go.
  A last stop behind a line's end (more than 100° round from the way the
  line ends, where the line ran on past it round a loop drawn simpler) is
  not led back to, which would double the line back on itself: the line is
  cut to end level with the stop, and an end already on its mark is not led
  on to the next stop.
  A station name written "A/B" or "A @ B" is set as "A / B" on two lines.
  Where a full name would sit on lines or stand off from its mark, common
  words take their usual short forms ("Stn", "Ave", "Ctr", "Jct") if the
  shorter name sits better; a name with room is written out. A name beside
  its bar is level with it, the letters of lines that end there hanging
  below. A name is never nearer another station's bar than its own, and
  never level with another bar close by (or in line above or below it)
  unless it is level or in line with its own: it
  moves, is set in one row, or (where not every station is named) is left
  off. A name that cannot sit right beside its bar stands off only as far
  as it must, in small steps. Where every line at a bar ends and the station before stands closer
  than the name is tall, the name goes beyond the end of the line, the way
  the line was heading: beside the bar it would stand beside that station
  too.
  `public/js/sheets/style.js` is a table of colours and widths per sheet.
  The build's six bus classes are drawn as three steps: a bus every 10
  minutes or better, every 15, and every 30 or less often (more steps than
  three don't read as steps). A street with a bus every 10 minutes is as
  wide as the sheet's rail, never wider: wider bands made downtown, where
  every street is frequent, a heavy mat. The very busiest, a bus every
  5 minutes or better (the build's two top classes: Colfax, the 16th Street
  shuttle, and a few downtown blocks where many routes share a street), are
  a size up on sheets 1 to 3: 1.3 times rail's width, band and spine with
  them. They are a few streets, not a district (about an eighth of the bus
  ink downtown on sheet 3), so they read as the spine without making the
  mat. Sheet 4 keeps them at rail's width, under a stop's ring.
  Bus streets are one blue, in the hue RTD's rail colours leave free: the
  middle of the widest gap their hues leave round the OKLCh colour wheel
  (greys don't count), worked out by the page from the line colours in
  `sheets.json`, so a new line colour moves the blue with no change here.
  Today it is about 265°, at least 38° from every line. The steps are
  lighter and a little stronger in the dark, darker in the light (OKLCh
  lightness and chroma per step in `PALETTES`). A frequent street (a bus
  every 15 minutes or better) is a tint: a pale band of the blue at the
  street's width, laid over the ground as a mixed colour (not see-through,
  so crossings show no knot), with a spine of the step's ink down the
  middle, 0.42 of the band's width (0.45 for a bus every 15 minutes, whose
  band is paler). A quiet street is a plain line in its ink. Each step
  stands at least a quarter again above the one below in contrast with the
  ground, so 15, 10 and 5 minutes read in order. The quiet step is the
  sheet's rail width over 1.6 twice, and on the opening sheet a one-pixel
  hairline, nearer the ground: there it is the whole outer street grid, and
  the sheet's job is where service is frequent, so the grid sits back. The
  middle step is rail's width over 1.4. The quietest reads clearly in both
  themes (in the dark, where a thin line of light reads faint, more so).
  Rail reads first by its colour and width: every rail line has at least
  10% more contrast with the ground than the busiest band, and the spine
  is under half a band, thinner than any rail line. Rail's own inks are
  set as before, at least 15% above the contrast the busiest bus street
  had when bus streets were grey (`railFloor`).
  The page takes each line's colour from RTD's data (the build lists them
  in `sheets.json`) and, where one is too dim for that, lifts it in the dark
  (lighter, same hue, keeping its share of the most chroma that hue can
  have, so deep red lifts to a bright red, not salmon) or, in the light, darkens it by at most a shade; a
  colour that would need more (lime, gold, orange, sky blue on cream) keeps
  RTD's colour and gets a thin casing of itself, darker. Pure white is for
  station marks. A stop's ring on sheet 4 is wider than the busiest street.
  A bus line ends plainly, with its own round end: no ring or other mark
  (#309, 2026-12-04). Where it ends (no other street, rail station or bus
  station's hall meets it) and a stop of one of its routes is within 320 m,
  it is still led on to that stop, and lines that end at one stop, or at
  stops a few pixels apart (gates either side of a highway), meet at one
  point. An end with none of its stops that near is a spur in the data, and
  the run back to the street it leaves is not drawn when it is shorter than
  1.6 km. Stop and station symbols are unchanged. Where a street ends at a
  station on the rail it crosses, the line is not given the pass-under gap
  there: the station's mark already covers the crossing, and the halo's gap
  would leave the line short of the mark it ends at (#586).
- **The express** (the Flatiron Flyer, FF) is drawn in rose. Which routes
  get it follows RTD's route category: the routes in the service category
  RTD files the FF under in its routes layer, read by the build
  (`expressRoutes` and `EXPRESS_CATEGORY` in `scripts/lib/sheets.mjs`),
  never a list of routes. Today that is the FF alone; the 15 and 15L and
  RTD's regional routes stay regular buses. The map calls it an express
  (Chris), never by RTD's category name. A street the FF runs on is marked
  `express` and drawn exactly as any bus street of its frequency (the same
  band and spine, or plain line on a quieter stretch, the same widths,
  steps and order among the buses, the same plain end), with only the hue
  changed: rose (OKLCh hue 355°) in place of the blue, at the same
  lightness and chroma. No casing and no station dots: it is a bus, not a
  rail line (Chris: a rail-like drawing "looks too much like a rail line,
  and not like the 15"). The rose is at least 30° from every rail hue
  (clear of the purple N and E lines and the red T line, never red), and
  rail stands above its band as above the blue's. It fades with the bus
  streets when another route is picked; a tap says "Express" on the card.
  Two marks say it is special: where it runs often, a thin pale dashed line
  down its spine, highway style; and along it, every 160 to 320 px by
  sheet, a small slanted shield (a lozenge) in its rose on a rim of ground,
  carrying the route's name from RTD's data ("FF"). A quiet stretch keeps
  the plain line, so it never looks more frequent than it is.
- **Airport buses** are drawn the same way in indigo, with a plane. Which
  routes follows RTD's route category for its airport buses (SkyRide, read
  by the build: `airportRoutes` and `AIRPORT_CATEGORY` in
  `scripts/lib/sheets.mjs`), never a list; today that is the AB and AT.
  Their streets are marked `airport` and drawn as any bus street of their
  frequency in indigo (OKLCh hue 278° for the frequent steps, `AIRPORT` in
  `style.js`): between the bus blue and the E Line's purple, a little
  stronger than the blue so the colour shows on a quiet line, and lifted a
  little lighter so it tells from the E Line in the light theme. The quiet
  step is a thin plain line with no band, spine or dash to strengthen it,
  so its tone is set apart: its hue is derived from RTD's rail colours at
  every build — the bus hue warmed 5° toward the violet rail hue bounding
  the widest gap between rail hues, never within 25° of it — and in the
  dark it sits a little darker (OKLab L −0.02), where a violet rail ink
  is lifted toward its lightness. A quiet airport street, a part-time
  (`tier: peak`) one included, then stands clear of every drawn rail line
  where they meet (the screen check's E~bus-c60-airport-tier-peak finding,
  dark at drawings 2 and 2.5, measured 13.6 CIEDE2000 before and 17.5
  after), brighter than the detector's thresholds in normal and
  colour-vision-simulated sight, with its 3:1 contrast against ground and
  road kept. No line or route is named: the hue follows whatever rail
  colours RTD gives. Never light blue: that is the A Line, the airport
  train. Where it runs often it gets the same dashed spine as
  the express; one small plane seen from above, nose along the line, on a
  disc of ground, marks each continuous stretch the sheet draws. The build
  puts it on a straight clear of stops and bends, where airport routes meet
  if they do, else beside the most airport stops (never a route list), so
  DIA gets one mark and a long corridor does not repeat its plane. Where an
  airport bus shares a street with the
  express, they are two lines side by side, as rail lines are (#346): the
  express (with its shields and the street's other routes) stays where it
  is, and the airport buses ride beside it, a rail gap of ground away, in
  their own indigo with their planes. Each line's width comes from its own
  frequency in RTD's schedule, and neither is drawn wider than the street it
  splits. Which streets pair follows from the data, never a corridor list.
  Ink buses sharing a street, one box of numbers per street and ink buses
  under rail are unchanged. The express alone (a coloured named service) is
  drawn again over rail from the third sheet (zoom 12) on a rim of ground,
  below the stations, so it runs on to its station's mark instead of
  vanishing under the tracks (#348); further out it stays under rail, where
  drawn over it made a knot across the rail fan. A tap says "Airport bus", never RTD's
  category name. The shields and planes are placed before the labels, so
  labels and stop names keep clear of them, and they never stack.
- **Every route is drawn.** A bus street too short to read at a sheet's scale
  takes the weight of the street it joins; none is dropped for tidiness.
  Streets too close to tell apart at a sheet's scale are drawn as one street
  that carries the routes of both, only along the stretch where they run
  together: where one turns away, the other goes on with its own routes
  alone (Chris saw the AT drawn far down a street it never takes).
  `test/sheets.test.mjs` holds the rules.
- **Bus stations are rooms.** Where buses go indoors (the halls in
  `terminals.geojson`) RTD's route lines stop at the door. A hall at least
  five pixels wide on a sheet is drawn as a quiet filled shape, a shade off
  both the ground and the buildings round it in either theme, edged in a
  line that reads against it, under the streets and stops. From the zoom-12
  drawing (the first that serves 12.5) a hall that is a real room on the
  ground — at least ten metres across, its area over its longest reach — is
  drawn however few pixels wide it is there: transit centers from 12.5
  (["By zoom level"](Map-design#by-zoom-level)), and a room under five pixels wide at zoom 12 is still
  the place its streets end at (#568). The stops the build
  counted as the station's are not ringed, nor are stops only trains call at:
  the hall and the bar stand for them. Its shape is a squared room:
  the tightest rectangle round the surveyed outline, along its own lie,
  brought in until it covers the same ground. A street whose loose end is
  within ten pixels of a hall's wall is drawn onto the wall without
  the wander or gentle hook of its last few yards: it carries straight on
  to the wall, or turns square onto it, whichever bends it less. No street
  is drawn inside a hall:
  one that runs in stops at the wall, and one that runs on through the room
  is cut at both walls, so the room reads whole. A street that only clips a
  corner or edge of a hall (less than ten pixels of it inside) stays as it is.
- **More fudges for a clean bus drawing.** A loose end with a street of the
  same route a short walk away (110 m) is led to it, so a turnaround is a
  closed shape. Where two ways between the same corners enclose a strip
  under six pixels wide, the quietest side is not drawn and the sides drawn
  beside it carry its routes: a route that leaves a street and rejoins it a
  block later is no longer a notch. A route is carried only where its own
  RTD line runs beside the kept side too: one that came onto the strip from
  an earlier merge and never runs there is not carried on (#1213). A short
  side that only crosses the strip
  runs beside none, so its routes go on from its corners and are never drawn
  round the strip. A short stretch takes the weight of the busier longer
  street it runs into, not merely the longer one.
- **Streets meet at corners.** Before any of those rules run, every place
  two streets meet is made a corner both share: where one ends on the
  middle of another, where two cross, and where an end stops within a few
  pixels of a street (the end is led onto the street; the street does not
  bend to it). Nearby ends of identical routes and frequency keep their
  join when welding pulls them farther apart than a corner can reach.
  The join is restored after rings and strips are tidied, so closing a gap
  cannot make that cleanup move other routes to a different street. It
  meets the final ends and stays within the source corridor of every route
  it carries. Rings, strips and stubs are then judged between real
  corners. A strip is thin when its area over its length is under six
  pixels and it is at least three times as long as wide, so a small square
  block between streets that carry on past it is kept. Of a strip's sides
  the quietest goes, then one no street runs straight through. Two streets
  side by side tied by short links are one street. The same street said
  twice between two corners is drawn once. Where a street's two halves come
  into a cross street at corners a few pixels apart (under three slim
  widths), carry straight on across from each other, share a route and are
  at least as busy as the cross street between, the corners are one, half
  way: the link is not drawn and each half runs straight into it, without
  the hook of its last stretch. Along a street that nothing else meets, a stretch
  a class apart from the rest and shorter than a ring (32 pixels) takes the
  weight of the longer stretch beside it; a longer one is a real change of
  service and stays.
  A street that carries straight on through its corners and strays no more
  than two and a half pixels from a straight line is drawn on that line,
  its corners with it, and the streets that meet it there move their ends
  the same few pixels: no gentle bend either side of a cross street. A real
  bend strays farther and stays. The longest streets are set first.
  Where a street turns at a corner, the two pieces that carry on most nearly
  straight are rounded into each other over a few pixels (3 on sheet 1 up to
  9 on sheet 4), as a pen would take the turn, and a third street meeting
  them there ends on the curve; each street's own bends are smoothed over
  half that, so a curve has no facets. A street that carries straight on, or
  a corner where four or more meet, is left.
  Where two streets run between the same two corners and one bows well out
  past the other (a turnaround, out one way and back the other), the bow is
  drawn as one smooth curve that leaves each corner the way the street does
  and reaches as far out as it did: the route data along it bulges and
  pinches. The bow gives way to rail: where it would run against a line or a
  station's bar it is drawn tighter, down to half its reach, until it stands
  a line's width clear. The curve only smooths the street: it is drawn only
  where it stays within a street's width of it all the way, both ways. A
  loop round blocks is not a bow and keeps its own path, unless its own path
  runs against rail: rail is drawn wider than its track, so a turnaround
  beside a station is covered by it. Then the loop is drawn as the widest
  sweep that stands clear of the rail, or the one that stands clearest, as
  long as it stays within that clearance of the street. Its stops follow it.
  At Union Station's light rail this draws the 15 and FreeRide loop beside the
  E Line on sheet 4 and slims it to the concourse on sheet 3.
- **A stop's ring sits on its street.** The streets are drawn, not traced,
  so a stop at its true place can sit beside its line or between two. Each
  ring is moved to the nearest point of the nearest street, within two
  merge-widths or 100 m (`stopReach`), whichever is farther, that carries
  one of its routes, so a stop in a station's bay or set back from the road
  still sits on its line; stops that land ring on ring
  (the two sides of one street) are one ring with the routes of both. Two
  stops the same way round that land ring on ring but are not one stop (a
  station's Gate A and Gate B) are rings in a row along their street, each
  with its own name and routes. On a
  free route (one RTD names free: the FreeRide and the MetroRide), a stop
  each way either side of a crossing (two stops RTD names for the same
  crossing, on the same street with the same routes, 50 m apart or less)
  is one ring between them, at the crossing: the FreeRide's pair at every
  block. Other routes keep both rings.
- **A stop no trip calls at is not drawn.** RTD's stops layer can still
  name a route that no longer serves a stop (Ward Rd & W 61st Ave names the
  52). A stop the GTFS feed knows but no trip on the build's typical days
  calls at is left out of the build; one the feed doesn't know is kept. If
  the layer and the feed stop sharing ids, nothing is dropped and the build
  says so.
- **A line's curve into its last bar starts from the station**, fourteen
  pitches back along the line, not from the end of any tail track.
- **A hall is drawn over the streets that end on it**, so each ends flat on
  the wall.
- **Route numbers are said once, not every block.** A street is cut at every
  corner and each piece's list differs a little from the next. Pieces that
  carry straight on from each other are one street, and along it neighbours
  with the same list are one run. A label is the run's whole list, in one
  order everywhere (numbers by value, then names): never part of a list and
  a count of the rest. A run long enough for its list is labelled, the
  longest first, none closer than a sheet's spacing (170, 240 and 320
  pixels on sheets 2 to 4); the label sits within one block where a block
  holds it and runs on across cross streets only where none does. Nor is a
  number said twice within a phone's screen (390 px): a list is left off
  where every route it names is already named by a list that near it, so
  downtown's one-way pairs and parallel streets do not each repeat the same
  numbers (2026-12-15, lettering audit F6). A run too
  short for its list in one row has it in two, stacked beside the street
  and turned the way it runs, where the street is straight for their
  length. Where routes join and leave a street block by block and no run
  of one list holds it, the label runs on across runs and lists every
  route on the stretch it is lettered along, grown from the longest
  unlabelled run one run at a time, taking the neighbour that adds the
  fewest routes, in one row where the street can hold it and two stacked
  only where it can't. A street too short even for that is not labelled on
  that sheet, and a tap gives the list anywhere.
  Where RTD letters a street's stops ("... [ X Stop ]", 15th and 17th
  downtown), a bus stops only at its letter's stops, so a stop serves one
  group, not the whole list. There the routes are said once in a table, not
  along the street. Streets whose lettered stops share a letter and a route
  are one table (a one-way pair), titled with their names ("15th & 17th
  St"), with a row for each letter: the letter in a small square in that
  letter's own colour, then its routes, spaced, no commas. The colours go by
  row (slate, rust and green, `GROUP_INK`; a fourth row takes the first
  again), the same on the streets, on the stops and in the card, so a
  stop is matched to its row by colour as well as by its small letter. The
  table is a key on the screen, not a plate on the map (#198): from sheet 2,
  whenever one of the lettered stops is on the screen, it sits in a corner of
  the screen, a small card in the controls' style with the title in capitals
  and a row for each letter. Of the four corners (top left and right under
  the top edge, bottom left and right above the sheet and theme buttons) it
  takes one clear of the lettered stops and of the open card, keeps it while
  it stays clear, and otherwise moves to the clear corner covering the least
  of what a rider would lose under it, in this order: a place or station name,
  a Live alert mark (a closed stop's X first) or a rail line's letter, then a
  route-number list — the numbers a rider acts on (Principle 1) — then the
  network lines. Each is scored by what is actually drawn: a name the key's
  own keep-out has dropped is counted from its source box, and a route list
  held off by that keep-out from its own glyphs' tight box (centred and lifted
  as the page sets them, no pad grown round the street's run, which scored a
  clear corner as covered at Union, gate 484), so either still counts against
  its corner and sends the key moving when the map stops; a rail letter needs
  no source box, as its layer draws over collision and the key's keep-out
  cannot suppress it (#431). A corner
  covering none beats any corner covering some, and if every clear corner
  covers one the least-covering corner is taken and the key stays on screen.
  Only the key moves: names, route lists, alert marks and vehicles are never
  shifted or hidden for it. While the map moves it
  stays where it is and fades out if its corner comes over a stop or the
  stops leave the screen; once the map stops it fades in again, moved if
  need be. A tap opens the full table on
  the card, and the key goes while that card is open. A picked route is
  marked in its row: its number as the card's pressed chip, its letter's
  square ringed. The build gives each sheet's lettered stops' places in
  sheets.json (`groups`). On sheet 3
  the route lists along those streets are gone, and each lettered stop
  shows its letter on its street, in the table's square in its colour with a
  thin rim of ground, centred on the line at the stop's place as a rail
  line's letter sits on its line, so the street reads X Y Z block by block
  and matches the key. A square keeps off cross streets, rail, route
  numbers and names, moving along its street within its block as little as
  it must, and two that would touch both stay, moved apart: none is
  dropped. On sheet 2 the lettered streets carry no letters and no numbers;
  the key says what they are. On sheet 4 each lettered stop shows
  its letter in a small square in its colour in place of its ring. A tap on these streets, a
  lettered stop or the key lists the routes by letter. Routes on those
  streets that stop at no lettered stop are still listed along the street.
  The numbers are set just beside their street, a pixel and a half clear of
  its ink, never on it: on the line, the street shows between the figures
  and a comma reads as a dash.
  Nor on a stop: on sheet 4 each stop's ring keeps lettering off it.
  Nor on the street beside it: where another street runs within the
  figures' reach on one side (the other half of a one-way pair), they go on
  the other side, and a block crowded both sides leaves its label to another
  block of the street. A block is labelled only if it is longer than its
  figures and four pixels of air at each end, so a number never overruns
  the cross streets at its ends.
- **Lines change place gently.** Where a line joins or leaves a pack, the
  others slide to their new places over about 26 pixels each side, so the
  lines beside one that ends do not jog at its last station.
- **Continuous zoom changes the build as well as the page.** Each sheet's
  layers show for a band of zooms around its own. The zoom trial (#154)
  showed that drawing between sheets is not a page step alone. The build
  sets rail lines side by side at one zoom's pixel scale, so the zoomable
  map draws rail once for every two zooms and the page sets the space
  between lines. Each drawing places its lettering fresh, so the build plans
  lettering across zooms. The plan is #129. (Corrected 2026-11-27; until
  then this said the change was the page's alone.)
- **One lettering plan.** `npm run build:sheets` writes
  `public/data/lettering-plan.json` beside the sheets (#234, #156): every station
  name, station letter, line letter, hall name, bus-street name and route list
  once, with what it says, where its ink sits, its angle and size, the drawings
  it shows on, and the label it took over from if any. Each label's ink box,
  measured from the same glyph files the page loads, is the room it takes. The
  build carries labels from the widest drawing inward, rank by rank: an old
  label keeps its ground before a new one of its rank, a label missing from the
  fresh drawing stays while its room is clear, and a split route list hands
  over to its detailed successor. If a route list or street name's old and fresh
  places are both blocked, it tries the nearest clear place along its own
  alignment, alternating directions and going no farther than its own length
  (or 48 px for a short list); it never moves across the street. Every move is
  recorded with its collision. `npm run check:plan` reads the plan: no two
  labels' ink may overlap on a drawing, and a label on one drawing must be on
  the next within 2 px and no shorter unless the plan records why, as the
  consistency proposal sets out. A route list takes over from a street name
  only if its heading shows that name. A street name that goes with no such
  successor is a loss: the check accepts it only where the drawing's own record
  of the names it carried says it gave that name up there, and lists each one
  with its place and reason. On the five sheets, fresh placement leaves 125
  overlapping pairs and 3,181 unexplained zoom changes; the carried plan has no
  overlaps, unexplained changes or labels that go with nothing taking over.
  Nothing on the page reads it yet (#158).
- **Sizes run between the sheets; switches are zooms (#155).** Every size
  that has a value per sheet runs straight from one sheet's value to the
  next, so a drawing at one of today's five zooms is exactly today's drawing,
  and `drawSheet` takes any zoom from 8.75 to 16 without a sheet number.
  Each "which sheet" test is the zoom at which the thing comes in. Street
  merging is held in ground metres, not sheet pixels, so it only shrinks as
  the map zooms in: two streets drawn apart at one zoom are never joined
  again at a closer one.
- **A divided road is one line out to zoom 16 (#81, #240).** From zoom 14,
  the sheet draws the joined street graph as well; sheet 3 used to draw both
  carriageways. At 41st / Fox the I-25 express braid and its crossing ramps
  are gone, and the doubled bus ink on sheet 3 falls from 276.4 to 183.4 km
  (express 38.6 to 16.7 km; small loops 75 to 54). Broadway and Lincoln and
  the downtown one-way pairs stay two lines: they are different streets, not
  two carriageways of one.

---

This page is the "Five sheets" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#five-sheets).
