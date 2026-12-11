## 1. See the whole network

This is the map itself: what opens on a wide screen, and one tap ("Whole
network") from what opens on a phone (see ["Opening state"](Interface#opening-state)). It shows every
route RTD runs, drawn by how often it comes on a typical weekday, 9am to 3pm:

- Routes every 15 minutes or better are bold and unmistakable.
- Less frequent routes get progressively lighter.
- Rush-hour and few-trip routes are dashed or dotted and faint.
- Rail lines are the strongest element, in their official colors.

Rail lines carry their letter, and stations their name, where it can be read
as theirs (see ["Map design"](Map-design)). Bus lines carry no number yet (see ["Bus
routes"](Map-design#bus-routes), "Numbers").
Stations without trains for now are drawn gray (see "Station service").

*Done when:* someone who has never seen the map can point to the frequent
routes near a named place within 10 seconds.

## 2. Live: what's running now

One button, always on screen, labeled **Live**. Turning it on redraws the same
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
  9.75. Vehicles jump to each new position rather than gliding. A fade
  multiplier on route-line opacity (default 1, no fade) sits on top of the
  Live line drawing; Chris picks its value from review captures. Tapping
  Live never moves the camera. The dots are drawn at their own size (about
  6 px at zoom 9 to 8 px at zoom 12, with a long visible heading tip), not a
  shrunk pin. A bus number sits beside its own pin, on the side that is clear of
  map labels (station, place, street and route names); pins may overlap each
  other, numbers never cover a name, and a pin ringed by labels shows no number.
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
Arrows glide only between reported positions (700 ms), with no extrapolation;
reduced motion disables the glide and pulse. Their rim separates vehicles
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
the vehicle panel are not built; the vehicle panel and alert marks on the
map wait for Live on the zoomable map (#251).

*Done when:* someone can answer "when's the next bus I can catch from here?"
in under 20 seconds, and "what's the most frequent bus within a 5-minute walk
of this address?" in under 30.

## 4. Other times of the week

The full map shows weekday daytime, and its key says so. The key also offers
Weekday evening, Saturday, Sunday, or a day and time you pick:

- The map redraws for the time you chose, and the key's title says which.
- The choice is part of the link, so "Denver's Sunday network" can be shared.
- Turning on Live replaces the chosen time with now. Turning it off returns
  to the chosen time.

## 5. Find anything

One search box for routes (by number or name), stations, Park-n-Rides, stops
(by name or stop number), landmarks, and street addresses.

Built so far: routes, rail stations, Park-n-Rides and transit centers, and
bus stops (on the classic map 2026-11-06; on today's sheets 2026-11-27, #238).
Landmarks and street addresses are not built.

## 6. Understand rail and transfers

Stations are clear and labeled. Where several rail lines share track, they are
drawn side by side, never on top of each other.

## Later

- **Places worth going (V3).** Once you're zoomed in to a neighborhood,
  places you might want to go fade in, from the points-of-interest database
  the project has access to. Which database, and how it's updated and
  licensed, is an open question.
- **Spanish.** The interface in Spanish, chosen from the device's language.

---

This page is the "What people can do, in priority order" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#what-people-can-do-in-priority-order).
