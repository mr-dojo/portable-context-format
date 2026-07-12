---
name: daily-ingest
description: Dormant daily cadence that runs the ingest skill over new files/raw items.
---

# Schedule: Daily Ingest

**Status:** dormant until the human activates it.

## What It Runs

`skills/ingest.md`, once per run, over any file in `files/raw/` that has not
yet been compiled into `wiki/`.

## What It Must Not Do

- Must not move files between `files/` lifecycle folders. That is
  `skills/promote.md`, and only on explicit human instruction.
- Must not create a page in `wiki/` for material already covered by an
  existing page; strengthen the existing page instead.
- Must not run at all while `Status` above reads dormant.

## When Activated

Record in `log.md` when it ran, what it processed, what it skipped, and
what needs review.
