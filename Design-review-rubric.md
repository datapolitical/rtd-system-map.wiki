**In short:** one card per drawing change, with the Accurate, Legible and
Smooth gates and ten rows scored from evidence, never invented.

Every change to what the map draws is checked on this card before it is
called done, and the card goes with it (Chris, 2026-11-08: "it has to be
useful and look gorgeous"; "you should have clear design evaluation
principles by now"). The gates and rows are this document's own principles
(the number beside each is its place in "Principles"), so a result is a
claim about a section above, not taste.

**The views.** Judged from phone captures (390 x 844), light and dark,
before and after. Current sheets use scales 8.75, 10, 12, 14 and 16, with the
actual settled camera recorded. The smooth-zoom trial is evaluated explicitly
at `/zoom/`, both modes, over 12–14 including fractional samples and both
sides of drawing boundaries. Classic's older fractional views are historical
only. Include data-derived hub/shared-track/terminal examples, reproducible
unfamiliar samples and the affected place. Judge the worst view, not the best.
See [evaluation scope and evidence](https://github.com/datapolitical/rtd-system-map/blob/main/docs/evaluation.md). A change to Live,
Go, panning, zooming or the modes is also judged in motion: the interaction
check's numbers (#471) and a phone-size screen recording of the pans and the
mode switch.

**The gates.** Three things are not scored. They pass or fail (Chris,
2026-11-10: a score of "poster quality" means nothing for accuracy or
contrast, and two reviewers gave the same build's accuracy 2 and 0).

| Gate | Principle (section) | Fails when |
|---|---|---|
| Accurate | 1 (It looks designed, within reason; Data) | A measured check fails (a line on the wrong street or past a station, a data cross-check), or a reviewer cites a capture that says something false. |
| Legible | 2 (Quality floor; Dark mode) | A measured check fails (text under 4.5:1, or an essential line under 3:1, on what it sits on, in either theme), or a reviewer cites a capture of a word or mark that can't be read. |
| Smooth | 2 (Quality floor: Smooth in use) | The interaction check is over budget (a long task during a pan or zoom, a refresh over one frame, more than one camera move entering a mode, a vehicle just off screen not drawn), or a reviewer cites a recording of lag, a marker popping in after a pan, or a tap that doesn't answer at once. |

Where a check doesn't exist yet, the cited capture or recording decides.

**The scores.** The ten rows below are judged, 0 to 3. 0: broken or wrong.
1: works, but looks careless or accidental. 2: good; nothing a rider would
notice as wrong. 3: poster quality; it would hold up printed beside the best
hand-drawn transit maps.

| Row | Principle (section) | Asks |
|---|---|---|
| Useful | 3 (Objective; Validation tasks) | Can a rider answer the question this change is for from the view alone, without a tap? Name the question. |
| Hierarchy | 3 (Hierarchy) | Squint: rail first, then frequent buses, then stations, then the rest. Does anything new outrank what should be stronger? |
| Association | 4 (Name what can be read as named; Imhof) | Is every label and mark tied at a glance to one thing? Anything ambiguous is dropped, not nudged. |
| Calm | 5 (Imhof's density rule; Hierarchy 8) | Room to breathe: nothing crowded, nothing repeated nearby, no wall of lines or words, no crowded areas next to empty ones. |
| Across zooms | 5 (By zoom level; The key) | Changes between zooms are calm, not a jump; the same thing looks the same everywhere, and as the Key draws it. |
| Phone | 2 (Phones first; Layout) | Nothing a rider needs is under the cards or buttons; works in one hand. |
| Drawn on purpose | 6 (It looks designed; Shared track) | Even packs, concentric corners, clean branches, flush ends; line paths straight and calm, not zigzag. No stubs, knots, jogs, beads, wobble. |
| Coherence | 6 (1. See the whole network) | Do the overall shape and organization of the network read clearly? |
| Topographicity | 6 (A sense of place) | Is the map faithful enough to geography to orient by? |
| Gorgeous | 6 (It looks designed) | Is it appealing to look at? Would Chris screenshot it to show someone? Side by side with the Denver poster, does it hold its own? |

**Why usefulness and looks are both on the card.** Roberts (2014) scores
schematic maps on five criteria (simplicity, coherence, balance, harmony,
topographicity) and discusses evidence that preference and actual task
performance can diverge. This does not establish a universal zero correlation.
So usefulness (the Useful row and the
Validation tasks) and looks are scored separately, and a version that is
useful but ugly, or lovely but wrong, cannot pass on the strength of the
other. Until 2026-11-10 the five were a second total out of 15 beside the
rows. Three of them measured what a row already did, so simplicity is now
part of Drawn on purpose, balance part of Calm and harmony part of Gorgeous;
coherence and topographicity are rows of their own.

**The test.** A version passes when all three gates pass, no row is below 2, and
Gorgeous is at least 2 (aimed at 3). A pass is not a finish: the lowest row
is named as the next work.

**Better than the last version.** A change is better only if no gate that
passed now fails, no row goes down, and at least one row goes up or a failed
gate now passes. The total (out of 30) is reported but never traded: a gain
in Useful does not buy a loss in Calm. A change that lowers a row ships only
if Chris accepts that trade, and the decision log says so. Every card is
kept, dated, in `scorecards.md`, so each version is scored against the one
before it.

**Who scores.** The implementation agent owns routine visual QA and scores
from inspected captures and measurements. It must reproduce and fix visible
faults before declaring a candidate ready; a green script alone is not a
visual pass. An independent reviewer is useful where available, but routine
work never waits for the user to inspect every view or choose a technical
algorithm. The project's `design-reviewer` prompt is available for a distinct
review pass; a self-review is not described as independent.

Measured checks decide the gates they actually cover; a failing check caps its
row at 1. The gates, minimum scores and no-regression rule above remain in force.
Every score cites its evidence and scope. An unmeasured applicable gate or
row prevents an overall pass. Broad geometry/labeling changes need a distinct
review before unqualified visual acceptance; if unavailable, retain that gap
and continue routine engineering. Each meaningful fix records rider impact
and priority, a reproducible bad case, comparable after evidence, detector
challenges/controls and limits, as specified in [evaluation.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/evaluation.md).
Device emulation is not evidence of
physical-phone speed or real VoiceOver speech. Ask the user only for a prepared device-only check,
a product tradeoff that evidence and principles cannot resolve, or concise
formal-release approval. See `docs/verification.md`. The user's verdict can
override a card; asking for that verdict on every zoom band is not a required
QA step (updated 2026-11-21).

---

This page is the "Design review rubric" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#design-review-rubric).
