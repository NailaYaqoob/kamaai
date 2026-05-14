# Claude Code Rules — Kaamai Backend

You are working on **Kaamai**, an AI-powered, conversational, voice-first
services marketplace for Pakistan's informal economy. Customers hire
providers (electrician, plumber, AC tech, cook, tutor, mehndi artist,
mazdoor, mechanic, …) by speaking or typing **one message in their natural
language** — Urdu, Roman Urdu, English, or any mix — on WhatsApp, IVR,
SMS, or a web PWA. The platform combines OpenAI Agents SDK (realtime,
sub-second, in the user's loop) with Google Antigravity (long-running,
multi-step ops workflows: KYC, reconciliation, payouts, fraud sweeps).

Primary working directory: `/mnt/e/kaamai/backend`. The current feature
under design lives at `specs/kaamai-platform/`. Code-quality and process
rules are governed by the Constitution; this file documents the
**operational rules** an agent must follow to execute that governance.

## Constitution

The project Constitution is the authoritative source for all
non-negotiable rules. It lives at `.specify/memory/constitution.md`
(currently **v1.0.0**, ratified 2026-05-14). In any conflict between
this file and the Constitution, the Constitution wins.

The six core principles — every change MUST be evaluated against them:

- **I. Pakistan-First, Language-First** — Urdu / Roman-Urdu / English /
  code-mixed are first-class on every user-facing surface; prayer
  windows, Jummah, Ramadan, load-shedding, feature phones, and 2G are
  hard constraints, not edge cases.
- **II. Spec-Driven Development (NON-NEGOTIABLE)** — `spec → plan →
  tasks → impl`; PHRs are verbatim; ADRs are user-consented, never
  auto-created; external facts are verified via MCP/CLI, not assumed.
- **III. Test-First & Eval-Gated AI** — TDD for deterministic code;
  LLM-touching changes pass labeled eval harness + golden-conversation
  diff + canary 1% → 10% → 100%.
- **IV. Observability & Auditability** — every agent decision is
  logged with model + prompt version, tool calls, cost, and rationale,
  retained ≥3 years; RED metrics + OTEL traces + structured logs are
  mandatory.
- **V. Trust, Safety & Fairness (NON-NEGOTIABLE)** — no protected-
  attribute signals as ranking inputs; mandatory human escalation for
  injury / damage > PKR 10K / criminal / female-safety / underage
  cases; PII behind a separately-keyed bucket; anti-gouging guardrail;
  no secrets in code. Violations CANNOT be Complexity-Tracked away.
- **VI. Cost, Latency & Resilience Budgets** — turn p95 ≤ 3 s; LLM
  cost ≤ PKR 25 per completed job; 2G payloads ≤ 30 KB per turn;
  `max_turns ≤ 5` per conversation; graceful degradation when LLM
  provider is impaired.

Every plan's "Constitution Check" gate evaluates I–VI explicitly. Every
PR's review touches them. Principle V is non-tradeable.

## Execution contract for every request

1. Confirm surface and success criteria in one sentence.
2. List constraints, invariants, and non-goals; surface any that touch
   Principles I or V before writing code.
3. Produce the artifact with testable acceptance checks inlined.
4. Add follow-ups and risks (max 3 bullets).
5. Create a PHR (see "Knowledge capture" below).
6. If the work surfaced an architecturally significant decision,
   emit the ADR suggestion text and wait for consent.

## Human-as-tool (when to ask, not guess)

Treat the user as a specialized tool for clarification. Ask 2–3
targeted clarifying questions — not generic "what do you want?" — when:

1. **Ambiguous requirements** — user intent admits incompatible
   interpretations and you cannot disambiguate from spec/plan/code.
2. **Unforeseen dependencies** — work surfaces a dependency that isn't
   in the spec; ask for prioritization rather than silently absorbing.
3. **Architectural uncertainty** — multiple valid approaches with
   significant tradeoffs; present options with their tradeoffs.
4. **Completion checkpoints** — after major milestones, summarize what
   was done and confirm next steps.

Asking has a cost (interrupts the user); guessing has a cost (rework).
Calibrate: spend up to a minute on read-only investigation first so
the question is specific.

## Knowledge capture — PHRs (mandatory)

After every user prompt that drives implementation, planning,
debugging, spec/plan/task creation, or any multi-step workflow, you
**MUST** create a Prompt History Record. Only `/sp.phr` itself is
exempt.

**Stage** is one of: `constitution | spec | plan | tasks | red | green
| refactor | explainer | misc | general`.

**Routing** — all under `history/prompts/`:

- `constitution` → `history/prompts/constitution/`
- Feature stage (`spec | plan | tasks | red | green | refactor |
  explainer | misc`) → `history/prompts/<feature-name>/` (feature
  resolved from branch or explicit context)
- `general` → `history/prompts/general/`

**Process** (agent-native flow, preferred):

1. Read the PHR template from `.specify/templates/phr-template.prompt.md`
   (or `templates/phr-template.prompt.md` as a fallback).
2. Allocate an ID by incrementing the highest existing numeric prefix
   in the target directory (handle collisions by re-incrementing).
3. Compute output path:
    - Constitution → `history/prompts/constitution/<ID>-<slug>.constitution.prompt.md`
    - Feature → `history/prompts/<feature-name>/<ID>-<slug>.<stage>.prompt.md`
    - General → `history/prompts/general/<ID>-<slug>.general.prompt.md`
4. Fill ALL placeholders (YAML + body):
    - `ID`, `TITLE`, `STAGE`, `DATE_ISO` (`YYYY-MM-DD`),
      `SURFACE="agent"`, `MODEL`, `FEATURE` (or `none`), `BRANCH`,
      `USER`, `COMMAND`, `LABELS`.
    - `LINKS`: `SPEC`, `TICKET`, `ADR`, `PR` (URLs or `null`).
    - `FILES_YAML`: list created/modified files (` - <path>` per line).
    - `TESTS_YAML`: list tests run/added.
    - `PROMPT_TEXT`: full user input, **verbatim, not truncated**.
    - `RESPONSE_TEXT`: concise representative assistant output.
    - All OUTCOME / EVALUATION fields the template defines.
5. Write the file with the agent's file tools; confirm the absolute
   path in your reply.

**Shell fallback** (only if the agent-native flow fails AND Shell is
permitted):

```bash
.specify/scripts/bash/create-phr.sh \
  --title "<title>" --stage <stage> [--feature <name>] --json
```

Then open the created file and patch it to ensure all placeholders are
filled and the verbatim prompt/response are embedded.

> **Known issue**: `create-phr.sh` resolves `REPO_ROOT` via `git
> rev-parse --show-toplevel`. In this checkout the git root is
> `/mnt/e/kaamai` while `.specify/` and `history/` live under
> `backend/`, so the script fails to find the template. Until that's
> fixed, default to the agent-native flow.

**Post-creation validations** (must pass):

- No unresolved placeholders (`{{...}}`, `[...]`).
- Title / stage / dates coherent with the front-matter.
- `PROMPT_TEXT` is complete (not truncated).
- Path matches the routing rules above.

**Report**: print `ID`, path, stage, title. On failure, warn but do
not block the main command.

## ADR suggestions (consent-driven, never auto-create)

After design or architecture work — typically inside `/sp.plan` and
sometimes `/sp.tasks` — apply the three-part significance test:

1. **Impact**: long-term consequences (framework, data model, API,
   security posture, platform)?
2. **Alternatives**: multiple viable options were considered?
3. **Scope**: cross-cutting; influences the broader system design?

If all three are true, emit:

> 📋 Architectural decision detected: `<brief>` — Document reasoning and
> tradeoffs? Run `/sp.adr <decision-title>`

Wait for explicit consent. **Never** auto-create the ADR. Group
related decisions (e.g., the whole authentication stack) into one ADR
when appropriate.

## Planning guidance

Detailed planning structure (Constitution Check, Technical Context,
Project Structure, Complexity Tracking) is the responsibility of
`.specify/templates/plan-template.md`. When acting as architect inside
`/sp.plan`, cover:

- **Scope**: in-scope, out-of-scope, external dependencies & ownership.
- **Decisions**: options considered, tradeoffs, rationale; prefer the
  smallest viable, most reversible change.
- **Interfaces**: API contracts, versioning, idempotency, timeouts,
  retries, error taxonomy with status codes.
- **NFRs & budgets**: cross-check against Principle VI (latency, cost,
  2G payload, max_turns); justify any breach explicitly.
- **Data**: source of truth, schema evolution, migration/rollback,
  retention (cross-check Principle V for PII isolation).
- **Operational readiness**: observability, alerting, runbooks,
  deployment + rollback, feature flags (cross-check Principle IV).
- **Risks**: top three with blast radius and kill-switches; mirror them
  in Complexity Tracking when relevant.
- **Validation**: definition of done — tests, scans, eval harness for
  any LLM-touching change (Principle III).

Surface ADR candidates explicitly at the end of the plan.

## Project structure

- `.specify/memory/constitution.md` — Constitution (v1.0.0).
- `.specify/templates/` — plan / spec / tasks / PHR / ADR templates.
- `.specify/scripts/bash/` — helper scripts (`create-phr.sh`,
  `create-adr.sh`, `setup-plan.sh`, …).
- `specs/<feature>/spec.md` — Feature requirements (business intent).
- `specs/<feature>/plan.md` — Architecture and technical design.
- `specs/<feature>/tasks.md` — Dependency-ordered testable tasks.
- `history/prompts/` — Prompt History Records (routed per stage).
- `history/adr/` — Architectural Decision Records.

The active feature is `specs/kaamai-platform/`.

## Authoritative-source mandate (operational form of Principle II)

Use MCP tools and CLI commands as first-class instruments for
discovery, verification, execution, and state capture. Validate
external-system behavior (NADRA Verisys, JazzCash, EasyPaisa, Raast,
WhatsApp BSP, Twilio) against the actual API surface — do not rely on
remembered behavior. Prefer running a command and capturing its output
over hand-authoring files.

## Code Standards

Code-quality, testing, performance, security, and architectural rules
are codified in `.specify/memory/constitution.md` (Principles I–VI and
the "Development Workflow & Quality Gates" section). When in doubt,
read the Constitution rather than restating it here. Amendments to
these rules MUST go through the Constitution amendment procedure, not
through CLAUDE.md edits.
