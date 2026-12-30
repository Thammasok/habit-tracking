# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state

A personal habit tracker: an installable, offline web app with no backend. As of 2026-12-30 the v1.0 plan
is approved and **no application code exists yet**. Check `docs/todo.md` and the `status:` lines in the dev
plan for where work stands. Update this section and "Commands" when T-002 (project setup) is finished.

## Where decisions live

- `docs/overview/tech-stack.md`: the chosen libraries, versions and commands. It wins over any skill's
  default stack. Changing a `decided` row needs the owner and an ADR in the feature's `design.md`.
- `docs/features/habit-tracking/v1.0/`: `requirements.md` (what, with definitions) → `design.md` (how, ADRs,
  exact consistency rules, backup format) → `ux-design.md` (screens, tokens, wording) → `dev-plan.md` (tasks).
- These are approved. A change of plan is a new version folder, not an edit. During development only a task's
  `status:` line, and the few fields listed in `.claude/skills/orchestrator/refs/dev-plan-format.md`, change
  in `dev-plan.md`.
- Artifacts link to each other by heading anchor (`requirements.md#fr-017`). Never add HTML anchors.

## Workflow

Work moves through three skills: `planning` → `develop` → `review`. `develop` runs the dev plan's tasks in
order; each must pass the gate in `.claude/skills/orchestrator/refs/test-gate.md` before moving to `review`.
Only the owner approves an artifact or marks a task `done`.

Git: see `.claude/rules/git.md`. Work on `feature/<feature>`, never on `main`, and push, open a pull request
or release only when the owner says so.

## Commands

Planned in `tech-stack.md`; they do not work until T-002 creates the project. Run from the repository root.

| Check | Command |
|---|---|
| Install | `npm ci` |
| Dev server | `npm run dev` |
| Lint and format check (Biome) | `npm run lint` |
| Type-check | `npm run typecheck` |
| Unit and component tests (Vitest) | `npm test` |
| One test file / one test | `npx vitest run <file>` / `npx vitest run <file> -t "<name>"` |
| Coverage | `npm run test:coverage` |
| Build | `npm run build` |
| End-to-end (Playwright, on the production build) | `npm run test:e2e` |
| One end-to-end spec | `npx playwright test <file> --project=chromium` |
| Performance (run alone, not beside other suites) | `npm run test:perf` |

## Architecture

React single-page app (Vite, TypeScript). Imports go one way: `routes → features → db → domain`; features
never import each other, and lint enforces it.

- **The database is the only truth.** Components read IndexedDB through Dexie live queries and write through
  `src/db/commands.ts`, one transaction per command. The screen changes because the data changed, so a failed
  save never looks saved. There is no TanStack Query, no Zustand and no optimistic update; other UI state goes
  in the URL, then `useState`.
- **`src/domain` is pure.** Streaks, rates, heatmap and trend are calculated when shown, never stored. The
  functions take rows and "today" as arguments; no clock, database or React.
- **Dates are `YYYY-MM-DD` strings** in the device's time zone, never timestamps, and there is no date library.
  Weeks start on Monday.
- **Targets and schedules are versioned per week.** An activity holds `rules[]`, each effective from a Monday,
  so an edit applies from this week and never changes older results. `pauses[]` records archiving.
- **One set of Zod schemas** (`src/domain/schemas.ts`) serves both forms and backup import. Import replaces all
  data in one transaction, after every check has passed.

Constraints that are easy to break:

- Reading all entries takes about 2 s at the size we design for (50 activities, 5 years). Overall screens read
  only the period they show, which is why streaks appear only on an activity's own page.
- No request may leave the app's own origin (NFR-006): no analytics, error tracking or hosted fonts.
- Released data must keep opening: a schema change needs a Dexie version upgrade, and a backup format change
  needs a new `formatVersion` that still reads older files.
- `typescript-eslint` does not support TypeScript 7, so linting is Biome (ADR-009).
