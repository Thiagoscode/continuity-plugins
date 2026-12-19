# Continuity for Claude Code

Continuity gives Claude a memory of why your code is built the way it is. Claude logs architectural decisions as you work, searches them before it suggests a change, and starts each session with the project's recent decisions and notes. The journal lives in your repository, in `.continuity/`, so it travels with the code and your team can review it like any other file.

## What it does

- **Start of a session:** Claude reads `.continuity/SESSION_NOTES.md` and the most recent decisions.
- **Before a change:** Claude searches `.continuity/decisions.jsonl` for earlier decisions on the topic, names any conflict and cites the decision.
- **When you explain a choice:** Claude appends the decision (question, reasoning, tags, time) to the journal and tells you in one line.
- **End of a session:** Claude updates the session notes with what was done, blockers and next steps.

Claude creates the folder the first time you ask it to log a decision or save notes. Keep `.continuity/` in version control to share the memory with your team.

## Same journal as the other Continuity tools

The journal uses the same format as the other Continuity tools, so a team can mix them: decisions logged in one show up in the others.

## What it runs, stores and sends

- **Runs:** no code. The plugin is one skill and nothing else.
- **Stores:** decisions and session notes in `.continuity/` in your repository, written by Claude when you work in it.
- **Sends:** nothing. The plugin makes no network calls.

Privacy policy: https://getcontinuity.io/privacy

## Support

- Questions and bug reports: https://github.com/Thiagoscode/continuity/issues
- Website and docs: https://getcontinuity.io/docs

## License

Proprietary software of Hackerware, licensed under the Continuity Software License Terms (https://getcontinuity.io/terms); see LICENSE.
