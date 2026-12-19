# Continuity for Claude Code

Continuity gives Claude a memory of why your code is built the way it is. Claude logs architectural decisions as you work, searches them before it suggests a change, and starts each session with the project's recent decisions and notes. The journal lives in your repository, in `.continuity/`, so it travels with the code and your team can review it like any other file.

## Install

Install this plugin from the Claude plugin directory, or from the Hackerware marketplace:

```
/plugin install continuity-mcp --marketplace Thiagoscode/continuity-plugins
```

There is nothing else to set up. The plugin is a single skill: Claude reads and writes the journal with its own file tools.

## What it does

- **Start of a session:** Claude reads `.continuity/SESSION_NOTES.md` and the most recent decisions.
- **Before a change:** Claude searches `.continuity/decisions.jsonl` for earlier decisions on the topic, names any conflict and cites the decision.
- **When you explain a choice:** Claude appends the decision (question, reasoning, tags, time) to the journal and tells you in one line.
- **End of a session:** Claude updates the session notes with what was done, blockers and next steps.

The folder is created the first time you ask Claude to log a decision or save notes. Commit `.continuity/` to share the memory with your team.

## Works with the rest of Continuity

The journal format is the one the Continuity VS Code extension, CLI and MCP server use, so decisions logged here appear in them, and decisions logged there appear here. They add features such as ranked search, duplicate detection, commit linking and the decision graph. See https://getcontinuity.io.

## What it runs, stores and sends

- **Runs:** no code. The plugin contains one skill and no hooks, commands, agents or servers.
- **Stores:** decisions and session notes in `.continuity/` in your repository, written by Claude when you work in it.
- **Sends:** nothing. The plugin makes no network calls.

Privacy policy: https://getcontinuity.io/privacy

## Support

- Questions and bug reports: https://github.com/Thiagoscode/continuity/issues
- Website and docs: https://getcontinuity.io/docs

## License

Proprietary software of Hackerware, licensed under the Continuity Software License Terms (https://getcontinuity.io/terms); see LICENSE.
