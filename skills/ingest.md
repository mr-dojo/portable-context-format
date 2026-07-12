---
name: ingest
description: Compile a raw source into a wiki source note and integrate it into existing pages.
---

# Skill: Ingest

## Trigger

A new file sits in `files/raw/` (or `files/published/`) that has not yet
been compiled into `wiki/`, or the human asks to process it.

## Inputs

- The source file in `files/`.
- The existing `wiki/` pages it might touch.

## Steps

1. Read `wiki/index.md` and search `wiki/` for anything already related to
   this source.
2. Read the source in full.
3. Write a short source note in `wiki/sources/`: what it is, why it matters,
   what it claims, and what is uncertain or disputed in it.
4. Check whether an existing page in `wiki/concepts/`, `wiki/entities/`, or
   `wiki/questions/` should absorb this. Strengthen an existing page before
   creating a new one.
5. Create a new page only when the material does not fit anywhere existing
   and is likely to come up again.
6. Cite the source file's path in every page you touch. When more than one
   lifecycle version of a source exists, cite the highest one available
   (published over draft over raw), and record which version you ingested
   in the source note's provenance.
7. Update `wiki/index.md` if you added or meaningfully changed a page.

When a cited file is later promoted, `skills/promote.md` repairs the
citation path as part of the move, and `skills/review.md` flags any
content drift between the cited version and the note.

## Output

A source note in `wiki/sources/`, plus updates to whatever existing pages
the source strengthens.

## Verification

Every claim in the new or updated pages traces back to the source file.
Nothing in `files/raw/` was edited.

## Writeback

Append one `ingest` entry to `log.md` listing the source and the pages
changed.
