Before a version is called done, these six tasks are tried on a phone and
measured: whether each was completed, how long it took, and wrong answers.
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

Tasks 1, 5 and 6 need Live or the key's other times; tasks 2 to 4 should work
from the opening view without either.

**Who tries them.** No panel of people (Chris, 2026-11-10: validation is
automated, apart from his own review, which he does when he chooses).
Before that the plan was five people who don't know the system. The tasks
are run by an automated task test, which is not built yet (#66). As
proposed there:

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
