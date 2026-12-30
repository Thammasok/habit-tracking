---
version: 1.0
status: approved
date: 2026-12-30
requires: requirements.md
---

# System Design: Habit Tracking

Technologies are listed in [tech-stack.md](../../../overview/tech-stack.md).

## Architecture Overview

A static web app. All logic runs in the browser, and the device's IndexedDB is the only store.

```mermaid
flowchart LR
  Host[Static host] -- "app files, first visit and updates" --> SW[Service worker cache]
  SW --> UI
  subgraph Browser
    UI[Routes and components] -- "live queries" --> Q[Queries]
    UI -- "user actions" --> C[Commands]
    Q --> DB[(IndexedDB)]
    C --> DB
    DB -. "change notice, all tabs" .-> Q
    Q -- "rows" --> S[Consistency rules, pure]
    S -- "streaks, rates, heatmap, trend" --> UI
    UI --> B[Backup]
    B --> DB
    B <--> F[/JSON file/]
  end
```

Two rules keep it simple and testable:

1. **The database is the only truth.** Components never hold a copy of saved data. A check-in writes to
   the database and the screen updates from the resulting change notice, so an unsaved change can never
   look saved ([FR-017](requirements.md#fr-017)).
2. **Consistency rules are pure functions.** They take rows and "today" as arguments and touch neither
   the database, React nor the clock ([NFR-011](requirements.md#nfr-011)).

## Components

| Component | Responsibility |
|---|---|
| `src/domain/dates.ts` | Calendar-date arithmetic on `YYYY-MM-DD`: add days, weekday, Monday of a week, ranges, today |
| `src/domain/schedule.ts` | Which rule applies on a date, whether a date is active, paused or due |
| `src/domain/consistency.ts` | Streaks, completion rates, heatmap cells, weekly trend |
| `src/domain/schemas.ts` | Zod schemas and types for every stored record, shared by forms and import |
| `src/db/database.ts` | Dexie tables, versions, starter categories |
| `src/db/queries.ts` | Reads, each limited to the period its screen shows |
| `src/db/commands.ts` | Every write, each in one transaction |
| `src/features/today/` | Today screen: date selector, check-in controls, category filter |
| `src/features/activities/` | Activity list, form, archive, restore, delete |
| `src/features/consistency/` | Overall view and one activity's figures: streak, rate, heatmap, trend |
| `src/features/categories/` | Category management |
| `src/features/backup/` | Export, import check and preview, storage status |
| `src/hooks/use-today.ts` | Current date; updates at midnight and when the app returns to the foreground |
| `src/components/ui/` | shadcn/ui components |

Imports go one way: `routes → features → db → domain`. `domain` imports nothing from the app, and
features do not import each other. A lint rule enforces this.

### Routes

| Route | Screen | URL state |
|---|---|---|
| `/` | Today | `date` (absent means today), `category` |
| `/consistency` | Consistency for all activities | |
| `/activities` | Active and archived activities | `category` |
| `/activities/$activityId` | One activity's consistency and actions | |
| `/settings` | Categories, export, import, storage status | |

An invalid or future `date` falls back to today. An unknown activity id shows a "not found" state.

## Data Model

```mermaid
erDiagram
  CATEGORY ||--o{ ACTIVITY : groups
  ACTIVITY ||--|{ RULE : "embedded history"
  ACTIVITY ||--o{ PAUSE : "embedded history"
  ACTIVITY ||--o{ ENTRY : has
  CATEGORY {
    string id PK
    string name UK
    string color
  }
  ACTIVITY {
    uuid id PK
    string name
    string categoryId FK
    string measurement
    string unit
    date createdOn
    date firstEntryOn
  }
  RULE {
    date effectiveFrom
    int target
    object schedule
  }
  PAUSE {
    date from
    date to
  }
  ENTRY {
    uuid activityId PK
    date date PK
    int value
  }
```

| Table | Key and indexes |
|---|---|
| `categories` | `id` |
| `activities` | `id`, `categoryId` |
| `entries` | `[activityId+date]`, `date` |
| `meta` | `key` (holds `lastExportAt`) |

```ts
type DateString = string; // YYYY-MM-DD, a calendar date with no time zone
type Schedule =
  | { kind: 'daily' }
  | { kind: 'weekdays'; days: number[] }      // 1 = Monday … 7 = Sunday, 1 to 6 distinct days
  | { kind: 'weekly'; times: number };        // 1 to 6
type Measurement = 'check' | 'count' | 'duration';
type Rule = { effectiveFrom: DateString; target: number; schedule: Schedule };
type Pause = { from: DateString; to: DateString | null }; // `to` is exclusive; null = archived now
```

Rules of the model:

- **Entry value** is at least 1. For `check` it is always 1 and so is the target, which gives all three
  measurement types one test: a day is completed when `value >= target`. Clearing an entry deletes the row.
- **`rules`** is ordered and never empty. `effectiveFrom` is always a Monday, so each week has exactly one
  rule. An edit replaces the current week's rule, or appends one. Dates before the first rule use the first
  ([FR-005](requirements.md#fr-005), [FR-016](requirements.md#fr-016)).
- **`firstEntryOn`** is updated in the same transaction as the entry. The start date is the earlier of it
  and `createdOn`, so it is known without reading history.
- **`pauses`** records archiving. An activity is archived when its last pause has `to: null`. Archiving
  and restoring on the same day leaves no pause.
- **Names** of categories are compared after trimming and lower-casing.
- **"Uncategorized"** has the fixed id `uncategorized`.
- **Deletion** is permanent. Deleting an activity and its entries is one transaction.

## Consistency Rules

The requirements define the figures; this section settles the details needed to code them. For any date,
an activity is **active** when the date is on or after its start date, not after today, and not in a pause.

| Case | Rule |
|---|---|
| Due date | Active, and the rule for that week is day-based and includes that weekday |
| Entry on a day that is not due | Shown on the heatmap; ignored by day-based streaks and rates |
| Entry inside a pause | Shown on the heatmap; ignored by streaks and rates |
| Week for a weekly rule | Met when it has at least N completed active days |
| Week with fewer than 7 active days, unmet | Neutral: neither extends nor breaks the streak |
| Schedule changes between day-based and weekly | Streak calculation stops at that week; runs before it do not join |
| Weekly rate over a window with several rules | Expected check-ins are added up day by day as N ÷ 7 of that day's rule |
| Today, not completed | Left out of both sides of the rate |
| Overall heatmap and trend | Include the active periods of activities archived since, so the past does not change when one is archived. The overall *rate* leaves archived activities out ([FR-022](requirements.md#fr-022)) |

Heatmap shades: nothing expected, 0%, 1–49%, 50–99%, 100%. A single-activity day above its target is 100%.

## API Contracts

There is no network API. These are the two contracts other code depends on.

### Commands

Each returns a promise that settles when the transaction has finished. A rejected promise means nothing
was changed; the caller shows an error message.

| Command | Behaviour | Rejects when |
|---|---|---|
| `createActivity(input)` | Adds an activity with its first rule | Input is invalid, category is missing |
| `updateActivity(id, input)` | Changes details; a new target or schedule updates the current week's rule | Measurement changed while entries exist |
| `archiveActivity(id)` / `restoreActivity(id)` | Opens or closes a pause | Not found |
| `deleteActivity(id)` | Removes the activity and its entries | Not found |
| `setEntry(id, date, value)` | Writes a value; 0 clears | Future date, value out of range |
| `addToEntry(id, date, amount)` | Reads and writes in one transaction, so quick taps are never lost; stops at the maximum | Future date |
| `saveCategory(input)` | Adds or changes a category | Name is taken, or category is built in |
| `deleteCategory(id)` | Moves its activities to `uncategorized`, then deletes | Category is built in |
| `replaceAll(backup)` | Clears and refills categories, activities and entries | Any write fails |

### Backup file

```json
{
  "app": "habit-tracking",
  "formatVersion": 1,
  "exportedAt": "2026-12-30T09:15:00.000Z",
  "categories": [{ "id": "health", "name": "Health", "color": "green" }],
  "activities": [{
    "id": "6f1c2a52-6c0e-4a55-9a43-0d1f6a1c7b11",
    "name": "Drink water",
    "categoryId": "health",
    "measurement": "count",
    "unit": "glasses",
    "createdOn": "2026-12-01",
    "rules": [{ "effectiveFrom": "2026-11-30", "target": 8, "schedule": { "kind": "daily" } }],
    "pauses": []
  }],
  "entries": [{ "activityId": "6f1c2a52-6c0e-4a55-9a43-0d1f6a1c7b11", "date": "2026-12-01", "value": 8 }]
}
```

`firstEntryOn` is not exported; import works it out from the entries.

Import checks run in this order and stop at the first group that fails, before anything is written:

1. Size is at most 50 MB.
2. Valid JSON, with `app` equal to `habit-tracking`.
3. `formatVersion` is supported. A newer one gets the message "made by a newer version of the app".
4. Every record matches its schema; unknown fields are rejected.
5. Records agree: ids and category names are unique, `uncategorized` exists, every reference resolves, at
   most one entry per activity and date, rules start on Mondays in order, pauses do not overlap, and values
   fit the measurement type.
6. No entry is later than tomorrow. One day of tolerance covers a backup from a device in a time zone
   ahead; such an entry is ignored by all figures until its date arrives.

## Security and Privacy

- A Content Security Policy limits scripts and connections to the app's own origin, so the browser itself
  blocks any third-party request ([NFR-006](requirements.md#nfr-006)). Fonts and icons are bundled.
- Imported text is untrusted: it is validated, and rendered only as text by React, never as HTML.
- Data is not encrypted. Anyone who can use the browser profile can read it, and so can anyone holding an
  exported file.

## Key Decisions

| Decision | Options Considered | Chosen | Rationale |
|---|---|---|---|
| ADR-001: App type | Vite SPA; Next.js | Vite SPA | No server, no indexed content, and it must work offline. A server framework adds nothing here |
| ADR-002: Local storage | localStorage; IndexedDB with Dexie; SQLite in WebAssembly | IndexedDB with Dexie | localStorage holds about 5 MB and the reference export is up to 10 MB. SQLite adds a large download for queries we do not need |
| ADR-003: Reading and state | Dexie live queries; TanStack Query; a Zustand store | Live queries, plus the URL | They also update other open tabs, which gives [NFR-009](requirements.md#nfr-009) without extra code. A second cache could disagree with the database |
| ADR-004: Consistency figures | Calculate when shown; store running totals | Calculate when shown | Measured fast enough (see Capacity). Stored totals would have to be repaired after every past-day edit |
| ADR-005: Dates | Timestamps; calendar-date strings | Calendar-date strings | An entry cannot move to another day when the time zone or clock changes ([NFR-010](requirements.md#nfr-010)). Arithmetic is about 40 lines, so no date library |
| ADR-006: Validation | Separate form and import checks; one set of schemas | One set of Zod schemas | Import cannot accept what the form would refuse |
| ADR-007: Charts | Recharts for everything; own SVG for everything; a mix | Recharts for the trend, own grid for the heatmap | Recharts has no calendar heatmap. It loads only with the consistency screens |
| ADR-008: App updates | Update silently; ask the user | Ask with a "New version, reload" message | A silent reload could discard a half-filled form |
| ADR-009: Lint and format | ESLint with typescript-eslint; Biome | Biome | typescript-eslint 8.79 supports TypeScript only below 6.1, and we use 7. Biome covers hooks, accessibility and import rules in one tool |
| ADR-010: Hosting | Cloudflare Pages; GitHub Pages; run locally only | Cloudflare Pages | Install and offline need HTTPS (or localhost). Browser data belongs to the site's address: on GitHub Pages every project of one account shares an address, and so its storage. Cloudflare gives the app its own |

**Revisit ADR-004** if the reference data set grows past 50 activities, or the consistency view passes
800 ms in the performance test.

## Capacity

Measured on 2026-12-30 with a throwaway test: Dexie 4.4 and Zod 4.6 in Chrome 159 at 4× CPU slowdown,
91,300 entries, on the owner's Mac. The ranges cover five read runs and two import runs. They leave out
React rendering, and the slowdown does not affect the disk, so the performance tests repeat them in the
real app.

| Screen / action | Pattern | Max size in this feature | Measured | Bar | Headroom | Action |
|---|---|---|---|---|---|---|
| Today | Read one day and its week by date index | 50 activities × 7 days | 10–15 ms | 2 s to open | Over 90% | Reuse |
| Check-in | One small write, then live query | 1 entry | 4–49 ms | 100 ms | About 50% before rendering | Reuse |
| Consistency, all activities | Read 53 weeks by date index, calculate | 18,550 entries | 440–580 ms | 1 s | 42–56% before rendering | Reuse, guarded by a performance test |
| Consistency, one activity | Read that activity's whole history | 1,826 entries | 46–54 ms | 1 s | Over 90% | Reuse |
| Export | Read everything, write JSON | 91,300 entries | 2.0–2.5 s | 5 s | 50–60% | Reuse; show progress state |
| Import | Check, then one transaction | 91,300 entries, 10 MB | 3.4 s | 15 s | 77% | Reuse; show progress state |

**Design limit found:** calculating streaks for all 50 activities needs the full history, about 2.2 s. So
streaks appear on each activity's own page, and the overall view shows rates, heatmap and trend. The Today
screen shows no streak numbers. [FR-020](requirements.md#fr-020) asks for streaks per activity, so it is met.

There is no existing code, so no shared surface is affected.

## Dependencies

- **Dexie, dexie-react-hooks** — IndexedDB access, transactions, live queries across tabs
- **Zod** — one definition of valid data for forms and import
- **React Hook Form** — activity and category forms
- **TanStack Router** — routes with typed URL state
- **Recharts** — trend chart
- **vite-plugin-pwa** — service worker and app manifest

## Risks

| Risk | Response |
|---|---|
| The browser clears storage | Ask for protected storage after the first activity is created; show the status and last export date ([FR-030](requirements.md#fr-030)) |
| Changing the site address leaves data behind | Settle the hosting address before real use; otherwise move by export and import |
| A future version changes the data shape | Dexie versions upgrade the database; `formatVersion` lets newer apps read old backups |
| Midnight passes while the app is open | `use-today` updates the date; an explicitly selected date stays selected |
