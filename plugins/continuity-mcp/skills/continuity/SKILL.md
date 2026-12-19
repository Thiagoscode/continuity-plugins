---
name: continuity
description: Project decision memory in the repository's .continuity/ folder. Use at the start of a session in a repository, before recommending an architectural or design change, when the user explains why something was chosen, after a deliberate change, and when wrapping up.
---

# Continuity decision memory

Continuity keeps the project's decisions in `.continuity/` at the repository root, so each session starts with what earlier sessions learned. You read and write it with your own file tools. The Continuity extension, CLI and server read the same journal, so what you log here shows up there too.

| File | Holds | How to change it |
|---|---|---|
| `.continuity/decisions.jsonl` | One decision per line, as JSON | Append only. Never edit or delete a line. |
| `.continuity/SESSION_NOTES.md` | Goals, blockers and next steps | Edit in place, keeping what is there. |

If `.continuity/` does not exist, the project has no journal yet. Create the folder and both files the first time the user asks you to log a decision or save notes, not before. Without a journal, skip the rest of this page.

## The loop

1. **Start:** before other work, read `SESSION_NOTES.md` and the last 20 lines of `decisions.jsonl`. Tell the user in one or two lines what bears on their request, or nothing if nothing does.
2. **Before changing direction:** search `decisions.jsonl` for the topic, case-insensitive, one or two keywords at a time. Read the results with the table below.
3. **On a conflict:** name the earlier decision, cite its `id`, and let the user choose. Don't decide for them.
4. **After a deliberate change,** or when the user explains a choice: search first, so you don't log it twice. Then append one record and check it.
5. **Wrap-up:** update `SESSION_NOTES.md`.

When an earlier decision shapes your answer, cite it inline, for example "per decision 3f2a…, we chose X because Y". The user then sees where the reasoning came from instead of having to trust it.

## Reading results

| You see | It means |
|---|---|
| Several lines with the same `id` | Revisions of one decision. The line with the highest `rev` is current. |
| `"tombstone": true` | That decision was deleted. Ignore every line with its `id`. |
| `status` is `superseded`, `outdated` or `deprecated` | History, not guidance. Say so if you cite it. |
| `status` is `active`, or no `status` | Current guidance. |
| An empty line | Nothing. Readers skip it. |

## Logging a decision

Append one line to `.continuity/decisions.jsonl`:

```json
{"id":"<new UUID>","question":"Why use SQLite instead of Postgres for the cache?","answer":"<the reasoning, constraints and alternatives considered; include the commit hash when there is one>","timestamp":"<now, ISO 8601 UTC>","tags":["cache","database"],"files":[],"status":"active","priority":"medium","metadata":{"source":"file-fallback"},"rev":1,"ts":"<same as timestamp>"}
```

| Field | Write |
|---|---|
| `id` | A new random UUID in lowercase. Never reuse one. |
| `question` | A "Why…?" question that someone would search for later. |
| `answer` | The reason, the constraints and the alternatives that were turned down. Add the commit hash when there is one. |
| `timestamp`, `ts` | The same current time, such as `2026-12-19T16:38:08.775Z`. |
| `tags` | A few short lowercase words. |
| `files` | Paths the decision is about, or `[]`. |
| `status`, `priority`, `metadata`, `rev` | Exactly as shown. |

The record must be valid JSON on a single line, with quotes, backslashes and line breaks escaped inside strings. Add it at the end without changing the lines already there. It must start on a line of its own: if the file doesn't end with a line break, add one first.

**Check it:** read back the last line of the file and confirm that it is one complete JSON object, with every field above. A record can look right and still break the journal for every tool that reads it. Then tell the user in one line that you logged it.

## Rules

- Cite only an `id` that you copied from the journal in this session. Never write one from memory or make one up.
- Log what was decided and why, in the user's terms. If you don't know the reason, ask, or log only what you know. Don't invent a rationale.
- Never rewrite, reorder, reformat or "clean up" `decisions.jsonl`. To change a decision, append a new line with the same `id` and a higher `rev`.
- Never put secrets, credentials or personal data beyond what the user wrote into a record.
- Raise a conflict before you make the change, not after it.

## Habits that fail

| Habit | Do instead |
|---|---|
| Writing the record across several lines, or pretty-printed | One line, always |
| Opening the file and saving it whole with the new line added | Add only the new line at the end |
| Logging first and searching after | Search, then log |
| Searching a long phrase | One or two keywords, then another try with a synonym |
| Trusting the first match for an `id` | Take the line with the highest `rev`, and check for a tombstone |
| Logging every edit | Log decisions: a choice with a reason that someone would want later |
| Saving notes only when the session ends | Update them when goals or blockers change, too |

## Session notes

Under the matching headings, add what was done, open blockers and next steps, and keep what is already there. A new file starts with `# Session Notes` and the headings `## Session Goals`, `## Key Decisions Made`, `## Blockers` and `## Next Steps`.
