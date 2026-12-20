**In short:** six rider jobs, in order: see the whole network, use Live, tap
anything, look at other times, search, and understand rail and transfers.

## 1. See the whole network

This is the map itself: what opens on a wide screen, and one tap ("Whole
network") from what opens on a phone (see ["Opening state"](Interface#opening-state)). It shows every
route RTD runs, drawn by how often it comes on a typical weekday, 9am to 3pm:

- Routes every 15 minutes or better are bold and unmistakable.
- Less frequent routes get progressively lighter.
- Rush-hour and few-trip routes are dashed or dotted and faint.
- Rail lines are the strongest element, in their official colors.

Rail lines carry their letter, and stations their name, where it can be read
as theirs (see ["Map design"](Map-design)). Bus streets carry no number at this view;
from zoom 12 each carries the list of its routes beside it (see ["Bus
routes"](Map-design#bus-routes), "Numbers").
Stations without trains for now are drawn gray (see "Station service").

*Done when:* someone who has never seen the map can point to the frequent
routes near a named place within 10 seconds.

## 2. Live: what's running now

**Modes (#400).** One segmented control at the top, always on screen:
**Network | Live | Go**. Network is the map as it always was and the default
when the page opens. Live is the Live described below, under that name; the map
does not move when it is chosen. **Go** is for catching a bus: it keeps Live's
vehicles and alerts and adds, around the rider:

- each vehicle heading toward them as a compact marker, like the departures
  map Chris gave as the reference: a small filled pill with the route number
  inside and a pointer on the side it is heading. Nothing is written beside a
  marker. Its colour comes from RTD's data (a rail line's own GTFS colour; a
  bus's service tier, in the order the data's frequencies give). The first
  marker, the bus being caught, is larger than the rest. Markers never sit on
  each other, on a neighbour's pointer or on the rider's dot; one with no
  clear place is not drawn, and its route is still in the list;
- (hidden for now, 2026-12-12, #468: the code stays behind one switch, `SHOW_LIST` in go-view.js; the map is padded for the mode switch only, and the rider sits in the clear area below it)
  one list at the bottom, "Coming toward you": a row a route, soonest first,
  four at most, each with the marker's badge, which way it is going
  (Northbound, Eastbound…, from the vehicle's own heading), when ("3 min"
  from RTD's prediction at a stop near them where the feed has one; "est.",
  straight-line distance at a walking-pace bus speed, where it does not) and
  how far. Tapping a row says "this is the one I'm catching": it becomes the
  first row and the large marker. Under the rows, one line: how many more are
  heading this way or the nearest stop, the alerts nearby, and why this is from the
  map centre when it is;
- a quiet map: the network's lines, stop rings, RTD's lettered stops (X, Y, Z, #470) and alert badges are drawn at
  under half strength and Live's small marks for other vehicles are left out,
  so the markers are what the eye lands on. Names keep their full strength.
  Leaving Go puts every value back;
- Go-only collision experiment (#496, Chris 2026-12-13): vehicle icons allow
  overlap and ignore placement, including the route text baked into their images.
  Names no longer give way to vehicles; a bus may cover its own stop name.
  This intentionally relaxes Principle 4 in Go to measure Principle 2's refresh
  cost while preserving every reported position and heading (Principle 1).
  Live and Network retain their existing placement. This is a draft experiment,
  pending the measured before/after decision, not approval to extend it to Live;
- less furniture: the search folds to a round button at the top right, beside
  the mode switch, and opens to the full field when tapped; the zoom steps,
  the theme button and the key step aside until Go is left.

Entering Go is the rider's own action, so it uses the opt-in location of #386
under the same rules: the browser is asked once, only on that tap; location
centres the map on the rider once, and panning is never fought. With location
off or denied, Go works from the map centre ("From here") and says so.
Location that Go turned on goes off again when Go is left, so Network and
Live are as they were; location the rider already had on stays on. The
rider's position stays in the page's memory: not in the address, history,
storage or any request. The relay is asked for predictions at the stops
nearest the map's centre rounded to about a kilometre, the same area the map's
own requests already show. The mode is in the share link
(`#14/39.72/-104.99?mode=go`), never Go's rider position; a link that opens in
Go asks for nothing and works from the map centre. The control and Go's list
are keep-out rectangles like every control (#366): names stay out from under
them. The control fits a 375 px phone with the Live age pill inside
its segment.

Live, as before: one button's worth of behavior, now a segment. Turning it on redraws the same
map for right now:

- **Frequency:** lines are drawn by how often they run over the next 90
  minutes of today's service, in the same tiers.
- **Lines that aren't running now** stay as faint hairlines, so the network
  keeps its shape. Each says when it starts again.
- **Calendar:** holidays and service changes come from the feed's calendar,
  so on Thanksgiving Live shows Thanksgiving service.
- **Vehicles:** every vehicle is on the map at every zoom while Live is on
  (2026-12-09): small heading dots when zoomed out, growing without a jump
  into the usual pins; bus route numbers from zoom 12, train letters from
  9.75. Vehicles jump to each newly reported position — no glide, tween or
  easing between reports, in Live, Go or anywhere (2026-12-12; "Smooth in
  use"). Feed updates still land while the map is panned or zoomed, and
  off-screen vehicles are drawn. A fade
  multiplier on route-line opacity (default 1, no fade) sits on top of the
  Live line drawing; Chris picks its value from review captures. Tapping
  Live never moves the camera. The dots are drawn at their own size (about
  6 px at zoom 9 to 8 px at zoom 12, with a long visible heading tip), not a
  shrunk pin. A bus number sits beside its own pin, on the side that is clear of
  map labels (station, place, street and route names); pins may overlap each
  other, numbers never cover a name, and a pin ringed by labels shows no number.
- **Names win over Live's vehicle bodies (#622):** a body is drawn above
  its drawing's lines and under every label in that drawing (station, place,
  street and route names, line letters and badges), so a capsule never covers
  a name. The vehicle's reported position and heading do not move (Principle 1);
  only the paint order changes.
- **Vehicle-marker v5 (choice pending):** Live and Go use level-text capsules
  with slightly tighter, even side padding. At zoom 10 until bus capsules
  take over at 12, a bus dot has a short attached nose on its reported
  heading; an unknown heading keeps a plain circle. Below 10 the dots stay
  round. The circle's centre, radius and service-colour fill stay fixed.
  Dark bus dots use a thinner, softer rim and no shadow so their field does
  not look busier than light; the fill is not faded. Principles 1 and 2 keep
  facts and visibility ahead of the calmer silhouette (5 and 6). Closed-stop
  Xs and route-alert ! marks are unchanged; #447 tracks their prominence.
- **A train off its track is drawn fainter**, at 45%: one more than 200 m
  from its own line's track, as the map draws it (the routes file, read in
  the page and measured at each update; `public/js/track.js`). That is a
  train laid over in a yard or on a tail track past a line's end, or
  running on another line's track to get there, and drawn at full strength
  in a park it read as an error. Measured 2026-11-07 over twenty minutes of
  RTD's feed (952 positions of 52 trains): trains in service came within
  120 m of their line, 83% within 30 (the 120 is the A between 61st / Pena
  and the airport, where RTD's drawn line runs about 100 m off the real
  track); trains at an end platform within 95 m. Trains in the Union
  Station yard were 226 to 310 m off, so 200 leaves 80 m on each side.
  Trains on tail tracks past an end measured 130 to 380 m: past Wheat
  Ridge / Ward Road and Littleton / Mineral (230 to 380) they are faint,
  past RidgeGate (130 to 196) and Lincoln not. A T running on another line's
  track to or from a yard is faint when it is that far from the T's own
  line. A line the map has no track for is never judged.
- **Alerts:** RTD's service alerts are drawn where they apply.
  - A line with no service, a detour, or major delays gets an alert mark on
    its bullet or tag.
  - A closed stop or station is crossed out.
  - An elevator outage shows on its station.
  - Tapping a mark shows RTD's text.
  - Only alerts in effect now that change service are drawn. The rest are in
    the panels.
  - A line whose alert stops all its service draws as not running, but only
    when RTD's alert names the line itself (not one trip, stop or direction
    of it) and is in effect now. A canceled trip leaves its line drawn
    normally, with its alert mark.
  - An elevator badge needs the alert's headline to be about the elevator; a
    closure that only says to use one stays a closure.
  - Marks go under place and station names, which are never covered. A line's
    mark always draws; its tag (the route) shows where there is room, so the
    whole-metro view shows a warning on each affected line and the letters
    appear as the map zooms in.
  - The alert's link is offered only if it is https. The popup's styling is
    its own: other popups look the same with Live off.
  - "Live alerts aren't loading" shows only when positions are fine and there
    are alerts on the map; late or missing positions come first.

While Live is on, the button reads "Live, just now" with the live mark: the
age of the positions shown, never a clock time. Under 30 seconds old it says
"just now"; after that "1 min ago", "2 min ago", and so on, redrawn every few
seconds as time passes, not only when positions arrive. Past two minutes the
dot stops pulsing and dims, and the age stays on the pill. Before the first
positions arrive it reads just "Live". Tapping it again returns to the full
map.

Below zoom 12 the map says once "Zoom in for route numbers." — every vehicle
is already drawn there, only the numbers wait. It never tells you to zoom in
to see a vehicle. It waits for the zoom to rest for a moment, so a pinch
doesn't make it chatter, and goes after a few seconds. A loading or failure
line takes its place.

If RTD's live feeds fail, Live still shows the schedule for now and says
plainly that positions and alerts aren't loading.

**Live 1 (#324)** adds positions to the continuous map; the 90-minute
frequency drawing, not-running hairlines, alerts and vehicle panels follow
later. Line widths still show the usual schedule. The Live button sits
below search, stays available at every zoom and names the age of the feed's
positions. Old positions stay in place with their age and a persistent plain
warning, rather than silently disappearing. A loading/failure warning replaces
zoom guidance until the feed recovers. The zoom guidance waits 600 ms after
zooming stops and fades after seven seconds; panning does not repeat it.
Arrows jump to each reported position, with no extrapolation and no movement
between reports; reduced motion disables the pulse. Their rim separates vehicles
from the network in both themes; trains carry an upright route letter, and
bus numbers yield to each other when they overlap.
Each visible train keeps its upright letter with its arrow, even where
other labels compete for that space. Bus numbers start at the fractional
camera zoom 14.5, independently of the symbol layout's integer zoom. Turning
Live off forgets its snapshot: turning it on again waits for its own first
positions. A warning keeps the stop-group key clear throughout its appearance
and fade, and the words fade with the bubble. First keyboard activation
keeps focus on Live while its optional code loads.

*Done when:* someone can say within 10 seconds which lines near a named place
are running often right now, and whether any of them has a problem.

## 3. Tap anything and it explains itself

One tap opens a panel for whatever you touched. Panels answer "when's the
next one?" and "is anything wrong?" in either view, Live or not:

- **A stop:** its next departures by route and direction. Each is live where
  RTD has a prediction ("4 min", with the live mark) and scheduled otherwise
  ("9:41 pm"). The panel also gives the stop number and whether the stop is
  accessible.
- **A station:** the next trains on each line and direction, then the buses
  that stop there, then parking (spaces, fees). An unserved station says so
  first.
- **A line**, opened from a stop, a station, search, the Lines list, or its
  tag or bullet on the map:
  - It's highlighted end to end and everything else fades.
  - The panel shows where it goes, how often it runs through the week and
    right now, its first and last trips, alerts, and (in Live) its vehicles.
- **A vehicle** (in Live): its route, where it's headed, how late it is, and
  how full.
- **A FlexRide zone:** what it is, its hours, and a link to RTD to book.
- **Anywhere else, "From here":** every route within about a 10-minute walk.
  - Each row shows the route's bullet, where it goes, how often it runs, its
    next departure, and the walk to its stop.
  - Rows are sorted by how often the route runs at the time the map shows,
    then by walking time.
  - Rail within about a 20-minute walk is included.
  - "Near me" does the same for your location.
  - The browser owns the location prompt and how long an answer lasts (iOS Safari's default is one-time, then a 24-hour grant; the rider can change it in Settings), so the map asks at most on a tap, remembers only the rider's on/off choice, and never calls geolocation on load unless permission already reads "granted" (#386).

Built on today's sheets (2026-11-27, #13): a stop's and a station's card
show the next departures, live where RTD has a prediction and scheduled
otherwise (see "Departures", "Live times on a card"). Alerts in panels and
the vehicle panel followed with Live on the zoomable map (2026-12-14, #13):
a stop's, station's and line's card shows every in-effect alert naming its
stops or routes, while alerts are arriving fresh (see "Alerts on a card"),
a line's card lists its vehicles now, and tapping a vehicle in Live opens
its panel — route, where it is headed and its next stop, how late it is
when a prediction matches its trip, and how full. The words are their own
code (`public/js/panel/alerts.js`, `public/js/panel/vehicle.js`), like the
departures panel's.

*Done when:* someone can answer "when's the next bus I can catch from here?"
in under 20 seconds, and "what's the most frequent bus within a 5-minute walk
of this address?" in under 30.

## 4. Other times of the week

Decided 2026-12-13 (#233, Chris): the map stays a picture of service at one
time, weekday daytime (the build's 9am–3pm measure), as it is now. Most
transit maps work this way: it shows what the system offers, not what is
running this minute, and someone looking late at night may be planning the
next day and want the full map. The key says so ("Weekdays, 9am to 3pm").

Other times (Weekday evening, Saturday, Sunday) are a secondary,
opt-in feature in the Key (#11, built 2026-12-14, after PMTiles #297 landed):
the build measures each street at those times as it measures weekday midday,
and the page switches between the measured classes by the chosen time.

- The reader picks the time; the map never switches to the current time
  on its own. (Live is separate: it shows the next 90 minutes.)
- The map redraws for the time chosen, and the Key says which, under its
  title ("Showing Sunday, 9am to 3pm"), with the hours from the build's
  measured windows.
- The choice is part of the link (`?time=sunday`), so "Denver's Sunday
  network" can be shared.
- Turning on Live replaces the chosen time with now (the chooser sleeps).
  Turning it off returns to the chosen time.
- A day and time you pick remains unbuilt: the three typical times above
  are the Key's choices.

## 5. Find anything

One search box for routes (by number or name), stations, Park-n-Rides, stops
(by name or stop number), landmarks, street intersections, and street
addresses.

Built so far: routes, rail stations, Park-n-Rides and transit centers, bus
stops (on the classic map 2026-11-06; on today's sheets 2026-11-27, #238),
landmarks (2026-12-19, #965) and street intersections (2026-12-19, #966).
Street addresses are not built.

## 6. Understand rail and transfers

Stations are clear and labeled. Where several rail lines share track, they are
drawn side by side, never on top of each other.

## Later

- **Places worth going (V3).** Once you're zoomed in to a neighborhood,
  places you might want to go fade in, from the points-of-interest database
  the project has access to. Which database, and how it's updated and
  licensed, is an open question.

---

This page is the "What people can do, in priority order" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#what-people-can-do-in-priority-order).
