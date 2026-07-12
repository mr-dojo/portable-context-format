---
name: capture
description: File a new source into files/raw verbatim, with provenance.
---

# Skill: Capture

## Trigger

The human hands over something to save: a note, transcript, pasted text,
document, or file, and wants it kept as-is.

## Inputs

- The material to capture.
- Whatever is known about its origin: date, source, author, or context.

## Steps

1. Read `state.md` to check the material is in scope. If it clearly is not,
   say so and ask before filing it. If the Charter is still empty, proceed
   with the obviously safe action and suggest running `skills/bootstrap.md`.
2. Check the material for secrets or credentials. If found, flag it and ask
   the human how to proceed instead of filing it as-is.
3. Write the material into `files/raw/` as a new file. Preserve it verbatim:
   do not summarize, edit, or clean it up.
4. Add YAML frontmatter with whatever provenance is known: `captured`,
   `source`, `date`, and any other relevant field. Leave a field out rather
   than guess it.
5. Do not edit or overwrite any existing file in `files/raw/`.

## Output

One new file in `files/raw/`, with provenance frontmatter and the original
content preserved below it.

## Verification

The body matches the original material exactly. The frontmatter states only
what is actually known, nothing invented.

## Writeback

Append one `capture` entry to `log.md`. Do not touch `wiki/` here; that is
`skills/ingest.md`'s job.
