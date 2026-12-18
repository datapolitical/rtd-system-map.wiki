**In short:** the measured record of V1 to V3 is its own document; the
release rules and the current roadmap (Fixes, Next, Later) stay here.

The V1, V2 and V3 stages, with each step's "Done when" and what was
measured, moved verbatim to [docs/measurements.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/measurements.md)
(issue #68). The roadmap now runs Fixes, Next and Later, below.

## Launch and versions

The original **v1.0** launch was defined on 2026-11-13 by the
"Launch (v1.0)" milestone: the agent verifies the five sheets
in both themes, route highlighting, view URLs, offline use and accessibility
(#14), with specific physical-device gaps recorded and resolved where required,
and Chris gives concise release approval. Routine QA belongs to the agent;
release approval does not ask the user to repeat that test matrix. The page address
is its share link; a custom domain is not a launch requirement. V1 to
V3 above are the names of the design stages that led there, not releases.

**Already shipped:** v1.1's sheets polish was released 2026-11-25. The
continuous map launched 2026-12-05 (#332, `0e8e31d`). Release 2 shipped
2026-12-06 (#341, `cae8b1d`): a picked line's stops and next-arrivals card
(#323), return-visit caching, load timing, a Flatiron Flyer drawing fix and
removal of `/zoom/`. #323's desktop and explicit readable-stops/highlight
evidence was collected on 2026-12-14 (`qa/323-route-stops/REPORT.md`), and
#286 and #288 retain their phone checks.

The roadmap now uses three open milestones (Chris, 2026-12-06):

1. **Fixes.** Current-map bugs, old-map rechecks and unfinished acceptance.
   This includes the checks and visual review in #159 and #160, phone checks
   in #286 and #288, the remaining #323 evidence and release close-out #161.
   All ten issues formerly in **Parked: recheck on the zoomable map** remain
   open here. Each original fault is rechecked on the continuous map: a fault
   still present gets a linked current-map issue; otherwise the original
   closes with the evidence. Moving issues out of Parked does not satisfy
   these rechecks or change their done-when requirements.
2. **Next.** The selected feature queue, in this order:
   - Moving buses and trains (#324), with the remaining alerts and vehicle
     panels (#13). Scheduled departures and stop-card prediction code have
     already shipped; build only the missing behavior and verify it.
   - End-to-end route tracing (#251), including route ends and a view that
     leaves room for the panel. Existing highlight and stop picking are its
     starting point.
   - Other times (decided 2026-12-13, #233; built 2026-12-14, #11): the map
     opens at one time, weekday daytime. Saturday, Sunday and evening are
     a secondary, opt-in feature in the Key, reader-picked and never
     switching to now on its own; Live replaces the chosen time while on.
3. **Later.** Unscheduled work: sharing (#183 to #189), edge letters,
    relief, archive packing, broader QA tools and research. These remain open
    with their acceptance criteria; they are deferred, not cancelled. Live
    tiers and not-running hairlines (#12) shipped 2026-12-14, completing
    Live 2a: running means a departure inside the next hour, and a line
    changes tier only once the new tier has held about ten minutes (see "Live
    window").

Moved out of Later (implemented): visual overrides #64 (`scripts/visual-fixes.json`, read by `scripts/sheets.mjs`); joint lettering #331 for station names, route lists and street names (build: `scripts/lib/sheets.mjs`, `scripts/basenames.mjs`; renderer: `public/js/sheets/style.js` `FADE_BASES`, `fadeLetterLayer`); water/area names #241/#242 (build: `scripts/lib/basemap.mjs` `groundBuildNeeds`/`groundBuildDraws`; renderer: `public/js/sheets/style.js` `WATER_SIZE`, `WATER_SPACING`, `AREA_SPACING`, `AREA_MAX_WIDTH`, `placeClassesAt`). The #235 ground-name adapter for renderer consumption remains open (`scripts/lib/basenames.mjs` `GROUND_NAME_CONTRACT`).

Fixes remains active alongside the feature queue. The former v1.2 milestone
is now Fixes, and v2.x is Next. The empty v2, v1.3 and Parked milestones are
retired as planning containers; their closure is not release sign-off. The
superseded launch plan #129 is closed without claiming all its original steps
were verified. Unfinished features and #159, #160 and #161 remain open. The
`classic` label identifies historical reports; it is not current-map acceptance.

A release is a tag on `main` (`v1.0`, `v1.1`, ...) with a GitHub Release
listing the milestone's closed issues, made only after Chris's sign-off.
Each group of new features that ships is a minor version; fixes between
releases are not tagged. A merge publishes nothing: `npm run deploy` uploads
the checked build to Cloudflare Pages. A tag names a build worth going back to.
Renaming or closing a roadmap milestone does not authorize a tag or release;
#161 still requires the rechecks, verified candidate, release approval and
`v2.0` tag.

---

This page is the "Milestones" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#milestones).
