> This wiki is generated from [DESIGN.md](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md) each time it changes on main. To change the specification, edit DESIGN.md, not these pages.

# RTD system map: design specification

> **Who this document is for.** It is the project's specification and decision
> record. Every change follows the [Principles](https://github.com/datapolitical/rtd-system-map/blob/main/docs/principles.md#principles), "Zero
> maintenance", and the evidence bar in "Validation" and
> [docs/evaluation.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/evaluation.md). Some sections also describe the
> maintainer's agent workflow (the status page, review page, agent progress
> files, and the `needs Chris` and `made by:` labels); an outside contributor
> can skip those. If you are sending your first change, start with
> [CONTRIBUTING.md](https://github.com/datapolitical/rtd-system-map/blob/main/CONTRIBUTING.md). This file is a reference to search, not
> something to read from top to bottom.

> Current implementation: `main` is the production continuous map, launched
> 2026-12-05. The separate smooth-zoom trial is retired. Classic is preserved on
> `classic-archive`; its older interface details below are historical or planned
> features, rather than a second deployed application. See
> [the development guide](https://github.com/datapolitical/rtd-system-map/blob/main/docs/development.md).


This is the source of truth for what this site is, who it is for, and how it
should look and behave. Search it before changing the map, the interface, or
the data pipeline. When a decision changes, update this file and add a line to
the decision log in [docs/decision-log.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/decision-log.md).

The design record is four documents (#68): [the principles](https://github.com/datapolitical/rtd-system-map/blob/main/docs/principles.md)
(six priorities, in order), this file (the specification), the
[decision log](https://github.com/datapolitical/rtd-system-map/blob/main/docs/decision-log.md) (what was decided, and why), and
[measurements](https://github.com/datapolitical/rtd-system-map/blob/main/docs/measurements.md) (what was measured, milestone by
milestone). Update the one a change belongs to; this file stays the
specification.

The deployed front page zooms continuously from the whole district to street
detail, using the build's drawings at several scales (["Five sheets"](Five-sheets)). Old
`/classic/` links redirect to that page. `/zoom/` is gone, with no redirect.
Classic and fixed-sheet interface details elsewhere below describe the archive,
earlier design stages or planned features.

**Contents**

- [Principles](https://github.com/datapolitical/rtd-system-map/blob/main/docs/principles.md#principles) — the six priorities, in order (its own document).
- [Objective](Objective) — what the site is for and what opens.
- [Who it is for](Who-it-is-for) — riders, people on the move, and the people who talk about the system.
- [Why: the research behind these choices](Why) — moved to [docs/research.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/research.md).
- [Zero maintenance: RTD's changes flow through automatically](Zero-maintenance) — the three build rules.
- [Non-goals](Non-goals) — what the site deliberately does not do.
- [What people can do, in priority order](What-people-can-do-in-priority-order) — the map, Live, tapping, other times, search, rail and transfers.
- [Data](Data) — where every layer and schedule comes from.
- [Map design](Map-design) — the drawing rules, from colors to labels.
- [Five sheets](Five-sheets) — the five scales and how the page moves between them.
- [Interface](Interface) — layout, opening state, panels, search and links.
- [Installed on a phone](Installed-on-a-phone) — the Home Screen and browser behavior.
- [Voice](Voice) — the words the map uses.
- [Quality floor](Quality-floor) — the minimum for a change to be done.
- [Design review rubric](Design-review-rubric) — the card a drawing change is checked on.
- [Validation](Validation) — how the finished map is tried by a rider.
- [V1 review](V1-review) and [V2 review](V2-review) — moved to [docs/red-team-reviews.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/red-team-reviews.md).
- [Architecture](Architecture) — how the build, the site and Live fit together.
- [Unattended work](Unattended-work) — the maintainer's agent loop.
- [Milestones](Milestones) — the release rules and the Fixes / Next / Later roadmap; the measured record of V1–V3 is in [docs/measurements.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/measurements.md).
- [Open questions](Open-questions) — decisions not yet made.
- [Decision log](Decision-log) — moved to [docs/decision-log.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/decision-log.md).
- [Sources](Sources) — moved to [docs/sources.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/sources.md).

## Contents

**What the map is for**

- [Principles](Principles)
- [Objective](Objective)
- [Who it is for](Who-it-is-for)
- [Why](Why) — The research behind these choices
- [Non goals](Non-goals)
- [What people can do in priority order](What-people-can-do-in-priority-order)

**How it is built**

- [Zero maintenance](Zero-maintenance) — RTD's changes flow through automatically
- [Data](Data)
- [Map design](Map-design)
- [Five sheets](Five-sheets)
- [Interface](Interface)
- [Installed on a phone](Installed-on-a-phone)
- [Voice](Voice)
- [Architecture](Architecture)
- [Unattended work](Unattended-work)

**How it is checked**

- [Quality floor](Quality-floor)
- [Design review rubric](Design-review-rubric)
- [Validation](Validation)

**Plans and decisions**

- [Milestones](Milestones)
- [Open questions](Open-questions)
- [Decision log](Decision-log)

**The record**

- [V1 review](V1-review) — Red team, 2026-11-01
- [V2 review](V2-review) — Red team, 2026-11-07
- [Sources](Sources)
