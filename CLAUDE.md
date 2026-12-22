@AGENTS.md

# Game of (Red) Zones — League History Dashboard

Fantasy football league history dashboard for a 10-team (originally
8-team) league running since 2012. Next.js 16 (App Router) + TypeScript +
Tailwind 4, data-driven from flat JSON in `data/`, deployed on Vercel.

**Read `data/README.md` first** — it documents the data schema, known
gaps, and two tracked "planned" items in detail. This file is the
higher-level orientation; `data/README.md` is the source of truth for
data specifics.

## Git workflow

- Work on a feature branch, never directly on `main`. Use the branch the
  current session or Collin names (branch names differ between sessions).
  Sync it with `main` before starting.
- `main` is what Vercel deploys (auto-detected via GitHub integration,
  configured in Vercel's Environments settings — the Settings → Git page
  does NOT have a "Production Branch" field in the current Vercel UI,
  despite that being the classic location).
- Merging to `main` updates the live site, so ask Collin before every merge
  or push to `main`, unless they have already asked for that one.
- Commit after each logical chunk of work (one matchup-data import, one
  feature, one data fix), not batched at the end of a session. Typecheck
  (`npx tsc --noEmit`), lint (`npm run lint`), and build (`npm run build`)
  before every commit.
- The cloud container gets reclaimed between sessions, so run `npm install`
  first. Also re-check `npm audit` occasionally; Next.js has needed a
  security bump mid-project before.

## Current data status (as of 2026-12-22)

- `data/matchups.json`: complete from 2012 through 2026 Week 15 (first
  round of the 2026 playoffs). Still to add: the Week 16 semifinals and the
  championship. Powers Head-to-Head, Career Records, Single-Week
  Performances, Championship History, and the per-season points and Luck
  Index on Season History.
- `data/seasons.json`: 2012–2026. 2026 has final regular-season records and
  playoff flags but stays `complete: false` until the championship is
  played. `scripts/import-matchups.mjs` does **not** update this file, so
  edit it by hand. When the season ends, set `complete: true`, `champion`,
  `runnerUp`, each `championship` flag, and reorder `rank` by playoff finish.
- `data/draftOrder.json` (2012–2026) and `data/keepers.json` (2021–2026):
  complete.

For weekly updates, Collin sends the scores and the steps below
(cross-check, then import) still apply.

## How we backfill a season's matchup data (the established process)

The user pulls up each manager's Yahoo schedule page (Team → Schedule)
and sends a screenshot per manager, one at a time, plus the team-name →
manager mapping and (if available) that year's draft order at the start
of a new season. For each screenshot:

1. Transcribe every row into `Season,Week,GameType,HomeManager,HomeScore,AwayManager,AwayScore`
   CSV rows (arbitrary which side is "home" — it's not tracked meaningfully).
2. **Cross-check every game that overlaps with an already-entered
   manager's schedule** — the same game appears in two managers'
   screenshots, so scores must match exactly. Report the cross-check
   count; it's the main correctness signal.
3. Compute that manager's implied win-loss from the screenshot and
   compare against `data/seasons.json`'s confirmed standings for that
   manager/year. Must match exactly before accepting the data.
4. Append validated new rows (skip already-covered pairs/weeks) to a
   running CSV in the scratchpad directory.
5. After each manager, run a quick Python check across the whole running
   CSV: which week/pair combinations are still missing, so you know
   what's left before asking for the next screenshot.
6. Once a season's regular season is fully covered (all weeks × all
   pairs), run the full validation (every manager's W-L against
   confirmed standings) one more time, then
   `npm run import:matchups <csv>`, typecheck, build, commit, push.
7. Playoffs are usually sent as a short text list (not screenshots) —
   `firstround`/`semifinal`/`championship` game types (see
   `data/README.md` for the 2012 4-team-bracket exception). Cross-check
   the champion/runnerUp against `data/seasons.json` before importing.

This process is slow but has caught zero data errors across ~400
matchups so far — trust it, don't skip the cross-checks to go faster.

## Known planned work

- **Yahoo API:** waiting on Yahoo to approve API access. `scripts/yahoo-auth.mjs`
  and `scripts/yahoo-league-chain.mjs` are the groundwork (tokens go in
  `.env.local`, which is gitignored). Collin has no other large design or
  feature work planned until it is approved.
- Earlier dashboard backlog (2026-09-20 items, Single-Week Performances,
  Championship History, nav tab order) is all done.

Ask Collin before assuming what is next.

## Design system

Dashboard styling follows the `dataviz` skill's method (validated
palette, sequential/diverging color rules, accessibility-first — e.g. we
deliberately chose blue/red over the user's originally-requested
green/red for the margin-of-victory heatmap due to colorblind
accessibility, confirmed with the user first). Re-load that skill before
adding new charts or visual components.
