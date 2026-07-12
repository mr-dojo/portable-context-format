# Portable Context Format

A folder of plain text files that any AI agent can read, understand, and act inside of.

## What This Is

This is a portable context: a standard folder shape for the facts, decisions,
and reference material an AI agent needs to work with you, kept in files you
can read, edit, back up, and move between tools. Zip it, copy it, share it.
The agent reading it changes. The folder does not.

Three parties, three jobs:

- **The human** owns the facts. You decide what goes in `files/` and when it
  moves between lifecycle stages.
- **The agent** owns the synthesis. It reads `files/` and compiles working
  understanding into `wiki/`.
- **The contract** ([agents.md](agents.md)) owns the boundary. It says what
  the agent may do on its own and what needs your say-so.

No app. No database. No login. Folders and markdown.

## Start In 5 Minutes

1. Copy this folder anywhere: a local directory, a cloud drive, a git repo.
2. Open it with any AI agent that can read files.
3. Ask the agent to run `skills/bootstrap.md`. It interviews you briefly and
   fills in `state.md`.
4. Hand the agent something real (a note, a transcript, a document) and say
   "save this." It runs `skills/capture.md`, which files it into
   `files/raw/` verbatim.
5. Ask the agent to run `skills/ingest.md`, which compiles the new raw file
   into `wiki/`.
6. Ask a question about it. The agent runs `skills/answer.md` and answers
   from the folder, with citations.

That is the whole loop: capture, compile, use.

## The Layer Map

| Surface | Owner | Purpose |
|---|---|---|
| `README.md` | human-facing | orientation for people |
| `agents.md` | contract | orientation and rules for agents |
| `index.md` | routing | map of the whole folder |
| `state.md` | both | current focus, definition, pending review |
| `log.md` | agent | append-only record of what happened |
| `files/` | human | source material, moved between stages by human decision |
| `wiki/` | agent | compiled understanding, regenerable from `files/` |
| `skills/` | shared | procedures the agent runs |
| `schedule/` | shared | dormant cadences, off until activated |

## The Lifecycle

Files in `files/` move through stages. Location is the status. The folder a
file sits in tells you and the agent where it stands; nothing inside the file
needs to say "draft" or "published."

- **`raw/`**: captured as-is. Transcripts, notes, exports, pasted text.
  Append-only. New files go in; existing files do not get edited or deleted.
- **`draft/`**: in progress. Material a human pulled out of raw and is
  shaping.
- **`published/`**: finished and in use. The current, trusted version.
- **`foundation/`**: what formed you, not just what informed you. Before
  filing something here, ask one question: did this inform me, or did it
  form me? Facts and decisions inform. They update often and belong
  elsewhere. Values, principles, and durable identity form. They update
  rarely and belong here. An agent should read `foundation/` every session,
  not only when it seems relevant.
- **`archive/`**: retired. Superseded, wrong, or no longer relevant, kept
  for the record.

Files move between these folders only when a human decides to move them. The
agent executes the move, repairs any links that pointed at the old location,
and logs it. See `skills/promote.md`.

## The Portability Promise

Swap the model, keep the folder.

This kit does not depend on any one AI product, company, or API. It is plain
markdown and YAML frontmatter, readable by a person with a text editor and by
any agent that can read files. Move it from one AI tool to another and the
context comes with you. Nothing here is locked to a vendor.

## License

CC0. See `LICENSE`. Copy it, change it, build on it.
