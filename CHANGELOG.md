# Changelog

## 1.0.0 - 2026-12-22

Initial release.

* Offline audit of one Toggl Track detailed report CSV,
  delimiter auto-detected from the header (comma, tab,
  semicolon or pipe). A start or duration column plus one
  of user, project or description is required; a file
  without them is rejected with exit 2. Header matching
  is case-insensitive and folds underscores, hyphens and
  parentheses to spaces, with aliases for member, client
  and project name, combined start and stop columns, and
  currency suffixed amount and rate headers. Absent
  optional columns switch their checks off.
* Money is Decimal end to end. Amounts and rates accept
  thousands commas, currency symbols and codes, trailing
  minus, accounting parentheses and the European decimal
  comma form. Durations accept HH:MM:SS and HH:MM with
  hours past 24, decimal hours, unit forms and plain
  numbers read by the header unit. Dates accept ISO 8601,
  US slash dates read month first, the European dot form
  and named-month forms; times accept 24 hour and AM/PM
  forms; timezone offsets are read and dropped.
* An end time with no end date, earlier than the start,
  is read as a night shift ending the next day. A start
  plus a stated duration implies the end, so overlap and
  work-hours checks run on exports with no end column.
* Errors: overlapping entries for one user (exact
  duplicates reported once, as duplicates), exact
  duplicate entries, forgotten timers over 24 hours,
  timers still running from before the audit date,
  stated duration disagreeing with start to end, billable
  amount not following from rate times duration, end
  before start, zero and negative durations, future
  entries, missing user, missing or invalid start,
  invalid end, invalid or negative duration, amount and
  rate, malformed rows.
* Warnings: single entries over 12 hours, entries under
  2 minutes, timers started on the audit date with no
  end yet, missing project, client, description, tags or
  email, invalid email, generic descriptions, weekend
  work, work outside 07:00 to 20:00, entries crossing
  midnight, billable entries with no rate or no amount,
  non-billable entries carrying an amount, unreadable
  billable values, rates far from the project median,
  daily totals over 12 hours, weekly totals over 45
  hours, days of 6 hours or more with no 30 minute
  break, streaks of 7 or more days with no day off,
  billable share under half once a user passes 20 hours,
  suspicious half hour rounding across 8 or more
  entries, one project under several clients, one user
  under several email addresses.
* Report: row, user, project and client counts, audit
  date and work-hours window, health score, total,
  billable and non-billable hours with billable share,
  amount total, date range, per-user, per-project and
  per-client tables ranked riskiest first, weekly totals
  per user and ISO week, findings by code, findings
  grouped by code. JSON money totals are exact two place
  strings.
* Flags: `--format text|json|csv`, `--json`, `--check`,
  `--strict`, `--fail-on error|warning|never`,
  `--max-entry-hours`, `--forgotten-hours`,
  `--min-entry-minutes`, `--work-start`, `--work-end`,
  `--allow-weekends`, `--daily-capacity`,
  `--weekly-capacity`, `--min-billable-share`,
  `--amount-tolerance`, `--duration-tolerance-minutes`,
  `--break-minutes`, `--as-of`, `--verbose`,
  `--max-examples`, `--out`. Exit codes 0 clean at the
  fail level, 1 findings at or above it, 2 file or usage
  error.
* Examples: `examples/clean.csv` (6 rows, health 100,
  exit 0), `examples/warnings-only.csv` (9 rows, 0
  errors, 11 warnings, health 76, exit 0 by default and
  1 with `--strict`), `examples/sample.csv` (40 data
  rows, one malformed, 39 rows, 16 errors, 30 warnings,
  health 44, exit 1), all run with `--as-of 2026-12-21`.
* Judgment calls: thresholds are strict, exactly at the
  limit is not flagged; a running timer started today is
  a warning and one started earlier is an error; daily
  and weekly totals count an entry on its start date;
  hours totals count every positive duration as recorded,
  including future and forgotten entries; an absent
  optional column switches its checks off.
* Zero dependencies, Python 3.9 or newer. 146 tests.
