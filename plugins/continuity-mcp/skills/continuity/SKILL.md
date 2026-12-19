---
name: continuity
description: Project decision memory through the Continuity MCP tools. Use at the start of a session in a repository, before proposing an architectural or design change, when the user explains why something was chosen, and when wrapping up a session.
---

# Continuity decision memory

Continuity keeps a journal of the project's decisions in `.continuity/` at the repository root, so each session starts with what earlier sessions learned. The tools come from the Continuity MCP server, `@continuity/mcp`.

## First use: connect the server

This plugin does not start the server itself. If the Continuity tools (`get_quick_context`, `search_decisions`, `log_decision`) are not available, tell the user they can add the server once, for every project, by running this in a terminal (Node.js 18 or later is required):

```
claude mcp add --scope user continuity -- npx -y -p @continuity/mcp continuity-mcp
```

Then they restart Claude Code, or run `/mcp` to check that `continuity` is connected. Do not run the command for them unless they ask you to. Until the server is connected, carry on with the task without the steps below.

## Start of a session

Call `get_quick_context` once, before other work in the repository. It returns recent decisions, session notes and open blockers.

## Before changing direction

Before you recommend an architectural or design change, call `search_decisions` with the topic. If an earlier decision conflicts with the change, name it, cite its id, and let the user choose.

When an earlier decision shapes your answer, cite it inline, for example "per decision abc123, we chose X because Y", so the user can see where the reasoning came from.

## Logging a decision

After a deliberate change, or when the user explains why something was chosen, call `log_decision` with:

- `question`: the "why" question, such as "Why use SQLite instead of Postgres for the cache?"
- `answer`: the reasoning, constraints and alternatives considered; include the commit hash when there is one
- `tags`: a few short topic tags

`log_decision` expects a `search_decisions` or `get_quick_context` call earlier in the session; this keeps duplicates out of the journal. Tell the user in one line that you logged it.

## End of a session

Call `update_session_notes` with what was done, open blockers and next steps.

## Free and Pro

Logging, searching and session notes work on the free tier. Some tools answer with an upgrade notice; when that happens, tell the user which feature needs Pro and carry on without it. Do not repeat upgrade notices.
