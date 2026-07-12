---
name: weekly-review
description: Dormant weekly cadence that runs the review skill and proposes cleanup.
---

# Schedule: Weekly Review

**Status:** dormant until the human activates it.

## What It Runs

`skills/review.md`, once per run, over the full `wiki/` layer.

## What It Must Not Do

- Must not apply any merge, prune, or fix found during review. Propose it
  in `state.md` under Pending Review instead.
- Must not move or delete anything in `files/`.
- Must not run at all while `Status` above reads dormant.

## When Activated

Record in `log.md` when it ran, what it reviewed, what it proposed, and
what the human decided on the prior run's proposals.
