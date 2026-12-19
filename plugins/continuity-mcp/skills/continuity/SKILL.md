---
name: continuity
description: Project decision memory kept in the repository's .continuity/ folder. Use at the start of a session in a repository, before proposing an architectural or design change, when the user explains why something was chosen, and when wrapping up a session.
---

# Continuity decision memory

Continuity keeps a journal of the project's decisions in `.continuity/` at the repository root, so each session starts with what earlier sessions learned. You read and write it with your own file tools. It is the same journal the Continuity extension, CLI and server use, so anything you log here shows up in them too.

- `.continuity/decisions.jsonl`: one decision per line, as JSON. Append only: never edit or delete existing lines.
- `.continuity/SESSION_NOTES.md`: goals, blockers and next steps, in Markdown.

If `.continuity/` does not exist, the project has no journal yet. Create the folder and these two files the first time the user asks you to log a decision or save notes, not before.

## Start of a session

If `.continuity/` exists, before other work in the repository:

1. Read `.continuity/SESSION_NOTES.md`.
2. Read the last 20 lines of `.continuity/decisions.jsonl` for the most recent decisions.

Summarize in one or two lines what is relevant to the user's request. Skip this if neither file exists.

## Before changing direction

Before you recommend an architectural or design change, search the journal for the topic, for example with your search tool on `.continuity/decisions.jsonl`, case-insensitive, with one or two keywords at a time.

How to read the results:

- Several lines can share an `id`. The line with the highest `rev` is the current version of that decision.
- A line with `"tombstone": true` means that decision was deleted. Ignore every line with its `id`.
- Decisions with `status` `superseded`, `outdated` or `deprecated` are history, not current guidance. Say so if you cite one.

If an earlier decision conflicts with the change, name it, cite its `id`, and let the user choose. When an earlier decision shapes your answer, cite it inline, for example "per decision 3f2a…, we chose X because Y", so the user can see where the reasoning came from.

## Logging a decision

After a deliberate change, or when the user explains why something was chosen, search the journal first so you do not log the same decision twice. Then append one line to `.continuity/decisions.jsonl`:

```json
{"id":"<new UUID>","question":"Why use SQLite instead of Postgres for the cache?","answer":"<the reasoning, constraints and alternatives considered; include the commit hash when there is one>","timestamp":"<now, ISO 8601 UTC>","tags":["cache","database"],"files":[],"status":"active","priority":"medium","metadata":{"source":"file-fallback"},"rev":1,"ts":"<same as timestamp>"}
```

Rules for the line:

- It must be valid JSON on a single line. Escape quotes, backslashes and newlines inside strings.
- `id`: a new random UUID, for example from `uuidgen` (lowercase it). Never reuse an existing id.
- `question` and `answer` are strings. `tags` is a list of a few short lowercase strings.
- `timestamp` and `ts`: the current time, such as `2026-12-19T16:38:08.775Z`.
- Keep `status`, `priority`, `metadata` and `rev` exactly as shown.
- Append the line at the end of the file, starting on a new line. Do not rewrite the file. In a shell, a quoted heredoc avoids escaping problems:

  ```sh
  cat >> .continuity/decisions.jsonl <<'EOF'

  {"id":"…","question":"…", …}
  EOF
  ```

  The empty line before the record guards against a file whose last line has no newline. Readers skip empty lines.

Do not put secrets, credentials or personal data beyond what the user wrote into a decision. Tell the user in one line that you logged it.

## End of a session

Update `.continuity/SESSION_NOTES.md`: add what was done, open blockers and next steps under the matching headings, and keep what is already there. If the file is new, start it with `# Session Notes` and the headings `## Session Goals`, `## Key Decisions Made`, `## Blockers` and `## Next Steps`.
