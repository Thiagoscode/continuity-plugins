# Continuity for Claude Code

Continuity gives Claude a memory of why your code is built the way it is. Claude logs architectural decisions as you work, searches them before it suggests a change, and starts each session with the project's recent decisions and notes. The journal lives in your repository, in `.continuity/`, so it travels with the code and works with other AI tools too.

## Install

1. Install this plugin from the Claude plugin directory, or from the Hackerware marketplace:

   ```
   /plugin install continuity-mcp --marketplace Thiagoscode/continuity-plugins
   ```

2. Connect the Continuity MCP server once, for every project (requires Node.js 18 or later):

   ```
   claude mcp add --scope user continuity -- npx -y -p @continuity/mcp continuity-mcp
   ```

3. Restart Claude Code, or run `/mcp` to check that `continuity` is connected.

The plugin itself contains only a skill; it runs no code. The server in step 2 is a separate install that you add and control.

## What it adds

- **Skill** `continuity`, which tells Claude when to load context, search, log and save session notes.
- With the server from step 2: the tools `get_quick_context`, `search_decisions`, `log_decision`, `read_session_notes` and `update_session_notes`, among others.

## Free and Pro

Continuity is free to use: logging decisions, searching them and session notes are never blocked. Pro adds features such as code intelligence, reports and the decision graph; plans are at https://app.hackerware.com/pricing. To activate a key, install the CLI (`npm i -g @continuity/cli`) and run `continuity license activate YOUR-KEY`.

## What the server runs, stores and sends

- **Runs:** `npx -y -p @continuity/mcp continuity-mcp`, which downloads the package from registry.npmjs.org the first time.
- **Stores:** decisions and notes in `.continuity/` in your repository; license state in `~/.continuity/` in your home folder.
- **Sends:**
  - License checks to `license.getcontinuity.io`, only when a Pro key is activated or checked. The request carries the license key, an instance id and the device name, never your code or decisions.
  - Nothing to analytics. The server sends no usage analytics unless a PostHog key is set in its environment, and the command above sets none.
  - Optional: if you turn on the semantic policy check and `OPENAI_API_KEY` is set in the server's environment, the tool call and the matching decisions are sent to `api.openai.com`. It is off by default.

Privacy policy: https://getcontinuity.io/privacy

## Support

- Questions and bug reports: https://github.com/Thiagoscode/continuity/issues
- Website and docs: https://getcontinuity.io/docs

## License

Proprietary software of Hackerware, licensed under the Continuity Software License Terms (https://getcontinuity.io/terms); see LICENSE. This covers the plugin files and the `@continuity/mcp` server.
