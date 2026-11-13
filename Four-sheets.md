The site's front page: a second way of drawing the same data, built to be
finished before it is clever. Think of four printed maps of the district, each drawn
for one scale on a phone, each complete: every rail line and every bus route
is on every sheet. The page rests only on a sheet. A scroll or a pinch goes
to the next sheet the way it was heading, however short it was (a tenth of
a zoom level by wheel, a quarter by pinch, so two fingers dragging the map
do not change it); carried more than a third of the way past that sheet it
goes on to the one after. The move is counted from where the reader's zoom
began, not from the sheet shown, so a second scroll that catches the map on
its way to a sheet carries on to that sheet and never sends it back. Issue
#117 holds the work.

The sheets are `public/index.html`. The map they took the front page from is
the Classic map, `public/classic/index.html`; the sheets do not link to it.
Each page finds its files wherever it is served from: the front
page asks for them from the site's root, so it also works at any address
Cloudflare answers with it (the site has no 404 page, so that is every address
with no page of its own, the old `/sheets/` among them), and the classic
map's scripts ask from where the scripts are. Both pages read the address the
same way (`#zoom/lat/lon`), so a link made on the classic map when it was the
front page opens the sheets at the same place. The checks in `qa/` read the
classic map and find it with `qa/lib/where.mjs`: `/classic/` on a site that
has a page there, the root on a build from before. `test/pages.test.mjs`
holds these rules.

| Sheet | Zoom | What it adds |
|---|---|---|
| 1 | 10 | The network: rail lines whole, every bus street by how often a bus comes, the hub and line ends named. Tap a line for its routes. |
| 2 | 12 | Every station named, route numbers along bus streets. |
| 3 | 14 | One-way pairs on their own streets, names of the main streets. |
| 4 | 16 | Every stop, buildings, platforms apart from each other. |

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
  name carries their letters in a small row beneath it: each side's lines
  together, by letter, the side with the first letter leading (a list, read
  as one, not the order the lines lie across the bar); a bar far from the station's first is named again with
  its own lines, and a near one puts its letters on the first name. A hall
  long enough is lettered down its length with what it is ("Bus concourse"
  where the data says underground, "Bus station" otherwise), and street
  names give way to it. A place the ground map names the same as a station
  is not lettered twice. Places are named by rank: cities and towns on
  sheets 1 and 2, a city's neighbourhoods on 3 and 4 (its own statistical
  neighbourhoods before smaller ones), the most important first. A place's
  name gives way to rail, line letters and station names, but not to bus
  streets: it sits over them on its halo, and route numbers give way to it.
  The largest cities (Denver, Boulder, Aurora by the tiles' rank) are set a
  size up and a step clearer than the busiest bus street. A register entry
  ("... Historic District") is not a place name and is not set.
  From sheet 3 a bus street is named from its stops: the street most of
  the stops its routes serve along it give (RTD names a stop "Colfax Ave &
  Hudson St"), set beside the street like its route list, in a quieter
  grey, on a stretch no list is on, about once a screen. Route lists are
  placed first, so a name never costs one. The streets between bus streets
  keep the ground map's names, shortened ("W 13th Ave"), on the centreline,
  at about 3:1. Lines that end over a bus station's hall end at the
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
  is bridged. A line weight holds for a few blocks: a short stretch takes the
  weight of the longer stretch of the same routes it runs into, so one
  service is never dashes of different weights. Where the list of routes
  changes the service does, and a short stretch is never drawn heavier than
  its own buses by a street of other routes: a heavy street does not run on
  past the corner its routes turn at. (A tick a few pixels long may lose
  its weight to the pale street it ends, and a blip between two stretches
  that agree takes theirs.) A short end that leads nowhere (under 25 px from its
  loose end to the first corner where streets part, however many pieces it
  is in) is left off; this is the one thing not drawn.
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
  round at a station ends at the station, not in the open beside it.
  An end at a bus station's hall is not led on: that is where its buses go.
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
  three don't read as steps). Each step is 1.6 times as wide as the one
  below, the busiest as wide as the sheet's rail, none under a pixel; their
  greys are evenly spaced in lightness, and the quietest reads clearly in
  both themes (in the dark, where a thin line of light reads faint, more
  so). The opening sheet steps more steeply (1.9), so its quiet step is a
  one-pixel hairline, half a lightness step nearer the ground: there it is
  the whole outer street grid, and the sheet's job is where service is
  frequent, so the frequent streets read first and the grid sits back. Rail reads first by its colour: in each theme the busiest bus grey
  has less contrast with the ground than any rail line, by at least 15%.
  The page takes each line's colour from RTD's data (the build lists them
  in `sheets.json`) and, where one is too dim for that, lifts it in the dark
  (lighter, same hue, keeping its share of the most chroma that hue can
  have, so deep red lifts to a bright red, not salmon) or, in the light, darkens it by at most a shade; a
  colour that would need more (lime, gold, orange, sky blue on cream) keeps
  RTD's colour and gets a thin casing of itself, darker. Pure white is for
  station marks. A stop's ring on sheet 4 is wider than the busiest street.
- **Every route is drawn.** A bus street too short to read at a sheet's scale
  takes the weight of the street it joins; none is dropped for tidiness.
  Streets too close to tell apart at a sheet's scale are drawn as one street
  that carries the routes of both.
  `test/sheets.test.mjs` holds the rules.
- **Bus stations are rooms.** Where buses go indoors (the halls in
  `terminals.geojson`) RTD's route lines stop at the door. A hall at least
  five pixels wide on a sheet is drawn as a quiet filled shape, a shade off
  both the ground and the buildings round it in either theme, edged in a
  line that reads against it, under the streets and stops. The stops the build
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
  under six pixels wide, the quietest side is not drawn and the others carry
  its routes: a route that leaves a street and rejoins it a block later is
  no longer a notch. A short stretch takes the weight of the busier longer
  street it runs into, not merely the longer one.
- **Streets meet at corners.** Before any of those rules run, every place
  two streets meet is made a corner both share: where one ends on the
  middle of another, where two cross, and where an end stops within a few
  pixels of a street (the end is led onto the street; the street does not
  bend to it). Rings, strips and stubs are then judged between real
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
  a line's width clear.
- **A stop's ring sits on its street.** The streets are drawn, not traced,
  so a stop at its true place can sit beside its line or between two. Each
  ring is moved to the nearest point of the nearest street, within two
  merge-widths, that carries one of its routes; stops that land ring on ring
  (the two sides of one street) are one ring with the routes of both.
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
  holds it and runs on across cross streets only where none does. A run too
  short for its list in one row has it in two, stacked beside the street
  and turned the way it runs, where the street is straight for their
  length. Where routes join and leave a street block by block (15th and
  17th downtown), no run of one list holds it: there the label runs on
  across runs and lists every route on the stretch it is lettered along,
  grown from the longest unlabelled run one run at a time, taking the
  neighbour that adds the fewest routes, in one row where the street can
  hold it and two stacked only where it can't. A street too short even for
  that is not labelled on that sheet, and a tap gives the list anywhere.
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
- **Made for continuous zoom later.** Each sheet's layers show for a band of
  zooms around its own, so drawing between two sheets is a later step that
  changes the page, not the build.

---

This page is the "Four sheets" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#four-sheets).
