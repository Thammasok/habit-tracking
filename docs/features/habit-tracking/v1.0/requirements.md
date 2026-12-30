---
version: 1.0
status: approved
date: 2026-12-30
---

# Requirements: Habit Tracking

A personal habit tracker that runs in the browser with no server and no account. The user defines
activities, checks them in day by day, sees how consistent they are, and owns the data: it stays on
the device and can be exported to, and restored from, a JSON file.

## Actors

- **User** — the one person using the app on their device. Has full access to all data in it. There
  are no accounts, roles or shared data.

## Definitions

These terms have one meaning throughout the plan.

| Term | Meaning |
|---|---|
| Activity | A habit the user tracks, with one category, one measurement type and one schedule |
| Measurement type | *Done / not done*, *count* (whole number with a unit, e.g. 8 glasses) or *duration* (whole minutes) |
| Daily target | The amount that completes one day of a count or duration activity |
| Entry | The value recorded for one activity on one calendar date; at most one per activity per date |
| Completed day | A date whose entry is "done", or whose amount is at or above the daily target |
| Day-based schedule | *Every day*, or *chosen weekdays* (1 to 6 of them) |
| Weekly schedule | *N times a week* (N from 1 to 6), on any days |
| Due date | A date a day-based schedule expects. A weekly schedule has no due dates, only a weekly number |
| Week | Monday to Sunday |
| Today | The current calendar date in the device's time zone |

## Use Cases

### UC-001

**Create an activity** — The user names an activity, picks its category, measurement type, target and
schedule, and it appears on the Today screen when it is due.

### UC-002

**Check in** — The user opens the app, sees what is expected today, and records each activity as done
or enters an amount.

### UC-003

**Correct the past** — The user opens an earlier date and adds, changes or clears an entry. All
consistency figures follow.

### UC-004

**See consistency** — The user views streaks, completion rate, heatmap and trend, for one activity or
for all of them together.

### UC-005

**Manage activities and categories** — The user edits, archives, restores or deletes an activity, and
adds, renames, recolours or deletes a category.

### UC-006

**Back up and restore** — The user exports everything to a JSON file and later imports it, on the same
or another device.

## Functional Requirements

### Activities

#### FR-001

The system SHALL create an activity when the user supplies a name (1 to 60 characters), a category, a
measurement type and a schedule. A count activity also needs a daily target from 1 to 9,999 and a unit
label (1 to 20 characters); a duration activity needs a daily target from 1 to 1,440 minutes.

#### FR-002

The system SHALL reject an invalid activity form, keep what the user typed, and show the reason next to
each invalid field.

#### FR-003

The system SHALL offer three schedules: every day, chosen weekdays, and N times a week.

#### FR-004

The system SHALL let the user edit an activity's name, category, unit label, daily target and schedule.
The measurement type SHALL be locked once the activity has an entry.

#### FR-005

A change of daily target or schedule SHALL apply from the Monday of the current week onward. Earlier
weeks SHALL keep being judged by the target and schedule they had, so editing a habit never rewrites
older results.

#### FR-006

The system SHALL let the user archive an activity and restore it later. An archived activity is hidden
from the Today screen, keeps its history, and expects nothing from the archive date until the day it is
restored: that gap neither breaks a streak nor lowers a rate.

#### FR-007

The system SHALL delete an activity and all its entries only after a confirmation that names the
activity and says how many entries will be lost.

### Categories

#### FR-008

On first use the system SHALL provide the categories Health, Fitness, Learning, Work, Mind and Home,
each with its own colour.

#### FR-009

The system SHALL let the user add, rename, recolour and delete categories. Names are 1 to 30 characters
and unique ignoring letter case. Colours come from a fixed palette.

#### FR-010

When a category in use is deleted, the system SHALL move its activities to a built-in "Uncategorized"
category, after telling the user how many will move. "Uncategorized" cannot be renamed or deleted.

### Tracking

#### FR-011

The Today screen SHALL list every active activity due on the selected date, plus every active weekly
activity with its progress for that week (for example "2 of 3 this week"). Activities that are not due
SHALL remain reachable from the same screen, so an extra day can be recorded.

#### FR-012

The system SHALL let the user filter the Today screen and the activity list by category.

#### FR-013

The system SHALL record a done / not done activity with one action, and undo it with the same action.

#### FR-014

The system SHALL let the user add to, or type, the amount for a count activity (0 to 9,999) or a duration
activity (0 to 1,440 minutes), and show progress against the daily target. An amount of 0 clears the entry.

#### FR-015

The system SHALL let the user select any past date and add, change or clear its entries. It SHALL NOT
accept an entry for a future date.

#### FR-016

An activity SHALL be measured from its start date, which is its creation date or the date of its earliest
entry, whichever is earlier. Dates before its first known target and schedule use that first one.

#### FR-017

The system SHALL save every change as it is made, with no save button for check-ins. If saving fails, it
SHALL show an error and SHALL NOT display the change as saved.

### Consistency

#### FR-018

For a day-based schedule, the current streak SHALL be the number of consecutive due dates completed, up
to today. Dates that are not due neither extend nor break it. Today does not break it while still
incomplete.

#### FR-019

For a weekly schedule, the streak SHALL count consecutive weeks with at least N completed days. The
current week does not break it while still unmet, and neither does a first week or an archive or restore
week that was only partly active.

#### FR-020

The system SHALL show the current and the longest streak per activity, labelled in days or weeks.
Switching between a day-based and a weekly schedule starts a new streak, and the longest streak shown is
the longest in the current unit.

#### FR-021

The system SHALL show a completion rate for the last 7, 30 and 90 days, ending today:

- Day-based: completed due dates ÷ due dates.
- Weekly: completed days ÷ (N × active days in the window ÷ 7), capped at 100%.
- Today counts only once it is completed.
- Dates before the start date and archived dates are left out. With nothing expected, the rate shows "—".

#### FR-022

The system SHALL show an overall completion rate for the same windows: the sum of completions ÷ the sum
of expected check-ins across all non-archived activities, with each activity's completions capped at what
it expected.

#### FR-023

The system SHALL show a calendar heatmap of the last 53 weeks. For one activity, the shade is the day's
amount as a share of the daily target. For all activities, it is completed activities ÷ (activities due
that day + weekly activities completed that day). A day with nothing expected looks different from a
missed day.

#### FR-024

Each heatmap day SHALL reveal its date and value on hover, keyboard focus or tap.

#### FR-025

The system SHALL show a trend chart of the last 12 weeks: weekly completion rate for all activities and
for each activity, and also the weekly total amount for a count or duration activity.

### Data ownership

#### FR-026

The system SHALL store all data on the user's device and keep it until the user deletes it.

#### FR-027

The system SHALL export all data (categories, activities with their target, schedule and archive history,
entries) to one JSON file carrying a format version and the export time, named
`habit-tracking-YYYY-MM-DD.json`.

#### FR-028

The system SHALL import a file it exported. It SHALL first check the whole file, then show what the file
contains and what will be replaced, and only after confirmation replace all current data.

#### FR-029

If the file is not valid JSON, fails validation, exceeds 50 MB or has an unsupported format version, the
system SHALL say why and leave current data unchanged. An import that fails part-way SHALL also leave
current data unchanged.

#### FR-030

The system SHALL ask the browser to protect its storage from automatic clearing, and SHALL show on the
data screen whether that was granted and when the user last exported.

## Non-Functional Requirements

Speed bars are measured on the production build in Chrome with 4× CPU slowdown, holding the **reference
data set**: 50 activities with 5 years of daily entries (about 91,000 entries). There is no performance
baseline yet; these bars are first targets, to be proven in the design phase.

### NFR-001

**Performance, check-in** — A check-in is visible on screen within 100 ms.

### NFR-002

**Performance, screens** — The Today screen is usable within 2 s of opening the installed app, and the
overall consistency view within 1 s of navigating to it.

### NFR-003

**Performance, backup** — Export completes within 5 s and import within 15 s.

### NFR-004

**Offline** — After the first successful visit, every feature works with no network connection.

### NFR-005

**Installable** — The app can be installed from Chrome on desktop and Android, and added to the home
screen from Safari on iOS.

### NFR-006

**Privacy** — The app sends no user data over the network: no analytics, no third-party requests.

### NFR-007

**Compatibility** — Works in the current and previous major versions of Chrome, Edge, Firefox and Safari,
at widths from 360 px to 1,440 px without horizontal page scrolling.

### NFR-008

**Accessibility** — Meets WCAG 2.1 AA. Everything works by keyboard, and no information is carried by
colour alone.

### NFR-009

**Data integrity** — Reloading or closing the app after a check-in is shown as saved never loses it. With
the app open in two tabs, a change in one appears in the other within 2 s.

### NFR-010

**Correct dates** — An entry stays on the calendar date it was recorded for, whatever later happens to the
time zone or daylight saving time.

### NFR-011

**Correctness** — The streak, rate and schedule rules (FR-005, FR-006, FR-016 and FR-018 to FR-023) are
covered by automated tests, with at least 95% branch coverage of the code that implements them.

## Constraints

- No backend, account or paid service.
- Interface text is in English. Names and labels the user types may be in any language, including Thai.
- Data belongs to one browser on one device; moving it means export and import.
- Safari may clear a website's data after 7 days of use without a visit to it. Adding the app to the home
  screen avoids this, which is why FR-028 and FR-030 are part of the first version.

## Out of Scope

- Sync between devices, accounts, sharing and social features
- Reminders and push notifications
- Merging an imported file into existing data, and importing from other apps
- Export to other formats, such as CSV
- Automatic or scheduled backups
- Notes or photos on an entry, timers, and skip or "excused" days
- More than one check-in goal per day, monthly schedules, and decimal amounts
- An interface in Thai or any other language
- App store distribution

## Decisions Taken With the Owner

| Topic | Decision |
|---|---|
| Platform | Installable web app, storage in the browser |
| Activity types | Both a category and a measurement type |
| Schedule | Every day, chosen weekdays, or N times a week |
| Consistency | Streaks, heatmap, completion rate and trend chart |
| Restore | JSON import that replaces all data (added to the original request) |
| Past days | Any past date can be edited |
| Categories | Editable starter set |
| Language | English only |

## Open Questions

None blocking.
