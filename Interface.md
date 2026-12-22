**In short:** one calm map, a few 44 px controls, panels that explain what was
tapped, search, and shareable links.

**Clean, at the quality of the best product design,** in this site's own
look rather than anyone else's: nothing on screen without a job, a few
controls all the same size (44 px), solid white with soft depth instead of
borders, and one typeface. The map
fills the screen; there is no title bar or tagline.

The controls:

- **Live** is the one labeled button, because it's the one that changes what
  the map means. Off, it's white with the word "Live". On, it fills with the
  live mark and the age of the positions ("Live, just now"), never a clock
  time (see "2. Live").
- **The key** is a button with an icon (a thick rail-colored line with a
  white station circle over a shorter, thinner ink line), the word "Key" and
  the time the map shows ("Weekdays, 9am to 3pm"). It opens on demand, and is
  open by default only on wide screens. It folds to its button while a panel
  is open.
- **Zoom:** touch screens get no zoom buttons, because people pinch.
- **Locate me** is an arrow that fills blue once it has found you, and you're
  a blue dot with a white ring. If it finds you outside RTD's area, the map
  stays where it was and says "You're outside RTD's area, so the map stayed
  here."
- **Whole network** is a button on the bottom row, to the left of Locate
  me, with four arrows pointing out, that zooms out to all of the network.
  On a phone it is the way to Boulder and Longmont from the opening view, so
  it opens with its words beside the arrows, then after five seconds folds
  to the arrows alone (its name stays for screen readers), leaving the
  corner clear. It hides while the whole network is on screen, where it
  would do nothing.
- **North up, flat.** The map can't be rotated or tilted, by drag, touch or
  keyboard, and a bearing or pitch in a link's hash is dropped. A rotated map
  had no way back, because there is no compass.
- **Bounds.** The map can't be panned far outside RTD's area: the routes'
  bounds plus a margin.
- **Map credits** sit in a small tab in the corner.

## Layout

Phone: full-screen map, with search at the top and the key under it, with
Live at the right of the key's row. A bottom sheet appears only when
something is open.

```
┌───────────────────────────┐
│ [⌕ Search lines, places | Lines] │
│ [key]            [● Live] │
│                           │
│           map             │
│                           │
│ (i)                  [➤]  │  credits, locate me
└───────────────────────────┘

after a tap:
├───────────────────────────┤
│ ───                       │  drag handle
│ Colfax & Pearl  stop 12345│
│ [15] Downtown     4 min ● │
│ [15] Aurora      11 min ● │
└───────────────────────────┘
```

The search bar is the top row, with a "Lines" button at its right end. The
sheet has three heights: peek (120 px), half, and full, measured from below
the search bar and key. It opens at a height that fits its content, up to
half. Drag or tap the handle (a 44 px touch target) to move between them.

Desktop (768 px and wider): search sits at the top left, 380 px wide, with
the key's button under it. The sheet becomes a card on the left, 380 px
wide, floating over the map under both.

Tab order from page load: search, Lines, the key, the map, then the map
controls. The map's accessible name says how to open things without a
pointer: "To open a route or place, use Search or Lines." Safari's Tab key
skips buttons and links by default, so every button and link gets an
explicit `tabindex="0"` as it's added to the page (`tabbable.js`); the order
is then the same in Safari, Firefox and Chrome.

One panel replaces popups. Esc closes it. Focus moves to the panel's title
when it opens and returns to where it was when it closes. Motion is reduced
when the user prefers it.

## Opening state

Live is off. Where the map opens is the first of these that applies:

1. **A shared link** opens on what it shares, and nothing moves it.
2. **Your location, if the browser already allows it.** The map opens on
   you at zoom 13.5 (about a 20-minute walk each way), with your blue dot.
   The bus lines around you are numbered from zoom 12, so at 13.5 they
   already carry their routes beside the street (see ["Bus routes"](Map-design#bus-routes),
   "Numbers"). The page never asks for your location
   on load: it checks the permission, and only an existing "allowed" counts.
   If you've started using the map before the position arrives, or you're
   outside RTD's area, the map stays where it is and says nothing. Safari on
   iPhone mostly answers "ask" unless the site is set to Allow, so most
   iPhones get the next case.
3. **Phones open on the middle of the service:** the box that holds the
   middle 60% of weekday service (trips times distance) east to west and
   north to south, worked out by the build from RTD's data
   (`scripts/lib/core.mjs`, `meta.bounds.core`). Today that is central
   Denver and west Aurora, about Wadsworth to Peoria, at about zoom 10: close
   enough to tell stations apart and read their names. It is framed between
   the search bar and key above and the buttons below.
4. **Wider screens open on the opening view, fitted to the screen.** The
   same opening drawing a phone gets, zoomed out only as far as a short
   screen needs so the network's southern end clears the bottom controls
   (never further out than the whole network). The Key stays one tap away
   on its button rather than opening with the map. A phone keeps the
   opening sheet's zoom unchanged. Why not the whole network at about 9.4:
   [docs/decisions/2026-12-22-1110-opening-widths.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/decisions/2026-12-22-1110-opening-widths.md).

**Whole network** is one tap from any of these. On a phone it frames the
full-strength network with 36 px of room each side for the names of the
places at its ends (Boulder), at about zoom 8.5, which is the overview: lines
and letters, no station marks (see ["By zoom level"](Map-design#by-zoom-level)).

Short screens (under 500 px tall) are framed like phones; on a phone held
sideways the map is framed beside the search bar and key, not under them.

Why not the whole network on a phone: at zoom 8.4 it put every station,
ten line-end signs and the Union Station sign in a strip a third of the
screen tall. Stations were a
few pixels apart, the signs and city names covered the lines, and nothing
could be read or tapped accurately. The whole-network overview answers "what
shape is the system"; someone on a phone is more often asking about a place.

Known limits: the service-weighted box reaches north to Thornton, so the top
third of a phone's opening view is the N line alone. Union Station has no
name in a phone's opening view: its name has nowhere clear of the lines
that meet there until about zoom 12.

- **Returning visitors** open where they left off, with Live as they left it.
  Someone who rides with Live on gets it back.

## What the opening view tells you

Without a card or a caption, the first screen answers:

- **What the network is:** every line in view, drawn by how often it comes.
- **What each line is:** rail letters along the lines. Bus lines are not
  numbered at this zoom (from 12 they are; see ["Bus routes"](Map-design#bus-routes), "Numbers").
- **Where the stations are, and what they're called.**
- **Where things are:** city and town names, kept quiet and off the lines.
- **That there's more:** the "Whole network" button.
- **How to see right now:** the Live button.

## One tap model

- Tap a vehicle (Live): vehicle details.
- Tap a station: the station, trains first. When it's closed, "Closed: no
  trains this week" (or the return date) comes first. Then buses, then
  parking.
- Tap a stop: the stop ("Stop 17731 · Southbound"), then only the routes that
  stop there.
- Tap a Park-n-Ride or transit center: the station if one is within 300 m;
  otherwise its own panel, with the spaces and the routes at stops within
  400 m.
- Tap an alert mark (Live): the alert.
- Tap a rail letter or a line-end sign: that line.
- Tap on or near lines: "Routes here", strongest first.
- Tap a FlexRide zone: a FlexRide panel, or the last row of a list when lines
  are there too.
- Tap anywhere else: "From here" for that spot (not built yet). A tap on
  nothing closes the panel.

Routes are opened from a list (Routes here, a station, search, Lines), from
their tag or letter, or by tapping near the line.

## Search

Search finds routes (by number, letter or name), rail stations, Park-n-Rides,
transit centers, landmarks, areas, street intersections, and bus stops (by
name or stop number). It does not find street addresses yet. Results are a
short list, at most eight, grouped as Routes, Stations, Places, and Bus stops;
a place's row says what it is (Park-n-Ride, transit center, landmark or area).
An area is built from the base map's own district names: directional parts
sharing a core that RTD's data also names ("Upper Downtown" and "Lower
Downtown", and the landmark "Downtown Aquarium") become a place named for the
core and its nearby city ("Downtown Denver"), found by the shared core
("Downtown") as well (#1007). Two street
names joined by "and" or "&" are a corner: a stop or place matches only when
both streets are in its name, in either order, with St/Ave/Blvd and
directions optional and a number matching only itself (17th is never 16th);
when no stop is at the corner, the nearest stops are offered and said to be
nearest, never shown as the corner (#966). An
exact route number comes first; trains come before buses on a tie. A route
shown by its timetable name is also found by RTD's map code for it ("BOND"
finds the Bound). When the
words typed are a station's or Park-n-Ride's whole name, that group leads,
so "Union Station" is the station, then the lines that go there. A station
typed by part of its name leads the lines and buses matched no better, and a
route matched better than the station still leads it (#549); a place whose
name starts with the typing leads a station that only has the word later, and
an area found by its whole shared name leads a place that only starts with
that word ("Downtown" leads with Downtown Denver, then Downtown Aquarium,
#965, #1007). Choosing a
result moves the map there and opens its panel. An empty result says so in
plain words.

It works by keyboard: the arrow keys move through results, Enter opens one,
Esc closes the list, and a screen reader hears how many results there are.
The stops file (1.5 MB) loads when the search box is first used, never at
page load; so do the search scripts.

A Park-n-Ride or transit center within 300 m of a rail station is found as
that station. A station's platforms are not listed as bus stops. A stop
number is matched from its third digit, so "15" is route 15 and "157" starts
stop numbers.

On today's sheets (#238) a route result steps to the closest sheet that
shows all of the route and picks it, as a tap on it does. A station or a
Park-n-Ride is shown on the first sheet at zoom 13 or closer, and a bus stop
on the first sheet that draws stops; the place is ringed until the next tap,
because the finger did not choose it. The card is the one a tap opens. A
stop's card adds its stop number, a Park-n-Ride's the routes at stops within
400 m, and a landmark's the rail station nearest it and the routes at that
station and at stops within 400 m.

Search is its own code, apart from the map (`public/js/search/`): `find.js`
holds the matching and the order, with no page in it, and `box.js` the box
and its list. Neither reads anything of the sheets. What happens when a
result is chosen is one function the map hands to it (`goTo` in
`public/js/sheets/main.js`), the only part the zoomable map replaces
(`test/search-find.test.mjs` fails if either file names the sheets).

## Highlight, don't list

Opening a route draws it over a white casing, fades everything else to about
20% (with MapLibre global state), and labels its two ends. The end labels
claim their space, so a city name beneath one gives way. Each stretch keeps
its own tier's color and dash. The panel shows one route at a time; a list of
20 routes in a popup is never the answer. On phones the panel is the bottom
sheet; on desktop it is the left panel. The map's opening view and every
"fit to route" leaves room for the panel, so the panel never covers what it
describes.

## Route panel wording

The headline is the midday figure with "weekdays, 9am to 3pm" beside it.
Where there is no midday interval, it comes from the periods the route
actually runs in, at the least frequent of them ("Every 10 min at rush
hours", "Every 12 min in the morning peak"), and a route with no interval
anywhere gives its trip count rather than "A few trips a day": the headline
never understates a route that runs often in one period (#1210).
Under it are Weekdays, Saturday and Sunday rows. First and last trip go on a
separate line, never beside the midday figure: the old popup read "Every 10
min midday on weekdays, 3:12am to 1:19am", which looked like a span of
frequency. When a route's stretches differ, a note lists them and the rows
say "here" for the stretch under the finger. A stretch with no weekday
service reads "No weekday service here; runs Saturday and Sunday". The panel
ends with a link to RTD's timetable.

On today's sheets (#162, #22) the panel is folded under the picked route's
card: the card keeps its two lines (the chip and name, then the ends and the
midday figure), and a row under them, "Times through the week", opens the
panel in place. Open or shut, it stays that way for the next route. Each row
says its own hours ("Weekdays, 6 to 9am", "Saturday, 9am to 3pm"), which
come from the build, never from the page. The rows are for the whole route:
the stretch note and "here" are not on the sheets, since which stretch is
under the finger is the drawing's to say. Data built before a row existed
leaves that row out.

When the feed's last date is past (#1198), the card says the schedule may be
out of date, with the date it runs to (`meta.json`'s feed end), under its
hint and above the fold: the frequency rows would otherwise read as current.
The comparison uses the device's date, since the route panel knows no time
zone.

The panel's words are their own code (`public/js/panel/route.js`): it takes
a route's directory entry and returns the rows, with no page and nothing of
the sheets in it (`test/panel-route.test.mjs` fails if it names them). The
sheets' page only puts it on its card.

Where a bus goes is read from its signs (GTFS `trip_headsign`), most common
first, without the route's number, "free" and any "via ...", and with RTD's
short forms spelled out (Stn, Ctr, PnR). An end at a rail station takes the
station's name. Words every direction's sign begins with that are not part
of any RTD station or facility name are the service's name, not a place, and
are dropped: the FreeRide's signs read "Free MallRide Civic Center" and
"Free MallRide Union Station" (RTD's old name for it), so it goes to Civic
Center and Union Station. Route 37's "40th & Airport" and "40th & Colorado"
share "40th &", which names places, so both stay whole.

## Stations lead with trains

A station's panel starts with its rail lines (bullet, where each goes, how
often), then the buses that stop there, then parking. An unserved station
says so first ("No train service right now" or "Trains return Nov 23").

## Lines list

A "Lines" button at the right of the search bar opens every rail line and
bus route in the panel, grouped as in the key (trains, then each bus tier),
so any route can be opened without finding it on the map. Each row opens
that route, and Back returns to the same row in the list. The search box
finds a route by number or name, so the list has no filter of its own. It is
also the keyboard path to every route.

## Shareable links

The URL reflects what's open (`#route=15`, `#station=…`, `#here=lat,lon`) and
when (`#at=sunday`, `#at=2026-11-27T18:00`, `#live`) in the older design;
on today's sheets it is the address below, so any view can be
shared or bookmarked.

The address is the share link (#14). It holds the current fractional zoom,
centre, open station and picked route, such as
`#14.35/39.72264/-104.99487/bus/ART` or
`#16/39.75360/-105.00067/station/89`. The station is named by RTD's id,
not its name, which can change; a route picked on an open station card
follows it (`…/station/89/bus/15`). The page rewrites it in place when
movement ends, a card opens or closes, or a route is picked. What the rider
opens over the map (a card, the search results, the Key, Go or Live) is one
history entry, so Back closes it and keeps the view; with nothing open, Back
leaves the page as before (#1139). Opening it restores the same view and the
optional station or route card, without moving the view. Closing the card
clears it. A plain visit keeps its plain address until the view changes. An
id the build does not know says so on a card, naming it.
An address that names no view or a centre off the map opens the default
view. Routes removed from the build are dropped from old links. A mode other
than Network follows the view as `?mode=live` or `?mode=go` (#400); Go's rider
position is never written. The chosen time (#11) follows beside it as
`?time=sunday` (or `?mode=live&time=sunday` under Live), weekday daytime
writing nothing; picking a time rewrites only that part, never the centre.

## Link preview

A link to the site shows the title "RTD system map", the page's description
and a picture (`public/og.png`, 1200x630): central Denver on sheet 2 in the
dark theme, the rail lines fanning out from Union Station past Ball Arena and
Empower Field, with the buttons and credit hidden. An old classic link
redirects to the front page, so it shows the same picture.
The build retakes the sheets' picture each time, from the site it just built
(`scripts/poster-build.mjs` runs `scripts/og-image.mjs`), and gives the
`og:image` link the picture's hash as `?v=`, so apps that keep a preview by
its address fetch the new one. `node scripts/og-image.mjs` makes it again by
hand from the live site. The browser tab says
"RTD system map", and the sheets' credit line says the map is unofficial.

## Printable card and slide

For meetings and public comment, the build makes a small handout card and the
same design as a slide (#188). Both carry the map's name, its address
(`map.chrisfnicholson.com`), a QR code that opens it, and a picture of the map.

- The card is 4 by 6 inches, printed on the light theme's ground so it uses
  little ink. Its map picture is a still of central Denver, the address is
  large enough to copy, and its QR code sits in a white 4-module quiet zone.
- `public/share/card-sheet.pdf` puts two cards on a US Letter sheet with crop
  marks, for printing at home. `public/share/card.pdf` is the single card for
  a print shop, and `public/share/slide.pdf` is a 16:9 slide in the dark theme
  used by the link preview.
- `scripts/card.mjs` draws them from the site just built, so the map picture
  is the drawing that goes live with it. The address comes from the page's
  `og:url`, the picture is centred on `sheets.json`'s hub, and the QR code is
  made by `scripts/lib/qrcode.mjs`; the card's address, routes and stations are
  not written into its code. `scripts/poster-build.mjs` runs it after the icons, and
  `npm run build:card` runs it by hand.
- The QR code is version 3-M, dark on white, and is checked by decoding the
  printed PDFs back to the map's address. A change to the card is approved by
  Chris before it is shared (the issue's done-when).

## The key

Always one tap away. The closed key is a button: its icon, the word "Key",
and the time the lines show ("Weekdays, 9am to 3pm"; later "Sunday, 9am to
3pm" or "Live, next 90 minutes"). The time is worded from `window` in
`meta.json`. Open, it lists:

- A one-line "An unofficial map of RTD buses and trains."
- **Buses:** how often a bus comes along a street, every route counted
  (`meta.classes`: only the classes the network has), each row a swatch of
  the street layer itself at its width, the busiest first; then "Rush hours
  only" and "A few trips", the part-time route lines. There is no row for
  tier `none`.
- **Trains:** each rail line with its bullet, where it goes ("A to Airport"),
  and a "How often" column.
- **On the map:** Rail station; the hub ("Union Station, where the most
  lines meet", its name from the data) while its ring is drawn; "Closed: no
  trains this week"; Park-n-Ride; Transit center; Bus stop, when zoomed in
  close; "FlexRide: book a ride in this area".
- **Live**, only while Live is on: a train (the first rail line's arrow) and
  a bus, each "zoom in to see them" below the zoom their layer starts at,
  and the dot on the Live pill in words: fresh (pulsing, positions up to
  `STALE_S` old, 2 min), stale (dimmed and still, nothing newer), off
  (gray). The words are `dotStates` in `public/js/age.js`. The alert mark
  joins this list when alerts are drawn.

**The key draws nothing of its own.** Every mark in it is the map's: a
station, sign or vehicle is the map's image (`addSymbol`, by the same id the
layer asks for), shown at the size its layer draws it at the map's zoom now
(the layer's `icon-size`, worked out for that zoom by `public/js/evaluate.js`
from the layer definition itself, so no size is typed twice). A closed
station and a bus stop are drawn from their circle layer's paint, FlexRide
from its fill's hatch and its edge's dash, and
each bus row's swatch is its layer's own width, color, dash and cap at zoom
13 (the street layer for the classes, the part-time layers for the rest). The station row follows the zoom: below 9, "Rail stations: zoom in
to see them"; from 9 to 11 the tick or dot for a one-line station and for
one across the most lines (both picked from the data); from where the
capsule is at least half crossfaded in (10.625), the capsules. The hub's
row is there only while its ring is at least half drawn (9.8 to 10.625).
Marks that arrive only closer in (closed stations, signs, stops, FlexRide)
are shown as they first look once faded in, since the row says what they
are. The key's marks are drawn again
when it opens, when the zoom settles while it is open, on a theme change,
and when Live turns on or off. Each image has an alt naming the mark ("Small
tick across the lines", "Train arrow"). The key's button icon and the rail
bullets in the Trains list are the interface's own, not marks on the map.
- A note: not affiliated with RTD, and when the data was updated.

On the production sheets map the same promise, in its own form (#492,
2026-12-13): a Key button above the theme button opens a panel listing, for
the drawing on screen, first how often buses come (the busiest streets first,
each swatch the street layer's band, spine and ink at that drawing), then
trains (the solid line, the letter bubble, the station tick or dot), the
express shield and airport plane with their pale dashed spine, route numbers
by a street, a bus hall, and lettered stops. Stop rings join on sheet 4
(zoom 16), and the part-time dashes are shown at every drawing, where they
are drawn — close in as well as far out, so a part-time street (and a snapped
part-time excursion on its all-day street) never reads as an all-day line
(#82). Every swatch is taken from `public/js/sheets/style.js`'s
constants (`public/js/sheets/key.js` builds the rows), so the key cannot
drift from the map. The stop-group box (#198) is separate and unchanged.

Other times are a secondary, opt-in feature under the title (#11, built
2026-12-14; decided 2026-12-13, #233): a line naming the time the lines are
drawn for ("Showing Sunday, 9am to 3pm", hours from the build's windows)
and four picks — Weekday daytime, Weekday evenings, Saturday, Sunday —
reader-picked, never switching to now on its own. Picking one redraws the
streets at that time (each street carries its measured class there; a
street with no bus then is a faint hairline, a few trips then the dotted
part-time line far out) and writes `?time=` in the address. While Live is
on the picks sleep and the line reads "Live, next 90 minutes"; Live off
brings the chosen time back. A day and time you pick is not built.

It shows what a symbol means, not statistics about it: no route counts.
Rows appear only when the data has that thing (the closed-station row only
when a station is closed). It has no layer toggles: Live is the one switch
that changes what the map shows. When it scrolls, the title stays put and a
"More below" hint shows.

## While it loads

The page shows the map's frame, the key, and a quiet "Loading the
network…" line at once; transit lines draw as soon as they arrive, even
before every basemap tile is in. The attribution is a small "i" button on
phones, not a full-width bar.

The shipped MapLibre 6.19.0 bundles use class static blocks, which Safari
on iOS first supported in 16.4.
[WebKit release notes](https://webkit.org/blog/13966/webkit-features-in-safari-16-4/).

If the map's startup module fails, the loading sketch stops and the status
line says so. A parse error means the browser is too old to run the map, so
the line asks the rider to update their device or open the map on a newer
one. A browser with no WebGL (or one whose WebGL context creation fails,
MapLibre's `GPUInitializationError`) gets a different message (#548): the map
needs WebGL (graphics acceleration), and a reload will not give it one, so
the line says to turn on hardware acceleration, update the browser or open
the map in another browser, and links to RTD's own schedules on RTD's site,
which still work there. Any other failure asks the rider to reload, as does
a WebGL context lost mid-session: the browser had WebGL, MapLibre tries to
restore the context, and the reload advice shows until it does. The choice
follows the failure itself, never the user-agent version, so it covers any
browser too old to parse the bundle, not only older iOS. A different vendor
build for iOS 15 would still need device verification (#275).

---

This page is the "Interface" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#interface).
