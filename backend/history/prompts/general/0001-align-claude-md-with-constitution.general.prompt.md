---
id: 0001
title: Align CLAUDE.md with Constitution v1
stage: general
date: 2026-05-14
surface: agent
model: claude-opus-4-7
feature: none
branch: master
user: nailaimran8686@gmail.com
command: (continuation of /sp.constitution session)
labels: ["claude-md", "governance", "documentation", "constitution-alignment"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - CLAUDE.md
  - history/prompts/general/0001-align-claude-md-with-constitution.general.prompt.md
tests:
  - none (documentation artifact; no executable tests)
---

## Prompt

update CLAUDE.md

(Verbatim. Issued immediately after `/sp.constitution` ratified Constitution
v1.0.0. The user clarified scope via AskUserQuestion and selected "Align with
new constitution" — add a Project Identity header, reference v1.0.0 + the
six principles by name, trim duplicated principle content, keep PHR flow +
SDD execution contract + ADR rules.)

## Response snapshot

Rewrote `CLAUDE.md` to align with Constitution v1.0.0 per the user's
selected scope.

Structural changes:

- **Opened with Project Identity** — explicit Kaamai context
  (conversational voice-first marketplace for Pakistan; OpenAI Agents SDK
  + Antigravity; WhatsApp/IVR/SMS/PWA surfaces). Previously CLAUDE.md
  opened with generic boilerplate ("expert AI assistant specializing in
  SDD").
- **Added a Constitution section** — pointer to
  `.specify/memory/constitution.md` v1.0.0 with all six principles
  named inline (Pakistan-First, SDD, Test-First & Eval-Gated AI,
  Observability, Trust/Safety/Fairness, Cost/Latency/Resilience) and
  the conflict-resolution rule: "Constitution wins".
- **Trimmed duplicated principle content** — removed the standalone
  "Default policies (must follow)", standalone "Authoritative Source
  Mandate" header, and standalone "Minimum acceptance criteria" block.
  These rules now live in the Constitution; CLAUDE.md references them
  rather than restating them. The Authoritative-Source Mandate is kept
  in CLAUDE.md only in its operational form (use MCP/CLI for external
  systems), labeled explicitly as Principle II's operational shape.
- **Trimmed Architect Guidelines** — collapsed the verbose
  9-section template (Scope, Decisions, Interfaces, NFRs, Data, Ops,
  Risks, Validation, ADR) into a concise "Planning guidance" section
  that cross-references each item to the relevant principle and the
  plan template.
- **Kept operational rules in full** — Execution Contract (steps 1–6),
  Human-as-tool, the complete PHR creation process (stages, routing,
  agent-native flow, shell fallback, post-creation validations, report
  format), and ADR consent-driven suggestion flow. These are *how* the
  agent enacts governance, not duplications of *what* the governance
  says.
- **Documented the `create-phr.sh` bug** — captured the known issue
  (`git rev-parse --show-toplevel` returns `/mnt/e/kaamai` but
  `.specify/` lives under `backend/`) as a callout in the PHR shell-
  fallback subsection, so future agents understand why agent-native is
  the default until the script is patched.
- **Project structure section** — added `.specify/templates/` and
  `.specify/scripts/bash/` entries; named the active feature
  (`specs/kaamai-platform/`).
- **Code Standards** — promoted from one line to a short paragraph
  that names the relevant Constitution sections (Principles I–VI plus
  "Development Workflow & Quality Gates") and adds the meta-rule:
  amendments go through the Constitution amendment procedure, not
  through CLAUDE.md edits.

Word count: roughly **-25% vs. previous CLAUDE.md** despite the
expanded Project Identity opener and added Constitution section,
because the duplicated principle restatements and the verbose
Architect Guidelines block were collapsed.

## Outcome

- ✅ Impact: CLAUDE.md is now a thin operational guide that delegates
  rule-making to the Constitution. Future agents starting cold get
  immediate project context (Kaamai, Pakistan, conversational, Agents
  SDK + Antigravity) and a clear pointer to the six principles before
  any process detail.
- 🧪 Tests: None — documentation artifact. Manual checks performed:
    - PASS: every principle named matches the Constitution exactly.
    - PASS: PHR creation process retained in full (no operational
      regression vs. previous CLAUDE.md).
    - PASS: ADR consent flow retained verbatim.
    - PASS: known `create-phr.sh` issue documented inline so future
      agents don't loop on the same error.
- 📁 Files: `CLAUDE.md` (restructured); this PHR.
- 🔁 Next prompts:
    - Patch `.specify/scripts/bash/create-phr.sh` so `REPO_ROOT` is the
      nearest `.specify/` ancestor rather than the git root. This
      unblocks the shell-fallback PHR flow for nested SDD layouts.
    - `/sp.tasks` to generate `specs/kaamai-platform/tasks.md` against
      the existing plan, now that the Constitution Check has a real
      file to bind to.
    - `/sp.adr ADR-002-antigravity-orchestration` and `ADR-001-openai-
      agents-sdk` — the two highest-blast-radius decisions surfaced in
      `plan.md §18`.
- 🧠 Reflection: The Constitution → CLAUDE.md split now has a clear
  rule: Constitution = what / why; CLAUDE.md = how the agent enacts it
  + project-specific framing. That separation should be preserved on
  every future amendment so the two files don't drift back into
  duplication.

## Evaluation notes (flywheel)

- Failure modes observed: none in this run. The earlier observed
  failure (`create-phr.sh` template-not-found under nested SDD layout)
  was promoted to a documented known issue in CLAUDE.md itself, which
  will prevent re-discovery.
- Graders run and results (PASS/FAIL): n/a — documentation artifact.
- Prompt variant (if applicable): n/a.
- Next experiment (smallest change to try): re-read CLAUDE.md from a
  fresh agent session and verify that (a) the Kaamai project identity
  registers without needing to open `specs/`, (b) the six principles
  are recognizable without opening `constitution.md`, and (c) the PHR
  flow is executable without opening `create-phr.sh`. If any of those
  fail, that's the input for a v1.0.1 (PATCH) Constitution amendment
  to tighten cross-references.
