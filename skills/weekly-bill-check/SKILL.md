---
name: weekly-bill-check
description: Report what changed on the user's tracked bills and keyword alerts in Docket Room, with upcoming hearings on those bills. Use for "what's new on my bills", "weekly legislative update", "did anything move this week", or a Monday bill check.
---

# Weekly bill check

Tell the user what moved on the bills they follow, most important first.

## Steps

1. Call `whats_new`.
   - No time window named: call it with no arguments. It covers the time since the user last asked and moves that marker forward.
   - A window named ("this week", "since December 1"): pass `since` as an ISO date (90 days back at most) and `peek: true`, so the marker stays where it was.
2. If nothing is tracked and there are no keyword alerts, say so. Offer to find bills on a topic and track the ones the user picks. Do not track anything without a yes.
3. For up to three bills with the biggest changes, call `get_bill` with `detail: "concise"` if the change alone does not explain what the bill does.
4. Call `upcoming_hearings` with `tracked: true` and `days_ahead: 14`.

## What to write

Start with one sentence: the dates covered, how many bills changed, and the most important change.

Then, leaving out empty sections:

- **Moved**: passed a chamber, went to the governor or president, signed, vetoed, failed, or amended. One line each: linked bill number, state, plain-language subject, what happened.
- **New bills**: newly introduced tracked bills and keyword matches, grouped by topic. Say which alert matched.
- **Hearings coming up**: date, committee, bill.
- **Minor**: a count of the rest, such as cosponsor changes. Do not list them.

## Rules

- `detected_at` is when Docket Room recorded a change, not when the legislature acted. Do not present it as the action date.
- An excerpt starting "Related (doesn't use your term)" is a match by meaning. Label it as related.
- `more_changes` and `more_bills` mean the list was cut. Give the full count and say what is not shown.
- Report only what the tools returned. If nothing changed, say that in one line.
