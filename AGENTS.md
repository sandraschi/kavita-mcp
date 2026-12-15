# kavita-mcp AGENTS

Kavita manga/comics/ebooks bridge. Backend :11189 (Starlette REST + MCP), frontend :11190 (Vite).

## Session Context (kavita-mcp)

Before starting work: kavita_library_tool(operation="list"), then kavita_series_tool.
MOCK-first until KAVITA_URL is set — MOCK badge means not live, not broken.
At end of work: just gates-green; sync docs/ when tools or endpoints change.

## Quick ref

| What | Where |
|---|---|
| Server + REST | src/kavita_mcp/server.py |
| Tool impls | src/kavita_mcp/tools/kavita_tools.py |
| Skill | src/kavita_mcp/skills/kavita-expert/SKILL.md |
| Frontend | webapp/frontend/src/App.tsx (proxy /api, never hardcode backend URL) |
| Docs | docs/ONBOARDING.md, CONFIGURATION.md, TOOLS.md, TROUBLESHOOTING.md |
| Start | start.ps1 (probes /api/health) |
| Gates | just gates-green |


## Fleet rules: line endings and branches

- Line endings are LF only (UTF-8, no BOM); only `.bat` and `.cmd` keep CRLF. The repo's
  `.gitattributes` (`* text=auto eol=lf`) and `.editorconfig` enforce this; do not remove or
  loosen them. If a tool wrote CRLF, convert your own files back to LF before committing, and
  never commit a whole-file line-ending diff.
- One trunk: work on the default branch. Do not leave `agent/*`, feature or WIP branches behind.
  If a risky change needs isolation, use a short-lived branch or worktree, rebase it onto the
  trunk, merge it and delete it before you finish.
- Before pushing, `git fetch` and rebase onto the remote trunk. Never force-push the trunk.
- Full rules: `mcp-central-docs/templates/agent_kit/AGENTS.md` and
  `mcp-central-docs/standards/GIT_AND_GITHUB.md`.
