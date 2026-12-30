---
version: 1.0
status: approved
date: 2026-12-30
requires: design.md
ux-design: ux-design.md
---

# Development Plan: Habit Tracking

## Summary

- **Total tasks** — 15
- **Estimated effort** — about 1 to 2 hours of agent working time, including the test runs and not counting
  waits for the owner. Sizes (S, M, L) compare tasks with each other
- **Critical path** — [T-002](#t-002--set-up-the-project) → [T-003](#t-003--build-calendar-dates-and-schedule-rules) → [T-005](#t-005--build-the-local-database-queries-and-commands) → [T-007](#t-007--build-the-activity-form-and-activity-list) → [T-008](#t-008--build-the-today-screen) → [T-013](#t-013--make-the-app-installable-offline-and-private) → [T-014](#t-014--set-up-ci-and-hosting) → [T-015](#t-015--automate-end-to-end-tests-and-run-the-feature-gate)
- **Contract test cases** — 54 in this plan; T-001 adds the component and end-to-end cases

Tasks are built one at a time in number order, which respects every dependency.

### Needed from the owner

| What | Needed by |
|---|---|
| A Cloudflare account, its two deploy secrets in GitHub, and the go-ahead to publish | The first deploy, after [T-014](#t-014--set-up-ci-and-hosting); development does not wait for it |

## Production Standard

The owner asked for production grade on 2026-12-30. Beyond the approved requirements, this plan adds:

| Area | What is added | Task |
|---|---|---|
| Data safety | Stored data from every released version still opens; a clear screen when the database cannot open | T-005, T-006 |
| Failures | Error details the user can copy. No error-tracking service, because NFR-006 forbids sending data out | T-006 |
| Security | Response headers, dependency and secret scanning, security review of the finished code | T-014, T-015 |
| Releases | Preview for each pull request, release started by hand, check after release, tested rollback | T-014 |
| Size | A limit on the first download, checked on every change | T-014 |

## Tasks

### T-001 — Design test cases

```yaml
- title: Design test cases
- description: >
    Using the software-tester-design skill, produce structured TC-xxx cases in test-cases.md
    covering unit boundaries, component behaviour, data access, and end-to-end flows from
    requirements.md, design.md and ux-design.md. There is no network API, so there are no TC-A cases.
    End the file with a table that maps each TC-U / TC-I contract id of this plan to the TC-C / TC-E ids
    that extend it, and names the engineering task that automates each TC-C case.
- agent: software-tester-design
- depends_on: []
- status: backlog
- size: M
```

#### Acceptance criteria for T-001

- [ ] `test-cases.md` documents the system under test and its boundaries
- [ ] Every FR and NFR in `requirements.md` is covered by at least one TC id, shown in a coverage table
- [ ] Cases cover happy paths, boundaries, error paths and each row of design.md, Consistency Rules
- [ ] Each case has Level, Preconditions, Input, Expected output and Mock needed
- [ ] The mapping table names one engineering task for every TC-C case
- [ ] The TC-E cases include offline use, two open tabs, import and export, keyboard use, 360 px width and the speed bars

**Notes** — Runs first; it needs no code. The engineering tasks that automate its TC-C cases depend on it.

### T-002 — Set up the project

```yaml
- title: Set up the project
- description: >
    Create the app in the repository root with the stack and commands of tech-stack.md, so every later task
    has a working lint, type-check, test, build and end-to-end command. The scaffold script creates a new
    folder; move its result to the root and leave .claude/ and docs/ untouched. Replace its ESLint with
    Biome, remove TanStack Query and Zustand (ADR-003), and initialise shadcn/ui on the Radix base.
- agent: web-developer
- depends_on: []
- status: backlog
- size: M
```

#### Acceptance criteria for T-002

- [ ] Every command in the Commands table of `tech-stack.md` exists and exits 0 on the new project
- [ ] TypeScript runs in strict mode
- [ ] Biome checks hooks, accessibility and the import direction `routes → features → db → domain`; importing a feature from `src/domain` fails lint
- [ ] Biome ignores `.claude/`, `docs/` and generated files
- [ ] Playwright runs one smoke test against the production build in Chromium, Firefox and WebKit
- [ ] `README.md` says what the app is and lists the commands

#### Test cases (TDD contract) for T-002

```yaml
unit:
  - id: TC-U-001
    scenario: "class names merge with the later one winning"
    given: "the cn helper"
    when: "cn is called with two padding classes"
    then: "only the later class remains"
    test_data:
      input: ["p-4", "p-2"]
      expected: "p-2"
```

**Notes** — Record exact versions in the lock file. A version that differs from `tech-stack.md` by a major goes to the owner.

### T-003 — Build calendar dates and schedule rules

```yaml
- title: Build calendar dates and schedule rules
- description: >
    Implement src/domain/dates.ts and src/domain/schedule.ts as pure functions, with the shared types of
    design.md, Data Model. Everything else that touches a date depends on these (NFR-010).
- agent: web-developer
- depends_on: [T-002]
- status: backlog
- size: M
```

#### Acceptance criteria for T-003

- [ ] No function in `src/domain` reads the clock, except `today`, which accepts the instant as an argument
- [ ] The unit tests pass with the time zone set to Asia/Bangkok, America/New_York and UTC
- [ ] Branch coverage of both files is at least 95%

#### Test cases (TDD contract) for T-003

```yaml
unit:
  - id: TC-U-002
    scenario: "adding a day crosses the year end"
    given: "31 December 2026"
    when: "addDays is called with 1"
    then: "the next year's first day is returned"
    test_data:
      input: { date: "2026-12-31", days: 1 }
      expected: "2027-01-01"
  - id: TC-U-003
    scenario: "adding a day respects a leap year"
    given: "28 February 2028"
    when: "addDays is called with 1"
    then: "29 February is returned"
    test_data:
      input: { date: "2028-02-28", days: 1 }
      expected: "2028-02-29"
  - id: TC-U-004
    scenario: "a Sunday belongs to the week that began on Monday"
    given: "Sunday 3 January 2027"
    when: "mondayOf is called"
    then: "the Monday six days earlier is returned"
    test_data:
      input: "2027-01-03"
      expected: "2026-12-28"
  - id: TC-U-005
    scenario: "today is the local calendar date"
    given: "the time zone is Asia/Bangkok"
    when: "today is called with a late UTC instant"
    then: "the local date, already the next day, is returned"
    test_data:
      input: "2026-12-30T17:30:00Z"
      expected: "2026-12-31"
  - id: TC-U-006
    scenario: "the first rule applies to dates before it"
    given: "one rule effective from 2026-12-28"
    when: "ruleOn is called for an earlier date"
    then: "that rule is returned"
    test_data:
      input: "2026-12-10"
      expected: { effectiveFrom: "2026-12-28" }
  - id: TC-U-007
    scenario: "each week uses its own rule"
    given: "target 5 from 2026-12-21 and target 8 from 2026-12-28"
    when: "ruleOn is called for a date in each week"
    then: "each date gets its week's target"
    test_data:
      input: ["2026-12-27", "2026-12-28"]
      expected: [5, 8]
  - id: TC-U-008
    scenario: "chosen weekdays decide the due dates"
    given: "Monday, Wednesday and Friday schedule, started 2026-12-01"
    when: "isDue is called for Tuesday and Wednesday"
    then: "only Wednesday is due"
    test_data:
      input: ["2026-12-29", "2026-12-30"]
      expected: [false, true]
  - id: TC-U-009
    scenario: "a pause ends on the restore date"
    given: "daily schedule, pause from 2026-12-23 to 2026-12-28"
    when: "isActive is called around the pause"
    then: "both start and middle are paused and the restore date is active"
    test_data:
      input: ["2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28"]
      expected: [true, false, false, true]
  - id: TC-U-010
    scenario: "an earlier entry moves the start date"
    given: "created 2026-12-20, first entry 2026-12-15"
    when: "startOf is called"
    then: "the entry's date is returned"
    test_data:
      input: { createdOn: "2026-12-20", firstEntryOn: "2026-12-15" }
      expected: "2026-12-15"
```

### T-004 — Build consistency calculations

```yaml
- title: Build consistency calculations
- description: >
    Implement src/domain/consistency.ts: current and longest streak, completion rates, heatmap cells and the
    12-week trend, for one activity and for all, following design.md, Consistency Rules, and FR-016 and
    FR-018 to FR-025. These figures are the point of the product, so each rule gets its own test.
- agent: web-developer
- depends_on: [T-003]
- status: backlog
- size: L
```

#### Acceptance criteria for T-004

- [ ] Every row of design.md, Consistency Rules has at least one test
- [ ] Branch coverage of the file is at least 95% (NFR-011)
- [ ] Functions take rows and today as arguments and import nothing from `db`, React or a feature
- [ ] The result for a fixed input is the same in Asia/Bangkok, America/New_York and UTC

#### Test cases (TDD contract) for T-004

```yaml
unit:
  - id: TC-U-011
    scenario: "an unfinished today does not break a daily streak"
    given: "today is Wednesday 2026-12-30; started 2026-12-26; 26 December missed"
    when: "currentStreak is called"
    then: "the three completed days before today are counted"
    test_data:
      input: { completed: ["2026-12-27", "2026-12-28", "2026-12-29"] }
      expected: { value: 3, unit: "days" }
  - id: TC-U-012
    scenario: "a finished today extends the streak"
    given: "today is Wednesday 2026-12-30; started 2026-12-26; 26 December missed"
    when: "currentStreak is called"
    then: "today is counted too"
    test_data:
      input: { completed: ["2026-12-27", "2026-12-28", "2026-12-29", "2026-12-30"] }
      expected: { value: 4, unit: "days" }
  - id: TC-U-013
    scenario: "days that are not due do not break a streak"
    given: "today is Wednesday 2026-12-30; Monday, Wednesday, Friday schedule, started 2026-12-18; 18 December missed"
    when: "currentStreak is called"
    then: "consecutive due dates are counted"
    test_data:
      input: { completed: ["2026-12-21", "2026-12-23", "2026-12-25", "2026-12-28"] }
      expected: { value: 4, unit: "days" }
  - id: TC-U-014
    scenario: "an unmet current week does not break a weekly streak"
    given: "today is Wednesday 2026-12-30; 3 times a week, started 2026-12-07; completed days per week from 7 December: 2, 3, 3, 1"
    when: "currentStreak is called"
    then: "the two met weeks before this one are counted"
    test_data:
      input: { perWeek: [2, 3, 3, 1] }
      expected: { value: 2, unit: "weeks" }
  - id: TC-U-015
    scenario: "an archived period does not break a streak"
    given: "today is Wednesday 2026-12-30; daily, started 2026-12-20, paused from 2026-12-23 to 2026-12-28"
    when: "currentStreak is called"
    then: "the days on both sides join"
    test_data:
      input: { completed: ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-28", "2026-12-29"] }
      expected: { value: 5, unit: "days" }
  - id: TC-U-016
    scenario: "changing from daily to weekly starts a new streak"
    given: "today is Wednesday 2026-12-30; daily until 2026-12-20, 2 times a week from 2026-12-21; every day completed through 2026-12-22"
    when: "currentStreak is called"
    then: "only the met weekly week counts"
    test_data:
      input: { switchedOn: "2026-12-21" }
      expected: { value: 1, unit: "weeks" }
  - id: TC-U-017
    scenario: "an unfinished today is left out of the rate"
    given: "today is Wednesday 2026-12-30; daily, started 2026-12-01; missed 2026-12-26"
    when: "rate is called for 7 days"
    then: "five of six due dates are counted"
    test_data:
      input: { windowDays: 7, completedInWindow: 5 }
      expected: { completed: 5, expected: 6, percent: 83 }
  - id: TC-U-018
    scenario: "a weekly rate uses the active days"
    given: "today is Wednesday 2026-12-30; 3 times a week, started 2026-12-01; two completed days in the window, today not completed"
    when: "rate is called for 7 days"
    then: "expected is 3 × 6 ÷ 7"
    test_data:
      input: { windowDays: 7, completedInWindow: 2 }
      expected: { percent: 78 }
  - id: TC-U-019
    scenario: "a weekly rate never passes 100%"
    given: "today is Wednesday 2026-12-30; 3 times a week, started 2026-12-01; five completed days in the window"
    when: "rate is called for 7 days"
    then: "the rate is capped"
    test_data:
      input: { windowDays: 7, completedInWindow: 5 }
      expected: { percent: 100 }
  - id: TC-U-020
    scenario: "nothing expected gives no rate"
    given: "today is Wednesday 2026-12-30; daily, created today, not completed"
    when: "rate is called for 30 days"
    then: "no percentage is returned"
    test_data:
      input: { windowDays: 30 }
      expected: { percent: null }
  - id: TC-U-021
    scenario: "the overall rate adds completions and expectations"
    given: "today is Wednesday 2026-12-30; the activities of TC-U-017 and TC-U-018"
    when: "overallRate is called for 7 days"
    then: "7 of 8.57 is returned as a percentage"
    test_data:
      input: { windowDays: 7 }
      expected: { percent: 82 }
  - id: TC-U-022
    scenario: "heatmap shades follow the share of the target"
    given: "a due day with target 8"
    when: "shade is called for each amount"
    then: "amounts map to missed, low, high and complete"
    test_data:
      input: [0, 3, 4, 7, 8, 10]
      expected: [0, 1, 2, 2, 3, 3]
  - id: TC-U-023
    scenario: "the overall heatmap counts weekly activities only when done"
    given: "4 activities due with 2 completed, and 1 of 2 weekly activities completed that day"
    when: "overallCell is called"
    then: "three of five is returned"
    test_data:
      input: { due: 4, dueCompleted: 2, weeklyCompleted: 1 }
      expected: { completed: 3, of: 5, shade: 2 }
  - id: TC-U-024
    scenario: "heatmap and trend cover the right weeks"
    given: "today is Wednesday 2026-12-30; "
    when: "heatmapRange and trendWeeks are called"
    then: "53 and 12 weeks ending with the current one are returned"
    test_data:
      input: "2026-12-30"
      expected: { heatmapFrom: "2025-12-29", trendFrom: "2026-10-12", trendWeeks: 12 }
```

**Notes** — Expected check-ins can be fractional for weekly activities. Return the exact number and round only for display.

### T-005 — Build the local database, queries and commands

```yaml
- title: Build the local database, queries and commands
- description: >
    Implement src/domain/schemas.ts and src/db/ as in design.md, Data Model and Commands: the Dexie tables,
    starter categories, period-limited queries, and every write in one transaction. replaceAll is included
    because it is a write; reading and checking the file belongs to T-012 (FR-026, NFR-009).
- agent: web-developer
- depends_on: [T-003]
- status: backlog
- size: L
```

#### Acceptance criteria for T-005

- [ ] Every command of design.md, Commands exists with the behaviour and rejections listed there
- [ ] A new database holds the six starter categories and Uncategorized
- [ ] No query used by a list or overall screen reads entries outside the period it shows
- [ ] Setting and clearing entries keeps `firstEntryOn` equal to the earliest remaining entry
- [ ] A test proves a failed write changes nothing, for `deleteActivity`, `deleteCategory` and `replaceAll`
- [ ] A stored sample of version 1 data is kept in the tests, and a test opens it with the current code; every later schema version must pass it

#### Test cases (TDD contract) for T-005

```yaml
unit:
  - id: TC-U-025
    scenario: "an activity name must have 1 to 60 characters"
    given: "the activity schema"
    when: "names of 0, 1, 60 and 61 characters are parsed"
    then: "only 1 and 60 are accepted"
    test_data:
      input: [0, 1, 60, 61]
      expected: [false, true, true, false]
  - id: TC-U-026
    scenario: "a duration target has limits"
    given: "the activity schema with measurement duration"
    when: "targets are parsed"
    then: "1 to 1,440 whole minutes are accepted"
    test_data:
      input: [0, 1, 1440, 1441, 1.5]
      expected: [false, true, true, false, false]
integration:
  - id: TC-I-001
    scenario: "editing a target keeps earlier weeks"
    given: "an activity created 2026-12-14 with target 5; today is 2026-12-30"
    when: "updateActivity sets the target to 8, then to 9"
    then: "one rule is added for this week and then replaced"
    test_data:
      input: [8, 9]
      expected: [{ effectiveFrom: "2026-12-14", target: 5 }, { effectiveFrom: "2026-12-28", target: 9 }]
  - id: TC-I-002
    scenario: "quick taps are all counted"
    given: "a count activity with no entry today"
    when: "addToEntry(1) is called 10 times without waiting"
    then: "the stored value is 10"
    test_data:
      input: { calls: 10, amount: 1 }
      expected: 10
  - id: TC-I-003
    scenario: "a future entry is refused"
    given: "today is 2026-12-30"
    when: "setEntry is called for 2026-12-31"
    then: "it rejects and no row exists"
    test_data:
      input: "2026-12-31"
      expected: { rejected: true, rows: 0 }
  - id: TC-I-004
    scenario: "clearing the first entry moves the first entry date"
    given: "entries on 2026-12-10 and 2026-12-15"
    when: "setEntry writes 0 on 2026-12-10"
    then: "the row is gone and firstEntryOn is the later date"
    test_data:
      input: { date: "2026-12-10", value: 0 }
      expected: { firstEntryOn: "2026-12-15" }
  - id: TC-I-005
    scenario: "measurement is locked by an entry"
    given: "a count activity with one entry"
    when: "updateActivity changes measurement to duration"
    then: "it rejects and the activity is unchanged"
    test_data:
      input: { measurement: "duration" }
      expected: { rejected: true }
  - id: TC-I-006
    scenario: "deleting a category keeps its activities"
    given: "category Health with 2 activities"
    when: "deleteCategory is called"
    then: "both activities are uncategorized and Health is gone"
    test_data:
      input: "health"
      expected: { moved: 2, categoryId: "uncategorized" }
  - id: TC-I-007
    scenario: "category names are unique ignoring case"
    given: "category Health exists"
    when: "saveCategory is called with another case and spaces"
    then: "it rejects"
    test_data:
      input: " HEALTH "
      expected: { rejected: true }
  - id: TC-I-008
    scenario: "a failed replace keeps the old data"
    given: "1 activity with 3 entries, and a backup with a duplicate entry key"
    when: "replaceAll is called"
    then: "it rejects and the old data is intact"
    test_data:
      input: { duplicateKey: true }
      expected: { activities: 1, entries: 3 }
  - id: TC-I-009
    scenario: "archive and restore on one day leaves no pause"
    given: "an active activity"
    when: "archiveActivity then restoreActivity are called on the same date"
    then: "pauses is empty"
    test_data:
      input: "2026-12-30"
      expected: []
```

### T-006 — Build the app frame

```yaml
- title: Build the app frame
- description: >
    Build the theme tokens, navigation, routes with typed URL state, page heading and focus handling, messages,
    not found and error states, and src/hooks/use-today.ts, per ux-design.md, App frame, Theme tokens and
    Shared layout. Unfinished screens show their heading only (NFR-007, NFR-008).
- agent: web-developer
- depends_on: [T-001, T-002]
- status: backlog
- size: M
```

#### Acceptance criteria for T-006

- [ ] All routes of design.md, Routes exist, each with its own title and heading
- [ ] Side navigation shows from 768 px and the bottom bar below it; the current item has `aria-current="page"`
- [ ] Light and dark tokens match ux-design.md, Theme tokens and follow the device setting
- [ ] On a page change focus moves to the page heading, and a skip link is the first tab stop
- [ ] An axe check of every route reports no violation in light and dark mode
- [ ] When the database cannot be opened or was closed by the browser, a screen says so and offers [Reload], instead of showing an empty app
- [ ] The unexpected error screen offers [Copy details] with the app version, browser and error, and no activity names or entries
- [ ] The TC-C cases T-001 maps to this task are automated and pass

#### Test cases (TDD contract) for T-006

```yaml
unit:
  - id: TC-U-027
    scenario: "an invalid or future date falls back to today"
    given: "today is 2026-12-30"
    when: "the date search parameter is parsed"
    then: "only the real past date is kept"
    test_data:
      input: ["2026-12-15", "2026-12-31", "2026-02-30", "abc"]
      expected: ["2026-12-15", undefined, undefined, undefined]
  - id: TC-U-028
    scenario: "today changes at midnight"
    given: "the app is open at 23:59:59 local time on 2026-12-30"
    when: "two seconds pass"
    then: "useToday returns the new date"
    test_data:
      input: { advanceMs: 2000 }
      expected: "2026-12-31"
```

### T-007 — Build the activity form and activity list

```yaml
- title: Build the activity form and activity list
- description: >
    Build the create and edit form and the Activities screen with category filter, active and archived tabs,
    per ux-design.md, Activity form and Activities screen (FR-001 to FR-005, FR-012).
- agent: web-developer
- depends_on: [T-001, T-005, T-006]
- status: backlog
- size: L
```

#### Acceptance criteria for T-007

- [ ] An activity of each measurement type and each schedule can be created and edited
- [ ] Each invalid field shows the message given in ux-design.md, typed values stay, and focus moves to the first invalid field
- [ ] Measurement is disabled, with its reason, when the activity has an entry
- [ ] Editing target or schedule shows the Monday from which it applies
- [ ] Closing a changed form asks before discarding
- [ ] The form is a dialog from 768 px and a bottom sheet below it
- [ ] The TC-C cases T-001 maps to this task are automated and pass

#### Test cases (TDD contract) for T-007

```yaml
unit:
  - id: TC-U-029
    scenario: "all seven weekdays become every day"
    given: "the form values"
    when: "they are converted to a schedule"
    then: "the daily schedule is returned"
    test_data:
      input: { kind: "weekdays", days: [1, 2, 3, 4, 5, 6, 7] }
      expected: { kind: "daily" }
  - id: TC-U-030
    scenario: "schedules read naturally"
    given: "the schedule label function"
    when: "each kind is formatted"
    then: "short English labels are returned"
    test_data:
      input: [{ kind: "daily" }, { kind: "weekdays", days: [1, 3, 5] }, { kind: "weekly", times: 3 }]
      expected: ["Every day", "Mon Wed Fri", "3 a week"]
```

### T-008 — Build the Today screen

```yaml
- title: Build the Today screen
- description: >
    Build the date selection, the three groups and all check-in controls, per ux-design.md, Today screen
    (FR-011 to FR-015, FR-017). This is the screen used every day.
- agent: web-developer
- depends_on: [T-001, T-005, T-006, T-007]
- status: backlog
- size: L
```

#### Acceptance criteria for T-008

- [ ] Activities appear in Due, This week or Not due according to the selected date, and keep their order after a check-in
- [ ] A done / not done activity is recorded and undone with one action
- [ ] [+] and [-] change counts by 1 and durations by 5; typed values are saved on Enter or on leaving the field and restored on Escape
- [ ] Any past date can be selected and edited; future dates cannot be selected
- [ ] On a past date the heading is that date and [Back to today] is shown
- [ ] When a save fails, the row keeps its old value and the message with [Try again] stays until closed
- [ ] First use, nothing due and empty category states match ux-design.md
- [ ] The TC-C cases T-001 maps to this task are automated and pass

#### Test cases (TDD contract) for T-008

```yaml
unit:
  - id: TC-U-031
    scenario: "activities are grouped for a date"
    given: "Wednesday 2026-12-30 with a daily, a Tuesday-only, a weekly and an archived activity"
    when: "groupForDate is called"
    then: "each lands in its group and the archived one is left out"
    test_data:
      input: "2026-12-30"
      expected: { due: ["daily"], week: ["weekly"], notDue: ["tuesday"] }
  - id: TC-U-032
    scenario: "typed amounts are checked"
    given: "the amount parser with maximum 9999"
    when: "values are parsed"
    then: "whole numbers in range are accepted"
    test_data:
      input: ["0", "12", "9999", "10000", "1.5", ""]
      expected: [0, 12, 9999, null, null, null]
integration:
  - id: TC-I-010
    scenario: "a failed save is never shown as saved"
    given: "the database rejects writes"
    when: "the checkbox of Stretch is pressed"
    then: "it stays unchecked and the error names the activity"
    test_data:
      input: "Stretch"
      expected: { checked: false, message: "Couldn't save \"Stretch\". Nothing was changed." }
```

### T-009 — Build category management

```yaml
- title: Build category management
- description: >
    Build the Categories section of Settings: add, rename, recolour and delete, per ux-design.md, Settings
    (FR-008 to FR-010).
- agent: web-developer
- depends_on: [T-001, T-005, T-006]
- status: backlog
- size: S
```

#### Acceptance criteria for T-009

- [ ] A category can be added, renamed, recoloured and deleted, and the change shows on other screens without a reload
- [ ] Uncategorized offers no edit or delete
- [ ] Deleting a used category says how many activities will move before it happens
- [ ] A duplicate name shows the message given in ux-design.md
- [ ] Each colour has a visible name and the chosen one shows a check icon
- [ ] The TC-C cases T-001 maps to this task are automated and pass

#### Test cases (TDD contract) for T-009

```yaml
unit:
  - id: TC-U-033
    scenario: "the delete message counts activities"
    given: "the message function"
    when: "it is called for 0, 1 and 2 activities"
    then: "the right text is returned"
    test_data:
      input: { name: "Mind", counts: [0, 1, 2] }
      expected: ["Delete Mind?", "1 activity will move to Uncategorized.", "2 activities will move to Uncategorized."]
```

### T-010 — Build the charts and the Consistency screen

```yaml
- title: Build the charts and the Consistency screen
- description: >
    Build the number tiles, Heatmap and trend components and the overall Consistency screen, per ux-design.md,
    Consistency screen, Heatmap details and Trend details (FR-021 to FR-025). T-011 reuses the components.
- agent: web-developer
- depends_on: [T-001, T-004, T-005, T-006]
- status: backlog
- size: L
```

#### Acceptance criteria for T-010

- [ ] The screen shows overall rates, the 53-week heatmap, the 12-week trend and the 30-day rate of each activity
- [ ] The five heatmap day states can be told apart in greyscale
- [ ] A day's date and value show on hover, focus and tap, and [Open day] opens Today on that date
- [ ] The heatmap is one tab stop and supports arrow keys, Home, End and Enter
- [ ] The trend can be shown as a table with the same values
- [ ] A week with nothing expected is a gap in the line
- [ ] Recharts is not in the entry bundle
- [ ] Loading and empty states match ux-design.md, and axe reports no violation in light and dark mode
- [ ] The TC-C cases T-001 maps to this task are automated and pass

#### Test cases (TDD contract) for T-010

```yaml
unit:
  - id: TC-U-034
    scenario: "a heatmap day has a full spoken name"
    given: "15 December 2026, 5 of 8 glasses"
    when: "dayLabel is called"
    then: "date, amount and share are included"
    test_data:
      input: { date: "2026-12-15", value: 5, target: 8, unit: "glasses" }
      expected: "Tuesday 15 December, 5 of 8 glasses, 63%"
  - id: TC-U-035
    scenario: "arrow keys stay inside the grid"
    given: "focus on today, the last day"
    when: "the right arrow is pressed"
    then: "focus does not move"
    test_data:
      input: { focus: "2026-12-30", key: "ArrowRight" }
      expected: "2026-12-30"
```

### T-011 — Build the activity detail page

```yaml
- title: Build the activity detail page
- description: >
    Build the page for one activity with streaks, rates, heatmap, trend, weekly totals, and the edit, archive,
    restore and delete actions, per ux-design.md, Activity detail (FR-006, FR-007, FR-020 to FR-025).
- agent: web-developer
- depends_on: [T-007, T-010]
- status: backlog
- size: M
```

#### Acceptance criteria for T-011

- [ ] Current and longest streak are shown in days or weeks according to the schedule
- [ ] The weekly total chart shows for count and duration activities only
- [ ] Archiving hides the activity from Today, and its message offers [Undo]
- [ ] An archived activity shows its badge and [Restore]
- [ ] The delete confirmation names the activity and its number of entries; Cancel changes nothing
- [ ] An unknown id shows the not found state
- [ ] The TC-C cases T-001 maps to this task are automated and pass

#### Test cases (TDD contract) for T-011

```yaml
unit:
  - id: TC-U-036
    scenario: "streak labels use the right plural"
    given: "the streak label function"
    when: "it is called for several values"
    then: "singular and plural are correct"
    test_data:
      input: [{ value: 0, unit: "days" }, { value: 1, unit: "weeks" }, { value: 12, unit: "days" }]
      expected: ["0 days", "1 week", "12 days"]
integration:
  - id: TC-I-011
    scenario: "deleting removes only that activity's entries"
    given: "activity A with 3 entries and B with 2"
    when: "A is deleted from its page"
    then: "B keeps its entries and the list screen opens"
    test_data:
      input: "A"
      expected: { activities: ["B"], entries: 2 }
```

### T-012 — Build export and import

```yaml
- title: Build export and import
- description: >
    Build the Backup section of Settings: export to JSON, file checks in the order of design.md, Backup file,
    the comparison before replacing, and all messages, per ux-design.md, Settings (FR-027 to FR-029).
- agent: web-developer
- depends_on: [T-001, T-005, T-006]
- status: backlog
- size: L
```

#### Acceptance criteria for T-012

- [ ] The export is named `habit-tracking-YYYY-MM-DD.json` and matches design.md, Backup file
- [ ] Exporting, clearing the database and importing gives back identical categories, activities and entries
- [ ] Each of the six groups of checks has a test with a file that fails it, and current data is unchanged after each
- [ ] The comparison shows current and file counts, and nothing is written before [Replace all]
- [ ] The dialog cannot be closed while importing
- [ ] The last export date is updated by an export and not by an import
- [ ] The TC-C cases T-001 maps to this task are automated and pass

#### Test cases (TDD contract) for T-012

```yaml
unit:
  - id: TC-U-037
    scenario: "a newer format is refused with its own message"
    given: "a valid file with format version 2"
    when: "checkBackup is called"
    then: "the newer version reason is returned"
    test_data:
      input: { formatVersion: 2 }
      expected: { ok: false, reason: "newer-version" }
  - id: TC-U-038
    scenario: "an entry for a missing activity is refused"
    given: "a file with an entry whose activity is not in it"
    when: "checkBackup is called"
    then: "the inconsistent data reason is returned"
    test_data:
      input: { entryActivity: "missing" }
      expected: { ok: false, reason: "inconsistent" }
  - id: TC-U-039
    scenario: "one day of future tolerance"
    given: "today is 2026-12-30"
    when: "files with entries tomorrow and in two days are checked"
    then: "only tomorrow is accepted"
    test_data:
      input: ["2026-12-31", "2027-01-01"]
      expected: [true, false]
  - id: TC-U-040
    scenario: "the size limit is exact"
    given: "files of 50 MB and one byte more"
    when: "the size is checked"
    then: "only the first passes"
    test_data:
      input: [52428800, 52428801]
      expected: [true, false]
integration:
  - id: TC-I-012
    scenario: "a round trip keeps everything"
    given: "activities of all types with rules, a pause and Thai names"
    when: "data is exported, cleared and imported"
    then: "the database content is identical"
    test_data:
      input: { name: "ดื่มน้ำ" }
      expected: { identical: true }
```

**Notes** — Imported text is untrusted: render it as text only.

### T-013 — Make the app installable, offline and private

```yaml
- title: Make the app installable, offline and private
- description: >
    Add the service worker, app manifest and icons, the update message, the content security policy, and the
    storage protection request with its status in Settings, per design.md, Security and Privacy, ADR-008,
    and ux-design.md, App frame and Settings (FR-030, NFR-004 to NFR-006).
- agent: web-developer
- depends_on: [T-008, T-009, T-011, T-012]
- status: backlog
- size: M
```

#### Acceptance criteria for T-013

- [ ] After one visit, every route opens and a check-in is saved with the network off
- [ ] The manifest has a name, start URL, standalone display, and 192 px, 512 px and maskable icons, and Chrome reports the app as installable
- [ ] A new version shows the update message and reloads only when the user chooses
- [ ] The production build has a content security policy limited to its own origin, and no screen causes a violation
- [ ] A test that visits every screen sees no request to another origin
- [ ] Storage protection is requested after the first activity is created, and Settings shows the real status
- [ ] The TC-C cases T-001 maps to this task are automated and pass

#### Test cases (TDD contract) for T-013

```yaml
unit:
  - id: TC-U-041
    scenario: "storage status covers all browsers"
    given: "the storage status function"
    when: "the browser reports protected, not protected, or has no support"
    then: "each gives its own status"
    test_data:
      input: [true, false, undefined]
      expected: ["protected", "not-protected", "not-protected"]
```

**Notes** — The policy is added at build time as a meta tag, so the tests on the production build see it.

### T-014 — Set up CI and hosting

```yaml
- title: Set up CI and hosting
- description: >
    Add a GitHub Actions workflow that runs the checks on every push and pull request, and the Cloudflare Pages
    configuration, security headers and release process (ADR-010). Deploying needs the owner's Cloudflare account.
- agent: devops-engineer
- depends_on: [T-013]
- status: backlog
- size: M
```

#### Acceptance criteria for T-014

- [ ] The workflow runs lint, type-check, coverage, build and end-to-end tests in jobs that can run at the same time, and fails when any of them fails
- [ ] Actions are pinned to a commit and the workflow has read-only permissions by default
- [ ] Opening `/consistency` directly on the static host serves the app, not a 404
- [ ] `index.html` and the service worker are not cached by the host; hashed files are cached for a year
- [ ] Each pull request gets a preview address; preview and release jobs are skipped when the Cloudflare secrets are missing
- [ ] A release is started by hand, from `main` only, and only for a commit whose checks passed
- [ ] After a release, a smoke test opens the live address and fails the job when the app does not start
- [ ] The host sends `Strict-Transport-Security`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy` and `frame-ancestors 'none'`
- [ ] The checks fail on a known high or critical vulnerability in a shipped dependency and on a committed secret, and Dependabot is configured
- [ ] The checks fail when the JavaScript for the first screen is over 200 kB compressed
- [ ] `docs/overview/runbook.md` covers release, rollback and connecting Cloudflare; rollback is tried once on the live site after the first release
- [ ] `README.md` lists the secrets and the steps the owner takes to connect Cloudflare

#### Test cases (TDD contract) for T-014

```yaml
unit:
  - id: TC-U-042
    scenario: "cache rules cover the right files"
    given: "the built headers file"
    when: "the rules for three paths are read"
    then: "only hashed assets are cached long"
    test_data:
      input: ["/index.html", "/sw.js", "/assets/*"]
      expected: ["no-cache", "no-cache", "public, max-age=31536000, immutable"]
```

**Notes** — No secret goes into the repository. The first deploy publishes the app, so it waits for the owner's go-ahead.

### T-015 — Automate end-to-end tests and run the feature gate

```yaml
- title: Automate end-to-end tests and run the feature gate
- description: >
    Using the software-tester-automation skill, convert the TC-E cases into Playwright specs, including
    accessibility, 360 px width, two tabs, offline and the speed bars of NFR-001 to NFR-003. This is the last
    task of the plan and it owns the feature gate: every step of the full suite, the whole end-to-end run
    included, on HEAD.
- agent: software-tester-automation
- depends_on: [T-001, T-002, T-003, T-004, T-005, T-006, T-007, T-008, T-009, T-010, T-011, T-012, T-013, T-014]
- status: backlog
- size: L
```

#### Acceptance criteria for T-015

- [ ] All TC-* cases are automated and passing
- [ ] Branch coverage of `src/domain` is at least 95%, and line coverage of `src` at least 80%
- [ ] End-to-end specs pass in Chromium, Firefox and WebKit
- [ ] NFR-001, NFR-002 and NFR-003 are measured with the reference data set at 4× CPU slowdown, and the numbers are in the report
- [ ] axe reports no WCAG 2.1 A or AA violation on any screen, in light and dark mode
- [ ] No page scrolls sideways at 360 px
- [ ] A security review of the finished code has no open high or critical finding
- [ ] `test-report.md` is written, with pass or fail per TC id
- [ ] Full suite green on HEAD, unrelated failures included; the run (sha, numbers) is in the report

**Notes** — Do not move this task to `review` while any step of the full suite is red, whoever caused the failure. Speed tests run alone, not beside other suites, or the numbers mean nothing. The specs can run in parallel workers.
