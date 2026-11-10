Open the site and see **all of Denver's transit** at a glance: where service
goes, **how often** it comes, and where you are in relation to it. That's
what people expect when they look up a transit map, so it's what opens.

One button, **Live**, turns the same map into right now: what's running and
how often it's coming at this moment, where the trains and buses are, and
what's wrong. The full map is the reference. Live is for the trip you're
taking.

The map's main job is to show how often service runs, not just where it goes.
The full map shows a typical weekday; Live shows the next 90 minutes. They differ a
lot: of the 27 lines that run every 15 minutes at noon on a weekday, 5 still
do at 9pm, and 44 routes have stopped for the night (see ["Why"](Why)). So Live is
always one tap away, and every frequency the map states says when it
applies.

**The map is the interface.** People come with many questions: what's near
me, which lines run near a place, where a route goes, whether a neighborhood
has good service, or just how the network fits together. We don't know yet
which questions matter most, so the design doesn't pick one and funnel
everyone into it. RTD's app does that, with a few fixed views built on
assumptions about what riders want, and it's the thing this site is meant to
fix. Instead, the map reads well at every zoom, and tapping anything (a
line, a station, a stop, a FlexRide zone, a spot on the map) explains it. We
specialize only after seeing what people actually do.

**What the bus lines say.** Two things. How often a bus comes along a
street, at every zoom, by the line's weight. And which routes run on it,
without a tap, from the zoom where a rider is choosing a bus (Chris,
2026-11-10: the map must show which route is which, at the appropriate zoom
level). The first is drawn. The second is not yet: three ways of numbering
the lines failed (see ["Bus routes"](Map-design#bus-routes), "Numbers"), and the scheme and its zoom
are still to be found (#7).

**Name what can be read as named.** A train line carries its letter along
it, so any line on screen can be told from the others; a station is named
where its name can sit beside it; a bus route is named where its number can
be tied to one line or one street, and until a way of doing that passes
review it is named by a tap. A label goes on the map only where a reader can
tell at a glance what it belongs to. Bus numbers along shared streets were
tried three ways and failed that test, so the map carries none today, not an
ambiguous one (see ["Map design"](Map-design)). Comparing V2 with other agencies'
maps had found unnamed lines its biggest gap (see ["Why"](Why)); a week of
screenshots found labels that couldn't be tied to their lines a worse one.

**It looks designed, and it is as accurate as it can be while looking that
way.** The map should look as if a person drew it on purpose: lines that run
together are one even pack, they branch off in clean curves, they end
together, and nothing is ragged or accidental. RTD's data is a survey, exact
to the meter, and a survey drawn as it comes looks like a mistake wherever
tracks sit unevenly side by side or platforms are staggered. A rider judges
the map by how it looks, and a map that looks careless isn't trusted on the
things it gets right. So where the exact geometry and a clean drawing
disagree, the clean drawing wins, within reason: a line may sit some meters
from its track, never on another street, past a station, or anywhere that
would send a rider to the wrong place. Everything a rider acts on (which
lines, which stations, how often, where they go) stays exact and is never
set by hand. The cleaning is a rule in the build that works on any network
wherever a place is one case of a pattern; a visual fix for one named place
is allowed only in the way "Rule 1" sets out. (Chris, 2026-11-06: "we want
this to look intentional
and clean, like it was designed by a person ... the goal of this is to look
designed while also being technically accurate as much as possible.")

**Phones first.** Most people will use this on a phone, in their hand, often
on the move. Print transit maps (the NYC subway poster, say) are references
for clarity, not for interaction: big tap targets, one-thumb reach, detail
that arrives with zoom, and panels that never hide what they describe come
first.

**A sense of place.** You should always be able to tell where you are:
which streets cross, which neighborhood you're in, which way the mountains
are. The basemap's colors stay quiet so the network leads, but its words
(streets, highways, neighborhoods, landmarks) stay clear, and "near me" puts
you on the map.

---

This page is the "Objective" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#objective).
