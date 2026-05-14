---
id: 0003
title: Add Postgres MCP (Crystal DBA)
stage: general
date: 2026-05-14
surface: agent
model: claude-opus-4-7
feature: none
branch: master
user: nailaimran8686@gmail.com
command: (no slash command; user said "now add Postgres MCP" + clarified "i want one more mcp called Postgres MCP")
labels: ["mcp", "postgres", "crystal-dba", "database", "tooling", "claude-code"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .mcp.json
  - history/prompts/general/0003-add-postgres-mcp.general.prompt.md
tests:
  - none (config; verified via `/mcp` after env-var export and Postgres availability)
---

## Prompt

now add Postgres MCP
(then, after the initial reference-server config was rejected:)
i want one more mcp called Postgres MCP

(The brand-cased "Postgres MCP" disambiguates from
`@modelcontextprotocol/server-postgres` (the Anthropic reference server,
read-only, single-tool-set) to Crystal DBA's "Postgres MCP" — the more
feature-rich server with query plan analysis, index tuning suggestions,
and configurable access modes.)

## Response snapshot

Appended a `postgres` server entry to `.mcp.json` alongside the existing
`github` server. The Postgres MCP runs as a stdio subprocess via `uvx`
(Python's `uv` tool runner), using the `postgres-mcp` package
(Crystal DBA's distribution). Connection string is supplied via
`${DATABASE_URL}` substituted into the `DATABASE_URI` environment
variable the server expects. Access mode is pinned to `restricted` so
the agent gets read-heavy capabilities without arbitrary-write power
by default.

Final `.mcp.json`:

```json
{
  "mcpServers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": { "Authorization": "Bearer ${GITHUB_TOKEN}" }
    },
    "postgres": {
      "command": "uvx",
      "args": ["postgres-mcp", "--access-mode=restricted"],
      "env": { "DATABASE_URI": "${DATABASE_URL}" }
    }
  }
}
```

## Outcome

- ✅ Impact: Once a local Postgres is running and `DATABASE_URL` is
  exported, the agent can query the dev DB authoritatively (Principle
  II — Authoritative-Source Mandate), inspect query plans for the
  ranker / pricing service prototypes, suggest indexes against the
  schema in `plan.md §11`, and run health checks. The kaamai data
  model defined in `plan.md` (users, providers, jobs, offers,
  conversations, messages, agent_runs, pricing_snapshots,
  reputation_events, escrows, disputes, audit_log) becomes queryable
  rather than hand-traced.
- 🧪 Tests: None — config only. Manual verification path:
  1. Install `uv` if missing: `! curl -LsSf https://astral.sh/uv/install.sh | sh`
  2. Spin up local Postgres (Docker is the path of least resistance):
     `! docker run --name kaamai-pg -e POSTGRES_PASSWORD=kaamai -p 5432:5432 -d postgres:16`
  3. Export the connection string:
     `! export DATABASE_URL=postgresql://postgres:kaamai@localhost:5432/postgres`
  4. Restart Claude Code; run `/mcp`; confirm `postgres` shows
     connected; trigger a tool call (e.g. list tables).
- 📁 Files: `.mcp.json` (updated, +`postgres` entry); this PHR.
- 🔁 Next prompts / actions for the user:
    - Decide whether `--access-mode=restricted` is the right default
      or whether `unrestricted` is needed for schema-evolution work
      (migration tasks would benefit; production-shaped envs should
      stay restricted).
    - Apply the schema in `plan.md §11` to a fresh dev DB so the agent
      has something concrete to inspect; once that's in place, `/sp.tasks`
      can cite real column constraints rather than the planned DDL.
    - When CI/staging Postgres is provisioned, decide whether to add a
      second MCP entry with a separate `DATABASE_URL_STAGING` env var,
      OR keep `.mcp.json` minimal and swap envs per shell session.
- 🧠 Reflection: The earlier attempt to add the simpler
  `@modelcontextprotocol/server-postgres` was rejected by the user
  mid-write, with the correction "i want one more mcp called Postgres
  MCP". That capitalization-as-brand-name signal is worth remembering
  — when a user names a tool with explicit casing, it is almost
  always the product name, not a category label. The two Postgres MCP
  servers in the ecosystem really do behave differently and the user
  picked the more capable one deliberately.

## Evaluation notes (flywheel)

- Failure modes observed: I initially wrote a config for the
  Anthropic-reference Postgres server (`npx -y
  @modelcontextprotocol/server-postgres`) instead of Crystal DBA's
  Postgres MCP. The user caught it via tool-use rejection and an
  explicit clarification. Mitigation: from now on, when the user says
  "MCP called <Brand>", treat it as a product name lookup, not a
  category descriptor.
- Graders run and results (PASS/FAIL): n/a — config change.
- Prompt variant (if applicable): n/a.
- Next experiment (smallest change to try): once Postgres is up,
  exercise the index-tuning tool against a realistic `offers` and
  `messages` table populated with synthetic data. If the index
  recommendations align with the partitioning + index strategy in
  `plan.md §13.2`, the agent can co-write the migration tasks for
  `/sp.tasks` rather than the human doing it cold.
