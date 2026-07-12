---
name: learn
description: Take in new material, preserve what needs preserving, and compile what it teaches into the wiki.
---

# Learn

## Trigger

The human says "learn this", "save this", or hands over anything worth
keeping: a note, transcript, document, or file. Also run when a file in
`files/raw/` has not yet been compiled into `wiki/`.

## Inputs

- The material, or a path to it.
- The Charter in `state.md`, for scope. If the Charter is still empty,
  proceed with the obviously safe action and suggest `skills/bootstrap.md`.

## Steps

1. Decide what there is to learn. A small correction to existing knowledge
   updates the wiki directly. Substantive new material gets preserved
   first, then compiled.
2. Check for duplicates. If the source is already in `files/raw/` or
   already compiled in `wiki/`, skip it and say so.
3. Preserve. File new material into `files/raw/` verbatim, one file per
   source, with provenance frontmatter (`title`, `origin`, `captured`).
   Never edit or delete an existing raw file.
4. Compile. Write or update a note in `wiki/sources/`: what the source
   says, what it changes, what it leaves open. Cite the highest lifecycle
   version available (published over draft over raw) and record which
   version you learned from.
5. Integrate. Strengthen existing `wiki/` concept, entity, and question
   pages before creating new ones. Create a new page only when the topic
   is likely to recur.
6. Label anything unsettled: `hypothesis`, `open question`,
   `contradiction`, `source-reported`.

## Output

New raw file(s) when material was preserved, and the wiki pages that
changed.

## Verification

Raw files are verbatim with provenance. Every substantive wiki claim
points at a source. Nothing already in `files/` was edited, moved, or
deleted.

## Writeback

Update `wiki/index.md` when pages were added or renamed. Append one
`learn` entry to `log.md`: what was learned, files changed, why it
matters.
