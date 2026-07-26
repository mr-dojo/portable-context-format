---
name: daily-learn
description: Dormant daily cadence that runs the learn skill over new files/raw items.
---

# Schedule: Daily Learn

**Status:** dormant until the human activates it.

## What It Runs

`skills/learn.md`, once per run, over any file in `files/raw/` that has not
yet been compiled into `wiki/`.

## What It Must Not Do

- Must not move files between `files/` lifecycle folders. Lifecycle moves
  happen only on explicit human instruction (see `AGENTS.md`).
- Must not create a page in `wiki/` for material already covered by an
  existing page; strengthen the existing page instead.
- Must not run at all while `Status` above reads dormant.

## When Activated

Record in `log.md` when it ran, what it processed, what it skipped, and
what needs review.
