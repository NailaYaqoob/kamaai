---
id: 0001
title: Adopt Kaamai Constitution v1
stage: constitution
date: 2026-05-14
surface: agent
model: claude-opus-4-7
feature: none
branch: master
user: nailaimran8686@gmail.com
command: /sp.constitution
labels: ["constitution", "governance", "spec-driven-development", "kaamai", "principles"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
  - history/prompts/constitution/0001-adopt-kaamai-constitution.constitution.prompt.md
tests:
  - none (governance artifact; no executable tests)
---

## Prompt

/sp.constitution

(Invoked with empty user input. The user invoked the constitution skill with
no further arguments, signaling: fill all template placeholders, derive
concrete values from repository context — `specs/kaamai-platform/spec.md`,
`specs/kaamai-platform/plan.md`, `CLAUDE.md`, and existing PHRs — and write
the initial Kaamai constitution at `.specify/memory/constitution.md`. Run
template consistency propagation and produce a Sync Impact Report.)

## Response snapshot

Adopted the initial Kaamai constitution at version **1.0.0** (MAJOR — first
ratification, replaces the placeholder template state in full).

Six core principles were derived from the project's spec and plan and
written declaratively (MUST / SHOULD with rationale and enforcement
clauses):

1. **I. Pakistan-First, Language-First** — Urdu / Roman-Urdu / English /
   code-mixed registers are first-class on every user-facing surface;
   prayer windows, Jummah, Ramadan, load-shedding, feature-phone, and
   2G are hard constraints, not edge cases.
2. **II. Spec-Driven Development (NON-NEGOTIABLE)** — `spec → plan →
   tasks → impl`; PHRs capture every user input verbatim; ADRs are
   user-consented, never auto-created; authoritative-source mandate via
   MCP/CLI.
3. **III. Test-First & Eval-Gated AI** — TDD for deterministic code;
   LLM changes must pass labeled eval harness + golden-conversation
   diff + canary 1% → 10% → 100% before full rollout.
4. **IV. Observability & Auditability** — every agent decision is
   logged (inputs, model + prompt version, tools, cost, latency,
   guardrails, output), retained ≥3 years; RED + traces + structured
   logs are mandatory; ops workflows checkpoint and resume.
5. **V. Trust, Safety & Fairness (NON-NEGOTIABLE)** — no protected-
   attribute signals as ranking inputs; mandatory human escalation for
   injury / damage > PKR 10K / criminal / female-safety / underage
   cases; PII isolation behind a separately-keyed bucket; anti-gouging
   guardrail; no secrets in code; quarterly fairness audit.
6. **VI. Cost, Latency & Resilience Budgets** — turn p95 ≤3s; matching
   ≤300ms p95; LLM cost ≤PKR 25 / completed job; 2G payloads ≤30KB /
   turn; max_turns=5 per conversation; graceful degradation when LLM
   provider is impaired.

Two named sections were added in place of the generic SECTION_2 /
SECTION_3 slots:

- **Pakistan Regulatory & Infrastructural Constraints** (PECA 2016, SBP,
  PTA, NADRA, PDP Bill posture, data residency, 2G support lifetime).
- **Development Workflow & Quality Gates** (SDD trail, smallest-viable-
  diff, citation rules, CI gate list, rollout strategy, ADR consent
  flow, human-as-tool triggers, authoritative-source mandate).

The Governance section codifies the amendment procedure, the
semantic-versioning rules (MAJOR / MINOR / PATCH definitions), the
release-lead compliance attestation, and the Complexity Tracking carve-
out (with the explicit rule that Principle V violations cannot be
tracked away).

A **Sync Impact Report** was prepended as an HTML comment at the top of
the constitution. It records the version change, old → new principle
naming, added/removed sections, and the propagation status of dependent
artifacts (`plan-template.md`, `spec-template.md`, `tasks-template.md`,
`CLAUDE.md` — all ✅ no rewrite needed; command-file directory and
`docs/quickstart.md` / `README.md` — ⚠ not present in this checkout,
flagged for audit if introduced).

The PHR creation script (`create-phr.sh`) failed because `git
rev-parse --show-toplevel` returns `/mnt/e/kaamai` while `.specify/`
and `history/` actually live under `/mnt/e/kaamai/backend/`. Falling
back to the agent-native PHR flow per CLAUDE.md §3 (this file).

## Outcome

- ✅ Impact: Project constitution v1.0.0 is in force. All future
  `/sp.spec`, `/sp.plan`, `/sp.tasks`, `/sp.implement`, and code-review
  decisions cite Principles I–VI as the gate. The "Constitution Check"
  block in `plan-template.md` is now interpretable (it points at this
  file, which previously contained only placeholders).
- 🧪 Tests: None — governance artifact. Compliance is enforced by
  reviewers, CI gates listed in §"Development Workflow & Quality
  Gates", and the eval harness referenced by Principle III.
- 📁 Files: `.specify/memory/constitution.md` (rewritten from template
  to v1.0.0); `history/prompts/constitution/0001-adopt-kaamai-
  constitution.constitution.prompt.md` (this PHR).
- 🔁 Next prompts:
    - `/sp.adr` for ADR-001 (OpenAI Agents SDK) and ADR-002 (Antigravity
      vendor risk) — both surfaced as candidates in `plan.md §18`.
    - `/sp.tasks` for `specs/kaamai-platform/` (plan is complete; tasks
      file is the next deliverable).
    - Future amendment PR to fix `create-phr.sh` so it resolves
      `REPO_ROOT` from the nearest `.specify/` ancestor rather than from
      `git rev-parse --show-toplevel`, since `.specify/` lives under
      `backend/` rather than at the git root.
- 🧠 Reflection: The constitution intentionally promotes two
  Pakistan-specific concerns (language-first, regulatory/infra
  constraints) to first-class principles instead of leaving them in the
  spec, because they are cross-cutting invariants — every feature has
  to honor them, not just the ones that "involve language" or "involve
  regulators". Surfacing them at the constitution layer makes that
  obligation enforceable at review.

## Evaluation notes (flywheel)

- Failure modes observed: `create-phr.sh` cannot locate the template
  when the SDD scaffolding is nested under a subdirectory (`backend/`)
  of the git root. Mitigation: agent-native fallback used here; the
  script's `REPO_ROOT` resolution should be patched to search upward
  for the nearest `.specify/` instead.
- Graders run and results (PASS/FAIL): n/a — governance artifact, no
  automated graders applicable at this stage. Manual validation:
  - PASS: no `[BRACKET_TOKENS]` remain in the constitution body.
  - PASS: version line matches the Sync Impact Report.
  - PASS: dates are ISO `YYYY-MM-DD`.
  - PASS: principles are declarative (MUST / SHOULD) with rationale +
    enforcement; no vague "should consider" wording in normative
    clauses.
  - PASS: Principle V is marked NON-NEGOTIABLE and explicitly excluded
    from Complexity Tracking carve-outs.
- Prompt variant (if applicable): n/a (first run of `/sp.constitution`
  on this repository).
- Next experiment (smallest change to try): once the constitution is
  in force, run `/sp.plan`'s Constitution Check against the existing
  `specs/kaamai-platform/plan.md` and confirm every principle has a
  concrete corresponding gate in the plan; gaps become the input for
  the v1.1.0 amendment.
