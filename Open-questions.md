**In short:** the decisions still open (combined-service threshold, alert
filtering, vehicle zoom, names and director districts) stay here with their
evidence; resolved ones stay as history.

- **Shared streets by combined frequency (decided 2026-11-08):** each
  street is drawn once at the rider's combined rate (see ["Bus routes"](Map-design#bus-routes)). The
  busiest are no longer capped at rail's width on sheets 1 to 3 (decided
  2026-11-15, decision log). Still open: the right threshold for strands against a core line
  (six routes today).
- **Span (decided 2026-11-08; resolved 2026-12-13, #233):** "Frequent" does
  not also require all-day service. A strict test (4 or more departures in
  every hour from 6am to 8pm) leaves only 4 routes: FreeRide, 15, 31, and
  SKIP, and even 15-minute rail fails it at the edges of the day. Lines keep
  the frequency of the window the Key names. Resolved by #233 (Chris,
  2026-12-13): the map stays at one time, weekday daytime ("Weekdays, 9am
  to 3pm"), not as a stricter tier and not switching times on its own.
  Span at other times (Saturday, Sunday, evening) shows in the secondary,
  opt-in Key chooser built under #11 (2026-12-14), picked by the reader:
  a street draws at the frequency of the window the chooser names, as at
  weekday midday.
- **Rail frequency (decided, weights open):** weekday midday, A, C, E, G, R,
  T, and W run every 15 minutes; N every 30; and B hourly. (The feed's D
  trips are positioning trains and aren't drawn; see ["Trains that aren't a
  line"](Data#trains-that-arent-a-line).) V2 draws 30- and 60-minute rail a step thinner and
  part-time rail dashed beneath the rest (see ["Rail frequency"](Map-design#rail-frequency)). The exact
  weights are settled on screen in step 3.
- **Station service window:** a station counts as served if trains call in
  the next seven days. A closure that starts later this week still shows the
  station as served until the build after it starts. Good enough while builds
  run whenever RTD changes something; revisit if closures are announced in
  the feed well ahead.
- **Live window (decided 2026-11-08):** frequency over the next 90 minutes,
  and "not running" when nothing leaves within the next hour. At the edges of
  the day (5am, midnight), where a line can flip between tiers each minute, a
  line changes tier only once the new tier has held for about 10 minutes.
  When a line's first trip of the day is within the hour, its panel says when
  it starts ("First train 5:12") rather than only its tier.
- **Alert noise (decided 2026-11-08, pending a week of the feed):** RTD
  posts many alerts. Draw marks only for alerts in effect now whose effect is
  no service, detour, reduced service, significant delays, or a moved stop;
  alerts that start later, and the rest, are listed in panels. The several
  alerts RTD posts for one event (often one per stop) draw as one mark.
  Review a week of the feed before building: if most alerts carry a vague
  effect, this filter would draw almost nothing.
- **Vehicles at region zoom:** about 600 buses at once would cover the map,
  which is why buses start at neighborhood zoom. Whether trains should show
  from the opening zoom is settled on screen.
- **Remembering Live:** returning visitors get Live as they left it. If the
  task test or Chris's review shows it misleads (opening at night to a mostly
  faint map), open
  on the full map and remember only where they were.
- **Push notifications (deferred):** RTD's alerts could be pushed to
  installed web apps (iOS 16.4 and later), with a badge count, and with no
  Apple Developer membership. The Live relay Worker is somewhere to send
  them from, but they still need stored per-user subscriptions, something
  that decides what is worth sending, and a privacy policy. Deferred until
  "Alert noise" is settled and V3's task test has run: push is
  the least forgiving place to get alert selection wrong. If it is adopted,
  scope it to the lines someone has chosen rather than the whole network.
- **Points of interest for V3:** which database, where it lives, how it's
  updated, and whether it can be published.
- **Name and domain.**
- **Bunching threshold:** a direction is rated by its average gap instead of
  its median when the average is more than 1.5 times the median. Measured
  2026-11-06: only route 8 passes 1.5 (ratio 4.1); 1.75 and 2.0 change
  nothing. At 1.25 the AB (Boulder to the airport, 9 midday trips in gaps of
  30 and 60 minutes, average 41, ratio 1.38) would be drawn hourly, "every
  41 min", instead of every 30, and two short pieces of the 104L at the
  airport would drop a tier. Lower it to 1.25?
- **Where a bus goes, in RTD's sign wording (open):** a bus route's ends are
  named from its bus signs (GTFS `trip_headsign`), which abbreviate: "US36 &
  Bfld" (76), "Gnprk/Lookout" (205), "Wads/Hampden Park-n-Ride" (35),
  "NRL/Golden" (23), "CCA" (6), "Aspen Rdg/Black Dmnd" (228). RTD's
  misspellings come through too ("Broomfiled", "Prarie"). Ends at a rail
  station already take the station's name. The same rule could cover RTD's
  Park-n-Rides and transit centers
  (the facility layer has their full names), which would fix about half of
  these; the rest would need the name of the last stop. Neither is built.
- **Director districts:** RTD's map includes them. Useful for the secondary
  audience, but not the default view.

---

This page is the "Open questions" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#open-questions).
