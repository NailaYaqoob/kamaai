---
id: 0002
title: Add GitHub Remote MCP Server
stage: general
date: 2026-05-14
surface: agent
model: claude-opus-4-7
feature: none
branch: master
user: nailaimran8686@gmail.com
command: (no slash command; user said "add github mcp")
labels: ["mcp", "github", "tooling", "claude-code", "integration"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .mcp.json
  - history/prompts/general/0002-add-github-mcp.general.prompt.md
tests:
  - none (config; verified via `claude mcp list` after env-var export)
---

## Prompt

add github mcp

(Verbatim. User clarified scope via AskUserQuestion: GitHub's remote MCP at
https://api.githubcopilot.com/mcp/, project-scope config in `.mcp.json`
checked into git, authentication via `GITHUB_TOKEN` env var exported in the
user's shell.)

## Response snapshot

Created `.mcp.json` at the repo root with a single `github` server
entry pointing at GitHub's official remote MCP endpoint
(`https://api.githubcopilot.com/mcp/`). The `Authorization` header uses
`${GITHUB_TOKEN}` substitution so the token never lands in the file;
Claude Code resolves the variable from the shell environment at MCP
startup.

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": { "Authorization": "Bearer ${GITHUB_TOKEN}" }
    }
  }
}
```

User still needs to export `GITHUB_TOKEN` (a fine-grained PAT or
classic PAT with the scopes appropriate to the work — typically
`repo`, `read:org`, `workflow` for CI/PR work) before invoking the MCP
server in a new session.

## Outcome

- ✅ Impact: GitHub MCP is wired at the project level so anyone cloning
  the repo gets the same configuration. Trust prompts will fire on
  first use in each contributor's session; the token stays out of git.
- 🧪 Tests: None (config only). Manual verification path: export
  `GITHUB_TOKEN`, restart Claude Code, run `/mcp` (or `claude mcp list`
  in a separate terminal) and confirm `github` appears as connected.
- 📁 Files: `.mcp.json` (new); this PHR.
- 🔁 Next prompts / actions for the user:
    - `! export GITHUB_TOKEN=<your-PAT>` to load the token into this
      shell, OR add it to `~/.bashrc` / `~/.zshrc` for persistence.
    - Restart Claude Code (or run `/mcp` and re-enable) so the new
      `.mcp.json` is picked up.
    - On first use, approve the project-level MCP trust prompt.
- 🧠 Reflection: This is the right shape for SDD: the *what* (which
  MCP, where to point it, what header to send) is checked in; the
  *secret* is held outside the repo, supplied by the operator. Future
  MCP additions for Pakistan-specific systems (NADRA, JazzCash,
  EasyPaisa, WhatsApp BSP) should follow the same pattern.

## Evaluation notes (flywheel)

- Failure modes observed: none yet. Likely first-use failure modes:
  (a) `GITHUB_TOKEN` not exported → 401 from the MCP endpoint;
  (b) PAT scopes insufficient → 403 on the first tool call. Both
  surface clearly in `/mcp` output and are operator-resolvable.
- Graders run and results (PASS/FAIL): n/a — config change.
- Prompt variant (if applicable): n/a.
- Next experiment (smallest change to try): once `github` MCP is up,
  pull the open issues / PRs for the Kaamai repo via MCP rather than
  hand-running `gh` commands; that validates the Authoritative-Source
  Mandate path (Principle II) end-to-end.
