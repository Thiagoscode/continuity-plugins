# Continuity for Claude Code

Continuity gives Claude a memory of why your code is built the way it is. Claude logs architectural decisions as you work, searches them before it suggests a change, and starts each session with the project's recent decisions and notes. The journal lives in your repository, in `.continuity/`, so it travels with the code and works with other AI tools too.

## Install

```
/plugin marketplace add Thiagoscode/continuity-plugins
/plugin install continuity@hackerware
```

Requires Node.js 18 or later. Run `/mcp` afterwards: the server shows as `plugin:continuity:continuity`.

## What it adds

- **MCP server** `@continuity/mcp` (pinned to an exact version), started with `npx` in your project directory. Tools include `get_quick_context`, `search_decisions`, `log_decision`, `read_session_notes` and `update_session_notes`.
- **Skill** `continuity`, which tells Claude when to load context, search, log and save session notes.

## Free and Pro

Continuity is free to use: logging decisions, searching them and session notes are never blocked. Pro adds features such as code intelligence, reports and the decision graph; plans are at https://app.hackerware.com/pricing. To activate a key, install the CLI (`npm i -g @continuity/cli`) and run `continuity license activate YOUR-KEY`.

## What it runs, stores and sends

- **Runs:** `npx -y -p @continuity/mcp@<version> continuity-mcp`, which downloads the package from registry.npmjs.org the first time.
- **Stores:** decisions and notes in `.continuity/` in your repository; license state in `~/.continuity/` in your home folder.
- **Sends:**
  - License checks to `license.getcontinuity.io`, only when a Pro key is activated or checked. The request carries the license key, an instance id and the device name, never your code or decisions.
  - Nothing to analytics. The server started by this plugin sends no usage analytics: it only forwards events when a PostHog key is set in its environment, and this plugin sets none.
  - Optional: if you turn on the semantic policy check and `OPENAI_API_KEY` is set in the server's environment, the tool call and the matching decisions are sent to `api.openai.com`. It is off by default.

Privacy policy: https://getcontinuity.io/privacy

## Support

https://getcontinuity.io

## License

Proprietary software of Hackerware, licensed under the Continuity Software License Terms: https://getcontinuity.io/terms. See LICENSE. This covers the plugin files and the `@continuity/mcp` server they start.
