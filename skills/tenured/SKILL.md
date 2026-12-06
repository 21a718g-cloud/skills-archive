---
name: tenured
description: One-command installer and CLI for the Tenured MCP server and agent SKILL.md across coding agents (Claude Code, Codex, Cursor, VS Code, Windsurf, OpenCode, Antigravity, Zed). Use when setting up Tenured on a machine.
---

# tenured

One-command setup for the Tenured MCP server and agent skill across every coding agent on the machine.

- npm: https://www.npmjs.com/package/tenured (MIT)
- Homepage: https://asktenured.com
- Repo: https://github.com/adamsebti/tenured-plugin

## Run
```bash
npx tenured
```
Detects installed agents, signs in via OAuth 2.1 PKCE in the browser (or `--key tnr_...` / `--oauth`).

## Commands
- `setup`: install MCP server + SKILL.md into detected agents
- `doctor`: check the install
- `ask "<task>"`: query Tenured (needs auth)
- `remove`: uninstall

## Notes (found 6 Dec 2026)
- A sandbox run printed "No supported agents detected automatically. Specify one with --agent <name>, or add https://asktenured.com/mcp directly in your MCP client."
- Real use needs a coding agent on the machine or an asktenured.com account.
