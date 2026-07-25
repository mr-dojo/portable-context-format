---
name: bootstrap
description: Orient a fresh copy of this kit and fill in state.md's Charter.
---

# Skill: Bootstrap

## Trigger

Run once, the first time this kit is used, or whenever the human asks to
re-define what the kit is for.

## Inputs

- The human, available to answer a few short questions.
- `state.md` in its current, likely empty, form.

## Steps

1. Read `AGENTS.md`, `state.md`, and `index.md`.
2. Ask the human, briefly, for each empty field in the Charter
   block: purpose, primary user, decision or workflow this improves, source
   types, excluded source types, cadence, review boundaries, stop
   conditions. Skip anything already filled in.
3. Write the answers into `state.md`, in the human's own words where
   possible.
4. Confirm the folder structure exists (`files/`, `wiki/`, `skills/`,
   `schedule/`) and note anything missing.
5. Tell the human what you now understand this kit is for, in two or three
   sentences, and ask them to correct anything wrong.

## Output

A filled-in Charter block in `state.md`, and a short confirmation summary
to the human.

## Verification

Every field in the Charter block has real content, not a placeholder. The
summary you gave the human matches what they confirmed.

## Writeback

Update `state.md` directly. Append one `schema` entry to `log.md` noting the
kit was defined.
