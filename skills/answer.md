---
name: answer
description: Answer a question from this kit, with citations and uncertainty labels.
---

# Skill: Answer

## Trigger

The human asks a question this kit might have context for.

## Inputs

- The question.
- `wiki/index.md` and whatever `wiki/` and `files/` pages are relevant.

## Steps

1. Read `wiki/index.md` first, not general knowledge or memory.
2. Search `wiki/sources/`, `wiki/concepts/`, `wiki/entities/`, and
   `wiki/questions/` for anything relevant.
3. Read the source material in `files/` behind any page you plan to cite.
4. Answer the question, citing the specific wiki page or file each claim
   comes from.
5. Label anything not fully settled: `hypothesis`, `open question`,
   `contradiction`, or `source-reported`.
6. Say plainly when the kit has nothing relevant. Do not pad a thin answer
   to sound complete.
7. If the answer is durable and likely to be asked again, offer to save it
   to `wiki/questions/`. Only write it if the human wants it kept.

## Output

An answer with citations and uncertainty labels, delivered to the human.
Optionally, a new page in `wiki/questions/`.

## Verification

Every substantive claim has a citation or an uncertainty label. Nothing is
presented as settled fact without a source.

## Writeback

Only if the human asked to preserve the answer: write it to
`wiki/questions/`, update `wiki/index.md`, and append one `answer` entry to
`log.md`.
