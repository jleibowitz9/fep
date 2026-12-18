# Handoff, 2026-12-16 (updated 12-18)

Read `CLAUDE.md` first, then the `fep-dev` and `fep-week` skills in
`.claude/skills/`. This note covers only what they do not. It was rebuilt from
the repo, saved memory and earlier session transcripts, not from one long
working session. This repo is public: no secrets or private drafts in here.

## What this is and why

The Family Eagles Pool: 12 relatives pick all 17 Eagles games, and this repo
computes each one's title odds weekly, then feeds a Framer newsletter site.
The 2026 build replaced hand-run scripts and a hand-fed sheet with one app
Jacob can run by button, with published weeks frozen.

## Current state

**Works.** Weeks 0 to 14 are recorded and pushed (`main` @ `d32b6a7`). The Apps
Script deployment is reachable and current (`2026.10.15-a`, checked 12-16).
The dashboard server is running and no code has changed since it started.
Board: Jacob 55.9, Nathan 28.8, Andy 15.3; the other nine are out. Left:
Seahawks 12-19, Texans 12-25, @ 49ers 01-04, @ Giants 01-10.

**Half done: in the working tree on Jacob's Mac only, not on any branch.**
- `framer/Scrollbar.tsx` and `framer/README-overrides.md`: edited on 12-17 by
  another session (carousel centring and a scrollbar fix, said to be live in
  Framer). Uncommitted. Ask Jacob before committing.
- `newsletters/week-12/editorial/`: Week 12 newsletter draft, charts and fact
  check notes. Untracked. Ask before committing: the repo is public.

**Broken: 3 tests of 450** (the 80 Apps Script tests pass). All in
`tests/test_review_fixes.py`, and all are tests the season outgrew, not model
bugs:
- `test_every_real_snapshot_agrees_with_both_readings` assumes 0.0% means
  eliminated. In Week 4 Marsha showed 0.0 but was still alive; she went out in
  Week 5. The snapshot is right. Do not "correct" it.
- `test_a_score_on_an_unplayed_game_is_refused_by_the_engine` and
  `test_clearing_a_result_cannot_orphan_a_pinned_score` use game 3 as an
  unplayed game. It has been played.

**Known gap.** The server does not notice when its own code is stale. That
broke the Week 6 Sheet write (repaired in `9e47e1b`). A guard was proposed and
not built; the restart rule in `CLAUDE.md` is the workaround.

## Decisions and why

- **Week JSON, not the CMS, feeds the Framer charts and rafters.** Framer
  cannot bind CMS rows to an array prop. `weeks.eliminated_this_week` exists
  only to toggle the rafters' visibility.
- **`Weighted - MASTER` and `cli.py push` were retired** because nothing read
  them.
- **No live preview of an unrecorded week.** Jacob runs the week once every
  NFL game is finished and uses What If until then.
- **The server is a launchd agent** because macOS 27 kills anything an app
  started once the app exits. The Dock must pin `scripts/FEP.app`, not the
  Safari web app `FEP Control`, which cannot start the server.
- **The picks column stays `correct`**, not `is_correct`: Jacob's call.
- **Rafters banners have no epitaphs.** Jacob cut them for space.

## Learned, not written elsewhere

- A new CMS column needs its header typed into the Sheet by hand first, or the
  deployment refuses the push.
- If the page says it cannot connect, check
  `launchctl print gui/501/com.fep.dashboard` and
  `data/dashboard_cache/app.log`.
- A snapshot in the working tree does not prove a week was recorded on
  purpose. Check `git diff data/season_2026.json`.
- The Week 14 counterfactual matches the real board. That is expected: all
  three contenders picked that game the same way.
- `fep-dev` still says 191 tests in four files. It is out of date.

## Open questions

1. Were the Week 14 tables written to the Sheet? The repo keeps no record.
2. Are the current `FEPChart.tsx` and `FEPRafters.tsx` (`b8a30fc`, banner flash
   fix) pasted into Framer? Jacob was asked to confirm the flash was gone; no
   answer was found.
3. Should the Week 12 editorial folder be committed, or kept off GitHub?

## Next 3 steps

1. Have Jacob paste `framer/FEPChart.tsx` into Framer. Its "Every other week
   from" control was committed and pushed on 12-18 (`d32b6a7`), but the site
   only changes when the file is pasted. Then ask about the two uncommitted
   `framer/` files above.
2. Fix the three tests: have the first compare against rules-based elimination
   rather than rounded odds, and give the other two a game forced to unplayed
   in their temporary season. Run the whole suite.
3. After the last Week 15 game (Seahawks are Saturday 12-19; wait for the
   whole NFL week), run the week from the FEP icon, check the board, then
   press **Write the tables**. That also settles question 1: rows already on
   the Sheet report as unchanged.

## What it depends on

**Local files, not in git**
- `credentials/appsscript.json`: `url`, `token`, `cms_url`, `cms_token`. Back it
  up privately; a fresh clone cannot publish without it.
- `~/Library/LaunchAgents/com.fep.dashboard.plist`, rewritten by `FEP.app`.
- `data/espn_cache/`, `data/dashboard_cache/`, `exports/`: all rebuildable.

**Tied to the old Claude account**
- The `fep-master` skill, which writes the newsletter, is a Claude plugin and
  not in this repo. Export it and install it on the new account.
- Saved memory is in `~/.claude/projects/-Users-jacobleibowitz-FEP-Data-Center/memory/`.
  What still matters from it is in this note or `CLAUDE.md`.

**Env vars, all optional:** `FEP_YEAR`, `FEP_PORT`, `FEP_DATA_DIR`, `FEP_WEBAPP`.
`GH_TOKEN` is set per push by the scripts.

**Apps Script properties:** `FEP_TOKEN`, `ACTIVE_SEASON`.

**Services**
- GitHub `jleibowitz9/fep`, through that account's `gh` login. Commits are gpg
  signed.
- ESPN public APIs: results, scores and win probabilities.
- Google Sheets and Apps Script: the CMS tables.
- Framer: the site, with components pasted in by hand. It reads `chart-data/`
  from `raw.githubusercontent.com`, so the repo must stay public and `main`
  must be pushed for a new week to show.
