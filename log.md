# Log

Append-only record of what happened in this kit. Not a transcript, a
recovery trail.

Entry format:

    ## [YYYY-MM-DD] event-type | Title

    - Source:
    - Files changed:
    - Notes:

Event types: `learn`, `review`, `move`, `maintenance`, `schema`.

## [2026-07-12] schema | Kit Created

- Source: Portable Context Format starter template
- Files changed: all files in this kit
- Notes: initial scaffold. Empty form, ready to copy and fill in.

## [2026-07-12] schema | Skills consolidated around learn

- Source: owner decision
- Files changed: `skills/learn.md` added; `skills/capture.md`,
  `skills/ingest.md`, `skills/answer.md`, `skills/promote.md` removed;
  `schedule/daily-learn.md` renamed from `daily-ingest.md`; `README.md`,
  `agents.md`, `index.md`, `wiki/index.md`, `log.md` updated
- Notes: capture and ingest merged into one learn skill. Answering needs
  no procedure; citation and uncertainty rules live in `agents.md`.
  Lifecycle moves stay a contract rule: explicit human instruction,
  repair links, log the move.

## [2026-07-12] schema | Kit Defined

- Source: bootstrap interview with the owner
- Files changed: (none published — see note)
- Notes: *Redacted from public history on 2026-08-16.* The original commit
  and this entry described the owner's personal AI-harness-research
  Charter in `state.md`. That content does not belong in a published
  template, so `state.md` stays blank in this repository; the real
  Charter lives in a private, non-public instance.

## [2026-07-25] schema | Canonicalize AGENTS.md

- Source: owner request
- Files changed: `agents.md` replaced by `AGENTS.md`; `README.md`,
  `index.md`, `skills/bootstrap.md`, `skills/review.md`, `wiki/index.md`,
  `log.md` updated
- Notes: replaced lowercase `agents.md` with uppercase `AGENTS.md` as the
  canonical agent contract for better compatibility with tools that
  auto-discover that filename.
