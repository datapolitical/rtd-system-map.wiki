*Red team, 2026-11-01*

What V1 got wrong, measured on real screens. V2 fixes each of these; the
sections above describe the fixes.

**Correctness**

- Ten downtown stations with no trains were drawn exactly like served ones.
- The D Line was labeled "Rush hours only" for five trips between 4 and 6am.
- "Every 15 min on weekdays" was a midday figure presented as all-day.

**Hierarchy and color**

- A frequent bus was about as thick as a rail line, so rail didn't lead.
- Against the land color, half the official rail colors and the lighter bus
  tiers fall below 3:1:

  | Line | Contrast | Line | Contrast |
  |---|---|---|---|
  | Bus, frequent | 6.08 | Rail A | 1.85 |
  | Bus, every 30 | 3.36 | Rail G | 1.67 |
  | Bus, hourly | 1.95 | Rail R | 1.45 |
  | Bus, less than hourly | 1.63 | Rail C | 2.07 |
  | Rail N | 5.51 | Rail W | 2.94 |
  | Rail E | 9.47 | | |

- Look-alikes: B and D (1.42 apart), E and N (1.72), and the A Line against
  the every-30 bus blue (1.82). A blue bus palette made the A Line read as a
  bus.
- On shared track, lines swapped color as they overlapped, and C and D read
  as yellow-and-green "hazard tape" because the dashed D was drawn on top.

**Basemap and symbols**

- Positron's italic capital neighborhood names, highway shields, and street
  names larger than route numbers competed with transit.
- Park-n-Rides and transit centers were "P" and "T" text squares; "T" reads as
  the T Line.
- FlexRide's green tint read as parks; the district mask had a hard edge; the
  attribution was a full-width bar on phones.

**Interface**

- The legend gave route counts nobody needs and rail letters without
  destinations, and on desktop it covered Boulder, because the opening view
  didn't pad for it.
- The screen was blank while data loaded.
- Popups listed up to 20 routes with repeated wording; station popups listed
  nearby buses but not the station's own trains.
- The keyboard reached only the zoom and location buttons.

**Speed**

| Test | Basemap style | Transit visible | Idle |
|---|---|---|---|
| Desktop, local | | 1.6 s | 2.3 s |
| Phone (150 ms latency, 1.6 Mbps, 4x slower CPU) | 5.2 s | 7.2 s | 8.4 s |

The page waited for every data file, including 1.3 MB of bus stops, before
creating the map, then waited for every basemap tile before drawing any
transit. "Transit visible" here is when the first transit layer was added;
filmed, transit reached the phone's screen with the basemap, at 8.4 s. V2's
step 1 shows it at 6.7 s, measured the same way. Compressed sizes: routes 141 KB, stops 121 KB, boundary 28 KB.

---

This page is the "V1 review (red team, 2026-11-01)" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#v1-review-red-team-2026-11-01).
