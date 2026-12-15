**In short:** a model acting as a new rider tries named tasks in a phone-size
browser, and a confident wrong answer ranks worst.

Before a version is called done, the agent tries the applicable tasks in a
phone-size browser and measures completion, time and wrong answers. Physical
device behavior is checked separately where the available tools cannot verify it.
Not whether anyone likes the map (see "Preference is not performance" under
"Why").

1. You're at a given address. What's the most frequent bus within a 5-minute
   walk, and when does the next one leave?
2. Can you get from a given neighborhood to the airport by train? Where would
   you board?
3. Where does route 15 go, and how often does it run on Sunday?
4. Find the nearest Park-n-Ride to a given place. How many spaces does it have?
5. Is there bus service every 15 minutes or better near a given apartment at
   weekday noon? At 9pm?
6. Is anything wrong on the W Line right now?

Tasks 1, 5 and 6 need Live (task 3's Sunday and task 5's 9pm half also need
the secondary other-times feature, built in the Key #11: task 3's Sunday
figure is in the route panel's rows and on the Sunday-drawn map; task 5's
9pm half is the Weekday evenings view); tasks 2 to 4 should
work from the opening view without either. The opening view is one time,
weekday daytime (decided 2026-12-13, #233).

**Who tries them.** The implementation agent, using the available browser
tools and direct data checks, with rendered inspection as well as assertions.
The user reviews when a specific valuable decision or device-only observation
is ready, rather than serving as a manual QA panel (updated 2026-11-21).

The independent task-test proposal in #66 remains useful for checking answers
without sharing the implementation's assumptions. Its design is:

- Each task's place or route is picked from the data at run time, never
  written down.
- A model that has seen neither the code nor this document is given only a
  headless phone browser on the site and one task at a time, as a new rider
  would be.
- Its answers are graded against answers worked out from RTD's GTFS by a
  script that does not import the build's code.
- The report gives, for each task: answered or not, right or wrong, and how
  many taps and seconds it took. A wrong answer given with confidence is the
  worst result and is listed first.
- One command runs it against any preview.

---

This page is the "Validation" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#validation).
