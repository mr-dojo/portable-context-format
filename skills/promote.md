---
name: promote
description: Execute a human-decided move of a file between files/ lifecycle folders.
---

# Skill: Promote

## Trigger

The human explicitly instructs a specific file to move from one lifecycle
folder to another (for example, `draft/` to `published/`, or `published/`
to `archive/`).

## Inputs

- The file to move.
- The explicit instruction: which file, from where, to where.

## Steps

1. Confirm the instruction names a specific file and a specific
   destination. If it does not, ask; do not guess or infer permission from
   context.
2. Move the file (use `git mv` when the folder is a git repo, so history
   follows the file).
3. Search `wiki/` and `files/` for links pointing at the old path and
   update them to the new path.
4. Leave the file's own content untouched. Location is the status; do not
   add a status field inside the file.
5. Append a log entry recording the move.

## Output

The file at its new location, with inbound links repaired.

## Verification

No link in the kit still points at the old path. The file's content is
unchanged from before the move.

## Writeback

Append one `promote` entry to `log.md` with the source path, destination
path, and files whose links were repaired.

## Refusal

If no explicit human instruction named this file and this destination,
refuse and ask instead of moving it.
