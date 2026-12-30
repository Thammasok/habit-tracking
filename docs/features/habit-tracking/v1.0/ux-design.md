---
version: 1.0
status: approved
date: 2026-12-30
requires: design.md
---

# UX/UI Design: Habit Tracking

Nothing is built yet and the owner named no visual reference, so the source of truth is the standard
shadcn/ui look (Radix base) with the theme tokens below.

## Screens in Scope

- **Today** — `/` — see what is expected on a date and check in
- **Consistency** — `/consistency` — rates, heatmap and trend for all activities
- **Activities** — `/activities` — list, create, open, archived ones
- **Activity detail** — `/activities/$activityId` — streaks, rates, heatmap, trend and actions for one
- **Activity form** — dialog over Today, Activities or Activity detail — create and edit
- **Settings** — `/settings` — categories, export, import, storage status
- **App frame** — navigation, update message, not found and error states

## Lo-fi Wireframes

### App frame

```
Desktop (from 768 px)                         Phone
+-----------+-----------------------------+   +---------------------------+
| Habits    |                             |   |  page heading             |
|           |  page heading      [action] |   |                           |
| > Today   |                             |   |  page content             |
|   Consist.|  page content               |   |                           |
|   Activit.|  (max width 960 px)         |   +---------------------------+
|   Settings|                             |   | Today Consist. Activ. Set.|
+-----------+-----------------------------+   +---------------------------+
```

- **Layout notes** — side navigation on wide screens, bottom bar on phones. Each item has an icon and a label.
- **Update message** — a toast that stays: "A new version is ready" with [Reload] and [Later].
- **Not found** — "This page doesn't exist" or "This activity doesn't exist", with a link to Today or Activities.
- **Unexpected error** — "Something went wrong. Your saved data is not affected." with [Reload].

### Today screen

```
+--------------------------------------------------------+
| Today                                 [+ New activity] |
| Wednesday, 30 December 2026                            |
|                                                        |
| [<]  Mon  Tue [Wed] Thu  Fri  Sat  Sun  [>]  [date...] |
|       28   29   30   31    1    2    3                 |
|                      (later days disabled)             |
| Category [ All            v ]          2 of 4 done     |
|                                                        |
| DUE                                                    |
| +----------------------------------------------------+ |
| | [x]  Stretch                          * Fitness    | |
| +----------------------------------------------------+ |
| | Drink water                           * Health     | |
| | ##########------  5 of 8 glasses      [-] [ 5] [+] | |
| +----------------------------------------------------+ |
| | Read                                  * Learning   | |
| | ----------------  0 of 30 min         [-] [ 0] [+] | |
| +----------------------------------------------------+ |
|                                                        |
| THIS WEEK                                              |
| +----------------------------------------------------+ |
| | [ ]  Run            2 of 3 this week  * Fitness    | |
| +----------------------------------------------------+ |
|                                                        |
| > Not due (3)                                          |
+--------------------------------------------------------+
```

- **Layout notes** — three groups: due on this date, weekly activities, and "Not due", which starts closed.
  An empty group is not shown. Activities keep the order they were created in, so rows never jump on check-in.
- **User flow** — tap to check in; the row changes when the save has finished. No save button.
- **Annotations**
  - The whole row of a done / not done activity is the tap area. Tapping again undoes it.
  - [-] and [+] change a count by 1 and a duration by 5 minutes. The number is a field for typing an exact
    amount; Enter or leaving the field saves, Escape restores.
  - A completed count or duration row shows a check icon and "Done", as well as a full bar.
  - "2 of 4 done" counts the Due group only, for the chosen category.
  - The week strip moves by week; the date field jumps to any past date.

Past date:

```
| Tuesday, 15 December 2026          [Back to today]     |
```

The heading becomes the date, so it is always clear which day is being edited.

Other states:

```
First use                          Nothing due                    Nothing in this category
+----------------------------+     +-------------------------+    +---------------------------+
| (icon)                     |     | Nothing due today       |    | No activities in Mind     |
| Start your first habit     |     | You can still record    |    | [Show all categories]     |
| Track it by day or week    |     | something under Not due |    +---------------------------+
| and watch it add up.       |     +-------------------------+
| [+ New activity]           |
| Have a backup? Import it   |     Save failed (toast)
+----------------------------+     "Couldn't save "Drink water". Nothing was changed. [Try again]"
```

### Activity form

```
+--------------------------------------------+
| New activity                           [x] |
| Name                                       |
| [ Drink water                            ] |
| Category                                   |
| [ * Health                             v ] |
| How do you measure it?                     |
| ( ) Done / not done  (o) Count  ( ) Time   |
| Daily target         Unit                  |
| [ 8     ]            [ glasses           ] |
| How often?                                 |
| (o) Every day  ( ) Chosen days             |
| ( ) Times a week                           |
|     chosen days: [M][T][W][T][F][S][S]     |
|     times a week: [ 3 v ]                  |
|                       [Cancel]  [Create]   |
+--------------------------------------------+
```

- **Layout notes** — a full-height sheet from the bottom on phones. Only the fields the choices need are shown.
- **User flow** — create closes the form and shows "Activity created". An invalid field shows its message
  below it, and focus moves to the first one.
- **Annotations**
  - Messages: "Enter a name", "Enter a whole number from 1 to 9,999", "Enter 1 to 1,440 minutes", "Enter a
    unit, such as glasses", "Choose at least one day". Choosing all seven days is saved as "Every day".
  - When editing an activity with entries, the measurement choice is disabled: "Can't be changed after the
    first entry."
  - When editing target or schedule: "Applies from Monday, 28 December. Earlier weeks stay as they were."
  - Closing a changed form asks "Discard your changes?"

### Consistency screen

```
+--------------------------------------------------------+
| Consistency                                            |
| +----------------+ +----------------+ +--------------+ |
| | Last 7 days    | | Last 30 days   | | Last 90 days | |
| | 86%            | | 78%            | | 71%          | |
| | 24 of 28       | | 94 of 120      | | 256 of 360   | |
| +----------------+ +----------------+ +--------------+ |
|                                                        |
| Last 53 weeks                                          |
|      Jan  Feb  Mar  ...                      Nov  Dec  |
| Mon  . o # # O # . # ...                               |
| Wed  # # O # # . # # ...                               |
| Fri  ...                                               |
| Tue, 15 Dec: 3 of 4 activities completed  [Open day]   |
| Key: [ ] not expected [.] missed [o] [O] [#] complete  |
|                                                        |
| Weekly completion, last 12 weeks        [Chart][Table] |
| 100% |              __                                 |
|  50% |   __ /\__ __/  \__                              |
|   0% +-------------------------                        |
|                                                        |
| By activity, last 30 days                              |
| Drink water    * Health      ########--   82%       >  |
| Run            * Fitness     ######----   61%       >  |
+--------------------------------------------------------+
```

- **Layout notes** — the headline numbers first, then the year, the trend, and the list of activities.
- **User flow** — an activity row opens its detail page. [Open day] opens Today on that date.
- **Annotations** — the line under the heatmap shows the hovered, focused or tapped day. It starts on today.
- **Empty** — with no activities: "Nothing to show yet" and [+ New activity]. With activities but nothing
  expected yet, rates show "—" with "Not enough days yet".
- **Loading** — placeholders the size of the final content.

### Activity detail

```
+--------------------------------------------------------+
| < Activities                                           |
| Drink water                          [Edit]  [More v]  |
| * Health   8 glasses   Every day                       |
| +--------------------+ +-----------------------------+ |
| | Current streak     | | Longest streak              | |
| | 12 days            | | 31 days                     | |
| +--------------------+ +-----------------------------+ |
| | 7 days 100% | 30 days 82% | 90 days 74%            | |
| +----------------------------------------------------+ |
| Last 53 weeks            (as on Consistency)           |
| Weekly completion        (as on Consistency)           |
| Weekly total, glasses    (columns; not for done/not)   |
+--------------------------------------------------------+

More: Archive (or Restore) / Delete...

+----------------------------------------------+
| Delete "Drink water"?                        |
| This also deletes its 214 entries. It can't  |
| be undone. To keep the history, archive it.  |
|                 [Cancel]  [Delete activity]  |
+----------------------------------------------+
```

- **Annotations** — weekly activities show streaks in weeks. An archived activity shows an "Archived" badge
  and a message with [Restore]. Archiving needs no confirmation; its toast offers [Undo].

### Activities screen

```
+--------------------------------------------------------+
| Activities                            [+ New activity] |
| Category [ All v ]            [ Active 4 | Archived 1 ]|
| Drink water   * Health     8 glasses   Every day    >  |
| Run           * Fitness    Done / not  3 a week     >  |
| Read          * Learning   30 min      Mon Wed Fri  >  |
+--------------------------------------------------------+
```

- **Empty** — "No activities yet" with [+ New activity]; for archived, "Nothing archived".

### Settings

```
+--------------------------------------------------------+
| Settings                                               |
| Categories                            [+ New category] |
|  * Health      2 activities                 [Edit][Del]|
|  * Fitness     1 activity                   [Edit][Del]|
|  * Uncategorized   built in                            |
|                                                        |
| Backup                                                 |
|  Last export: 12 December 2026        [Export to JSON] |
|  Restore from a backup file           [Import...]      |
|                                                        |
| Storage                                                |
|  (ok) Protected from automatic clearing                |
|  Your data is kept only in this browser on this device.|
+--------------------------------------------------------+

Import preview                               Import refused
+---------------------------------------+    +------------------------------------+
| Replace all data?                     |    | This file can't be imported        |
|             Now        In the file    |    | It was made by a newer version of  |
| Activities  4          6              |    | the app.                           |
| Categories  7          8              |    | Your current data hasn't changed.  |
| Entries     512        1,204          |    |    [Close]  [Choose another file]  |
| Exported    -          12 Dec 2026    |    +------------------------------------+
| Everything in the app now will be     |
| replaced. This can't be undone.       |
| [Export current data first]           |
|           [Cancel]  [Replace all]     |
+---------------------------------------+
```

- **User flow** — choose a file → "Checking the file…" → preview or refusal → "Importing…" (can't be closed)
  → toast "Backup restored" and the Today screen.
- **Annotations**
  - Not protected: a warning icon with "The browser may clear this data. Install the app and export
    regularly." Safari also gets "Add this app to your home screen".
  - Never exported: "Last export: never".
  - Category editor is a small dialog: name and eight named colours. Name taken: "You already have a
    category called Health."
  - Deleting a used category: "2 activities will move to Uncategorized." An unused one: "Delete Mind?"

## Hi-fi Component Specs

### Theme tokens

Light or dark follows the device setting. There is no switch in the app.

| Token | Light | Dark | Used for |
|---|---|---|---|
| `--background` | `#f9f9f9` | `#0b0b0b` | Page |
| `--card`, `--popover` | `#ffffff` | `#191919` | Cards, dialogs, chart surface |
| `--foreground` | `#191919` | `#efefef` | Text |
| `--muted-foreground` | `#666666` | `#9c9c9c` | Secondary text, axis labels |
| `--primary` / `--primary-foreground` | `#1b64be` / `#ffffff` | `#6aabf1` / `#0b0b0b` | Main buttons, selection, progress |
| `--destructive` / text on it | `#c22f30` / `#ffffff` | `#f28b8b` / `#0b0b0b` | Delete, replace, errors |
| `--border` | `#e7e7e7` | `#303030` | Decorative lines |
| `--input` | `#858585` | `#757575` | Borders of fields, checkboxes, toggles |
| `--ring` | `#257de0` | `#6aabf1` | Focus outline |
| `--heat-0` | `#e7e7e7` | `#383838` | Missed day |
| `--heat-1` | `#84b9f3` | `#1757ac` | 1–49% |
| `--heat-2` | `#257de0` | `#338ced` | 50–99% |
| `--heat-3` | `#0f4a96` | `#b6d5f8` | 100% |
| `--trend` | `#257de0` | `#338ced` | Trend line and columns |

Category colours, always shown as a dot beside the category's name, never alone:

| Token | Light | Dark | | Token | Light | Dark |
|---|---|---|---|---|---|---|
| `--cat-blue` | `#257de0` | `#338ced` | | `--cat-magenta` | `#ee7fac` | `#e24d8b` |
| `--cat-orange` | `#f47230` | `#e76624` | | `--cat-green` | `#008a17` | `#0aac23` |
| `--cat-aqua` | `#00b894` | `#00a888` | | `--cat-violet` | `#6a4ce2` | `#9887ef` |
| `--cat-yellow` | `#f2a600` | `#d28e05` | | `--cat-red` | `#ec4647` | `#eb6263` |

"Uncategorized" uses `--muted-foreground`. Starter set: Health green, Fitness orange, Learning blue, Work
violet, Mind aqua, Home yellow. Text uses the system font. Spacing, radius and type sizes are the
shadcn/ui defaults.

### Shared layout

- **Wrapper** — `mx-auto w-full max-w-[960px] px-4 py-6 md:px-8`, page heading `text-2xl font-semibold`
- **Responsive** — up to 767 px: bottom bar (`fixed inset-x-0 bottom-0`, with safe-area padding), content gets
  matching bottom padding. From 768 px: side navigation, 208 px wide. From 1,024 px: tiles in rows of three.
- **Touch size** — every control is at least 44 × 44 px on phones; heatmap days are the exception (see below).

### Components by screen

| Element | shadcn/ui Component | Variant / Size | Tailwind Classes | States |
|---|---|---|---|---|
| Navigation item | TanStack `Link` styled with `buttonVariants` | `ghost` | `justify-start gap-3`; phone: `flex-col text-xs` | current: `bg-accent font-medium` and `aria-current="page"` |
| Main action | `Button` | `default` | | default, hover, focus, disabled, loading with `Spinner` |
| Week strip day | `Button` | `ghost`, selected `default` | `h-14 flex-1 flex-col` | today: underlined number; future: disabled |
| Jump to date | `Input type="date"` with `max` = today | | `w-40` | default, focus, invalid date is ignored |
| Category filter | `NativeSelect` | | `w-48` | default, focus |
| Activity row | `Item` | `outline` | `bg-card min-h-14` | default, completed, saving failed |
| Done / not done | `Checkbox` in a `Label` filling the row | | `size-6` | unchecked, checked, focus |
| Amount | `ButtonGroup` with two `Button` and an `Input` | `outline`, `icon` | input `w-16 text-center tabular-nums` | [-] disabled at 0, [+] at the maximum, error below |
| Progress | `Progress` | | `h-2` | partial, full with check icon and "Done" |
| Not due group | `Collapsible` | | | closed, open |
| Category label | `Badge` with a dot | `outline` | dot `size-2 rounded-full` | |
| Empty state | `Empty` | | | |
| Form window | `Dialog`; `Sheet side="bottom"` below 768 px | | `sm:max-w-md` | saving: buttons disabled |
| Form fields | `Field`, `Input`, `NativeSelect` | | | default, focus, disabled, error with `FieldError` |
| Measurement, frequency | `RadioGroup` | | `grid gap-2` | default, checked, disabled |
| Weekdays | `ToggleGroup type="multiple"` | `outline` | `grid grid-cols-7` | off, on, focus, error |
| Active / archived | `Tabs` | | | |
| Number tile | `Card` | | value `text-3xl font-semibold` | value, "—", `Skeleton` |
| Trend | `ChartContainer` with Recharts line or columns | | `h-56 w-full` | hover and focus tooltip, `Skeleton` |
| Chart / table switch | `Tabs` and `Table` | | | |
| More menu | `DropdownMenu` | | | |
| Confirm delete, replace, discard | `AlertDialog` | action `destructive` | | working: buttons disabled |
| Colour choice | `RadioGroup` | | `grid grid-cols-4` with colour names | checked shows a check icon |
| Storage status, archived notice | `Alert` | | | protected, not protected |
| Messages | `Sonner` | | | success 4 s; errors and update stay until closed |

### Hand-written components

| Component | Why no installed one fits |
|---|---|
| `Heatmap` | shadcn/ui and Recharts have no calendar heatmap |
| `WeekStrip` | Made of `Button`s. The kit's `Calendar` shows a month and would add a date library, against ADR-005 |

**Heatmap details**

- 53 columns by 7 rows, days 11 px (14 px on phones), 2 px gaps, 2 px corners. Below 960 px it scrolls
  sideways inside its card and opens at the newest week; the page itself never scrolls sideways.
- Five day states, distinct without colour: *not expected* is an outline only; *missed* is grey with a small
  centre dot; the three completion levels are clearly different in lightness. Future days are blank.
- Days are smaller than 44 px because a year cannot fit otherwise. A tap picks the nearest day, and every day
  is also reachable by keyboard and through the Today screen's date field.

**Trend details**

- One series, so no legend. 2 px line, 0–100% axis, hairline grid, tooltip with the week's dates and value. A
  week with nothing expected is a gap, not zero. The current week is labelled "This week, so far".
- Weekly totals are a separate column chart. The two measures never share one chart.

### Accessibility

- **Contrast** — all text pairs were calculated: lowest is 5.33:1 in light mode (destructive on page) and
  6.40:1 in dark (secondary text on card), against the required 4.5:1. Field borders are at least 3.5:1 and the
  focus outline 3.9:1, against 3:1. The lightest heatmap shade (2.06:1) and four category colours are below
  3:1, so their meaning is always also given in text.
- **ARIA roles** — navigation is a `nav` with a label. The heatmap is a `grid` whose days are named, for
  example "Tuesday 15 December, 5 of 8 glasses, 63%". Amount buttons are named "Add 1 glass to Drink water".
  Progress has a text value. Toasts are announced; errors are linked to their field.
- **Keyboard navigation** — a "Skip to content" link comes first. On a page change, focus moves to the
  heading. The heatmap is one tab stop: arrow keys move by day and week, Home and End to the first and last
  week, Enter opens the day. Dialogs keep focus inside, close with Escape and return focus.
- **Motion** — transitions are off when the device asks for reduced motion.

## Design Review

### Heuristics (Nielsen)

Severity: 1 cosmetic, 2 minor, 3 major, 4 critical.

| # | Heuristic | Issues Found | Score (1–4) | Resolution |
|---|---|---|---|---|
| 1 | Visibility of status | On a past date it is easy to think you are editing today | 3 | Resolved: heading becomes the date, with [Back to today] |
| 2 | Match with the real world | "Measurement type" is technical | 2 | Resolved: "How do you measure it?" |
| 3 | User control | Accidental check-in or archive | 2 | Resolved: tap again to undo; archive toast has [Undo] |
| 4 | Consistency | None | — | |
| 5 | Error prevention | Import could wipe data by mistake | 4 | Resolved: comparison, warning and [Export current data first] |
| 6 | Recognition over recall | Heatmap shades need explaining | 2 | Resolved: key and a text line for the selected day |
| 7 | Efficiency | Reaching 30 minutes by single steps is slow | 2 | Resolved: steps of 5, and typing |
| 8 | Minimal design | Not due activities crowd the Today screen | 2 | Resolved: closed group with a count |
| 9 | Error recovery | A failed save could go unnoticed | 3 | Resolved: message stays, names the activity, offers [Try again] |
| 10 | Help | Users may not know data is on this device only | 3 | Resolved: Storage section and warning in Settings |

### Accessibility Audit

- **WCAG AA** — passes on paper: contrast calculated, no meaning by colour alone. Checked again on the built
  app with axe.
- **Keyboard flow** — every action above has a keyboard path. To be confirmed on the built app.

No critical or major issue is open.
