The map is worked on continuously in two halves that talk only through
GitHub issue labels and comments, so either side can stop or restart
without the other noticing.

- The worker runs on GitHub Actions (`.github/workflows/agent.yml`). It
  wakes every four hours, or on demand for one issue, and works only when
  there is a reason to (`.github/daily/pick.mjs`): instructions waiting
  (an issue labelled `agent instructions`, which is also how an open
  issue is queued for it), a human's answer on a `needs Chris` issue, or,
  at most once a day, a review pass after the map's code on main has
  changed. With no reason it stops before installing anything or calling
  a model. One issue or one review pass per run, done by DeepSeek V4.1
  Flash through the opencode CLI (a run started by hand can name a free
  model instead, to see whether it can do the job), with map changes on branches and docs,
  tests and CI allowed to main fast-forward. Its briefs are
  `.github/daily/find.md` and `.github/daily/fix.md`, and a job is done
  when the agent writes `daily-summary.txt`; a model that ends its turn
  before then is told to carry on in the same session, up to five times.
  When a run finishes a map change it posts an evaluation request
  (branch, commit, round, what was asked, what changed, and where to look,
  with views that open the map at the zooms where the change shows).
- After each run the workflow, not the model, reads what the run did
  from GitHub (branches GitHub Actions pushed during the run, issues
  filed, comments, evaluation requests; `.github/daily/finish.mjs`) and sets the labels: an issue
  with an evaluation request goes to `ready for evaluation` with
  `agent instructions` off; one where the agent stopped without asking
  goes to `needs Chris` with a comment saying why (a run started by hand,
  such as a trial of a free model, leaves the labels as they were). So
  nothing comes back
  to the worker by itself, and a stuck job waits for a person instead of
  running again every four hours. It records the run in `ledger.json` on
  the orphan branch `daily-ledger` and one line on the "Agent log" issue:
  why it ran, what it did, or "No output" when nothing changed.
- The evaluator runs on the home machine and is the only thing that talks
  to a human. It checks the preview, puts phone captures beside a
  satellite overlay (`qa/sat/render.py`), and returns `pass` (a phone
  check for a human), `revise` (instructions for the worker), or
  `escalate` (a decision only a human can make). After round 3 without a
  pass it escalates whatever the evaluation said.
- A human's newest comment on a `needs Chris` issue is the worker's next
  instruction. The evaluator posts from the same GitHub account as the
  human, so every comment it posts ends with the hidden mark
  `<!-- agent -->`, and the worker skips marked comments when it looks
  for the human's.
- All work says who made it: a free model, DeepSeek, or Claude.
  `.github/daily/madeby/madeby.sh` (`made_by <model>`) sets the git
  author to the model, and its `gh` wrapper ends every comment, issue and
  pull request with "Made by: ..." and labels the issue `made by: free
  model`, `made by: DeepSeek` or `made by: Claude`. The worker sets it for
  its model, the home lanes the same, and the evaluator always runs as
  Claude.

The satellite overlay (`qa/sat/render.py`) draws Esri satellite tiles
with OpenStreetMap shapes and the map's own stops, rail lines,
terminals, structures and stations on top, so a builder checks their own
work against the real structure before asking for evaluation.

---

This page is the "Unattended work" section of DESIGN.md. [Edit it there](https://github.com/datapolitical/rtd-system-map/blob/main/DESIGN.md#unattended-work).
