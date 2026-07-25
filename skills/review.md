---
name: review
description: Hostile review of this kit; enumerate problems without fixing them.
---

# Skill: Review

## Trigger

The human asks for a review, or a scheduled review runs (see
`schedule/weekly-review.md`).

## Inputs

- The full `wiki/` layer, and `files/` as needed to check claims against
  sources.

## Steps

1. Read `AGENTS.md`, `state.md`, `wiki/index.md`, and the pages under
   review.
2. For each page, check: does every substantive claim cite a source? Is the
   citation still accurate? Is anything unlabeled that should carry an
   uncertainty label?
3. Check for stale material: claims that contradict a newer source, or
   pages untouched since a source they depend on was superseded or
   archived.
4. Check for broken links, especially into `files/` paths that may have
   moved.
5. List every issue found, with its location. Do not fix anything during
   this pass.
6. Rank the issues by how much each would mislead someone reading this kit
   today.

## Output

An issue list: unsupported claims, missing provenance, stale context,
broken links, ranked by severity.

## Verification

Every issue in the list points to a specific file and section. The list
contains findings only, no fixes.

## Writeback

Add the issue list to `state.md` under Pending Review. Append one `review`
entry to `log.md`. Do not edit `wiki/` pages to fix the issues found; that
is separate, human-directed work.
