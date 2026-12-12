> This wiki is generated from [DESIGN.md](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md) each time it changes on main. To change the specification, edit DESIGN.md, not these pages.

# RTD system map: design specification

> Current implementation: `main` is the production continuous map, launched
> 2026-12-05. The separate smooth-zoom trial is retired. Classic is preserved on
> `classic-archive`; its older interface details below are historical or planned
> features, rather than a second deployed application. See
> [the development guide](https://github.com/datapolitical/rtd-system-map/blob/main/docs/development.md).


This is the source of truth for what this site is, who it is for, and how it
should look and behave. Read it before changing the map, the interface, or the
data pipeline. When a decision changes, update this file and add a line to the
decision log in [docs/decision-log.md](https://github.com/datapolitical/rtd-system-map/blob/main/docs/decision-log.md).

The deployed front page zooms continuously from the whole district to street
detail, using the build's drawings at several scales (["Five sheets"](Five-sheets)). Old
`/classic/` links redirect to that page. `/zoom/` is gone, with no redirect.
Classic and fixed-sheet interface details elsewhere below describe the archive,
earlier design stages or planned features.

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
