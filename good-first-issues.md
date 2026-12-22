# Good first issues

Seeded issues for new contributors. File each one on GitHub with
the `good first issue` and `help wanted` labels.

## 1. Add a second-file diff mode

Title: Add a diff mode comparing two detailed report exports

Description: Add a `--diff OLD.csv` flag that compares
two Toggl detailed report exports and reports entries
added, entries removed, and entries whose duration,
project or billable flag changed between exports. A
manager who exports the same period twice, before and
after the team fixes their timesheets, then answers
"what moved and by how much" without a spreadsheet join.
Entries have no stable id in the export, so match on user,
start, project and description. The normal audit of the
new file still runs.

Difficulty: Medium

Acceptance criteria: diffing the messy sample against
the clean file lists added and removed entries; an entry
whose duration changed is reported with old and new
values; JSON gains a `diff` block; running without
`--diff` is byte-identical to today; tests cover added,
removed, changed and unchanged.

## 2. Break hours down by tag

Title: Report per-tag entries, hours and billable share

Description: The summary breaks hours down by user,
project and client, and warns when an entry has no tags,
but it never shows the tag table itself, so a tag like
"rework" quietly eating a fifth of the week hides behind
healthy project totals. Report per tag: entries, hours,
billable share and amount, in the text and JSON reports,
ranked by hours descending so the biggest tag prints
first. An entry with two tags counts toward both, and
the report says so.

Difficulty: Easy

Acceptance criteria: a fixture with two tags on one
entry reports the exact per-tag numbers; the three
bundled examples report their tables with numbers
matching a hand sum; JSON gains a `per_tag` block; tests
cover the two-tag fixture and an export with no tags
column.

## 3. Flag work on public holidays

Title: Accept a holiday calendar and flag entries on holidays

Description: Weekend work is flagged, but a Tuesday that
was a public holiday looks like any other weekday, so
holiday hours slip into payroll at the normal rate. Add
a `--holidays FILE` flag reading one ISO date per line
(with an optional name after a comma) and warn on entries
starting on a listed date, naming the holiday when the
file gives one. A missing or unreadable holidays file is
a usage error with exit 2, never a silent skip.

Difficulty: Easy

Acceptance criteria: an entry on a listed date warns
with the holiday name; entries on other dates do not;
running without `--holidays` is byte-identical to today;
a bad date line exits 2 and names the line; tests cover
named and unnamed holidays and the bad file case.

## 4. Check a billing rounding policy

Title: Add a --round-to check for billable durations

Description: Many agencies bill in 6 or 15 minute
increments, so a billable entry of 7 minutes either
under-bills or gets rounded by hand later, inconsistently.
Add a `--round-to MINUTES` flag that warns on billable
entries whose duration is not a whole multiple of the
increment, and reports what the rounded-up duration and
amount would be at the entry rate. Non-billable entries
are never flagged, and the check is off unless the flag
is given.

Difficulty: Medium

Acceptance criteria: with `--round-to 15` a 7 minute
billable entry warns and shows 15 minutes and the
rounded amount; a 30 minute entry does not warn; a
non-billable 7 minute entry does not warn; running
without the flag is byte-identical to today; tests cover
both increments and the amount maths.
