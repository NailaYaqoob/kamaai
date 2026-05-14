<!--
SYNC IMPACT REPORT
==================
Version change: (uninitialized template) → 1.0.0  [MAJOR — initial ratification]

Rationale for MAJOR bump: This is the first concrete adoption of the
Kaamai constitution. All template placeholders are replaced with
governing rules, so prior (placeholder) state is superseded entirely.

Renamed principles (template slot → final name):
  - [PRINCIPLE_1_NAME] → I. Pakistan-First, Language-First
  - [PRINCIPLE_2_NAME] → II. Spec-Driven Development (NON-NEGOTIABLE)
  - [PRINCIPLE_3_NAME] → III. Test-First & Eval-Gated AI
  - [PRINCIPLE_4_NAME] → IV. Observability & Auditability
  - [PRINCIPLE_5_NAME] → V. Trust, Safety & Fairness (NON-NEGOTIABLE)
  - [PRINCIPLE_6_NAME] → VI. Cost, Latency & Resilience Budgets

Added sections:
  - "Pakistan Regulatory & Infrastructural Constraints" (replaces SECTION_2)
  - "Development Workflow & Quality Gates" (replaces SECTION_3)

Removed sections: None (template-only placeholders replaced in place).

Templates / runtime guidance — propagation status:
  ✅ .specify/templates/plan-template.md — Constitution Check slot is
     declarative; no rewrite needed. Plan authors MUST evaluate gates I–VI
     for every new feature. See note "Plan authors: see Constitution gates".
  ✅ .specify/templates/spec-template.md — Spec contract aligns with
     Principle II (testable acceptance criteria, measurable success criteria,
     prioritized user stories). No structural change required.
  ✅ .specify/templates/tasks-template.md — Task categories already cover
     setup, foundational, per-story (P1/P2/P3), and polish; aligns with
     Principle II (smallest viable change per story) and III (test phase
     before impl). No structural change required.
  ✅ CLAUDE.md (runtime guidance) — already references the constitution
     for code-quality standards. No rewrite required; this constitution
     fulfills that reference.
  ⚠ .specify/templates/commands/*.md — directory not present in this
     checkout; if future agent surfaces add command files, they MUST be
     audited for stale references at that time.
  ⚠ docs/quickstart.md, README.md — not present in this checkout; if
     added, they MUST reference this constitution's Principle VI budgets
     and Principle V trust rules.

Deferred / TODO items: None. Ratification date is the same as today's date
(2026-05-14) because this is the initial adoption.
-->

# Kaamai Constitution

## Core Principles

### I. Pakistan-First, Language-First

Every user-facing surface MUST natively accept and respond in Urdu (script),
Roman Urdu, English, and code-mixed combinations of these registers. The
default response register MUST match the customer's most recent input
register; the platform MUST NOT auto-switch to English as a fallback.
Pakistan-specific operational realities — prayer windows (Fajr, Asr,
Maghrib, Isha), Jummah (Fri 12:30–14:00 local), Ramadan Sehri/Iftar shifts,
load-shedding by feeder, feature-phone-only providers, WhatsApp's 24-hour
re-engagement window, address vagueness, bargaining culture, and 2G
network conditions — are first-class constraints, not edge cases.

**Rationale**: The product wedge is conversational, voice-first access
for users that existing app-based marketplaces exclude. A feature that
works only on a smartphone-native English-speaking user is a feature
that cannot ship.

**Enforcement**:
- Every consumer-visible flow MUST be exercisable end-to-end via WhatsApp
  text, WhatsApp voice, IVR, and SMS — not just web/PWA.
- Critical-path payloads on 2G channels MUST stay ≤30 KB per turn.
- All agent system prompts MUST be parameterized by detected language
  register; outputs MUST be register-classified before send.
- Prayer-time, Jummah, Ramadan, and load-shedding awareness MUST be
  encoded in shared policy modules (`backend/shared/policies/`), never
  inlined per feature.

### II. Spec-Driven Development (NON-NEGOTIABLE)

Every non-trivial change MUST flow through the SDD pipeline:
`spec.md` → `plan.md` → `tasks.md` → implementation. Business intent
(spec) is kept separate from technical design (plan). Specs MUST contain
prioritized user stories (P1/P2/P3…), independently testable acceptance
scenarios, and measurable success criteria (SC-*). Plans MUST cite
existing code with `start:end:path` references and propose new code in
fenced blocks. Architecturally significant decisions (impact + viable
alternatives + cross-cutting scope) MUST be surfaced as ADR suggestions
and recorded in `history/adr/` only with explicit user consent.

**Knowledge capture**: A Prompt History Record (PHR) MUST be created
after every user prompt that drives implementation, planning, debugging,
spec/plan/task creation, or any multi-step workflow. PHRs are routed
under `history/prompts/` per stage (constitution / `<feature>` / general).
The full user input is recorded verbatim — never truncated.

**Rationale**: SDD with PHRs gives this project a traceable lineage
from intent → spec → plan → tasks → code → review, which is required
for compliance (PECA, SBP audit), for AI flywheel evals, and for a team
that will scale beyond the founding engineers.

**Enforcement**:
- A plan or spec without testable acceptance criteria MUST be rejected
  at review.
- Direct-to-implementation changes are allowed ONLY for trivial work
  (typo fixes, dependency bumps, single-line bug fixes); anything beyond
  that requires the SDD trail.
- PHR creation is mandatory; only `/sp.phr` itself is exempt.
- The "Authoritative Source Mandate" applies: agents MUST verify facts
  through MCP tools or CLI commands rather than relying on internal
  knowledge for code, data, or contract claims.

### III. Test-First & Eval-Gated AI

Deterministic code (services, ranker, pricing model wrapper, payments,
scheduling, gateways) follows TDD: failing test written → user
approval → red → green → refactor. Tests are organized as `contract/`,
`integration/`, `unit/`, and `eval/` and live alongside the code.

LLM-touching changes — prompt edits, model swaps, agent additions,
guardrail changes, tool-set changes — MUST additionally pass:
1. The labeled `eval/` harness (target: the 5K-example real-world set),
   meeting category-specific score thresholds.
2. Golden-conversation regression (50 PII-scrubbed real conversations);
   any diff is human-reviewed before merge.
3. Canary rollout: 1% → 10% → 100% traffic, with automatic rollback on
   regression in dispute rate, completion rate, or guardrail-trip rate.

**Rationale**: LLM behavior is non-deterministic; conventional unit
tests do not catch its failure modes. Eval-gated rollout is the
production discipline that converts probabilistic systems into
shippable software.

**Enforcement**:
- CI MUST run `pytest` (Python), `go test` (Go), `vitest` (TS), and the
  `eval/` harness on every PR that touches `services/` or
  `ops-workflows/`.
- A prompt change without an accompanying eval result MUST be rejected.
- Rollouts MUST be reversible within 5 minutes via prompt-version pin.

### IV. Observability & Auditability

Every AI agent decision MUST be logged with: inputs, normalized inputs,
detected language, model + prompt version, tool calls, cost, latency,
guardrail trips, and the final output. These records MUST be retained
for ≥3 years for auditability (FR-036) and longer where regulator
(SBP/FBR/PECA) retention rules apply.

Every service MUST emit RED metrics (Rate, Errors, Duration) plus
saturation; structured JSON logs with PII redaction on the log path;
and OpenTelemetry traces correlated across the gateway → agent runtime
→ tools → DB. Every long-running ops workflow MUST emit checkpoint
events; each checkpoint MUST be resumable.

**Rationale**: We are operating a marketplace where money moves, where
disputes are mediated by AI, and where a regulator can ask "why did
your system decide X for citizen Y on date Z?". Auditability is not a
nice-to-have.

**Enforcement**:
- A service merged without RED metrics + traces + structured logs MUST
  be blocked at code review.
- The cost dashboard (per-conversation, per-job, per-agent LLM cost)
  MUST alert at 80% of monthly budget.
- Agent decisions on disputes MUST be reversible by a human within
  7 days (FR-021); the audit trail makes this enforceable.

### V. Trust, Safety & Fairness (NON-NEGOTIABLE)

The following rules are inviolable and supersede any product or
performance objective.

- **No protected-attribute signals**: biradari, sect, caste, ethnicity,
  political affiliation, and language-of-origin MUST NEVER be used as
  ranking inputs, ranking outputs, pricing inputs, or matching inputs —
  even if such data exists in source records. Training data MUST be
  scrubbed of these features before model ingestion.
- **Human-in-the-loop for high-stakes**: AI MUST NOT auto-decide
  disputes involving bodily injury, property damage > PKR 10,000, any
  reported criminal conduct, female-safety incidents, or underage
  parties. These MUST escalate to a human ops agent with a
  decision-ready brief within the platform SLO.
- **PII isolation**: CNIC images, NADRA Verisys responses, biometric
  captures, and other raw identity payloads MUST live in a separately-
  keyed, separately-IAM'd object store; access MUST require a signed
  token issued by `identity-service` and MUST be row-audited.
- **Anti-gouging**: Quoted prices MUST stay within the model's price
  band; band ceilings MUST stay ≤1.8× the trailing 90-day median for
  `{category, city-zone}` (≤2.5× for declared-emergency categories).
  An LLM that emits a price outside the band MUST be rejected by the
  pricing-band guardrail and re-generated.
- **No secrets in code**: API keys, NADRA credentials, BSP tokens,
  payment-rail keys, and KMS keys MUST be loaded from environment
  configuration backed by Vault/SOPS. Hardcoded secrets MUST fail CI.
- **Fairness budgets**: Quarterly bias audits MUST verify that
  same-skill providers see allocation parity within ±5%; Gini of job
  allocation among same-tier providers MUST NOT exceed 0.45.

**Rationale**: This is a marketplace operating in a context where
group-identity signals correlate with outcomes but encoding them would
produce a discriminatory system, where regulatory and reputational
blast radius from a single safety incident is catastrophic, and where
trust is the platform's compounding asset.

**Enforcement**: Violations of this principle MUST block release; they
cannot be waived by Complexity Tracking justification.

### VI. Cost, Latency & Resilience Budgets

Every user-facing turn operates under hard budgets:

| Budget                            | Limit                                |
|-----------------------------------|--------------------------------------|
| Total turn latency (p95)          | ≤3.0 s (incl. LLM)                   |
| Matching gRPC (p95)               | ≤300 ms                              |
| Pricing gRPC (p95)                | ≤150 ms                              |
| Scheduling gRPC (p95)             | ≤250 ms                              |
| 2G turn payload (critical paths)  | ≤30 KB                               |
| LLM cost per completed job        | ≤PKR 25                              |
| Agent turns per conversation      | ≤5 before mandatory human handover   |
| Per-conversation token budget     | Enforced as guardrail tripwire       |

The system MUST gracefully degrade when an LLM provider is impaired:
language detection and template-response paths stay live; intake falls
back to rules-based flows for the top-10 categories; surge mode drops
the explore budget to zero. Cost runaway MUST terminate the conversation
with apology + human handover, not silently bill.

**Rationale**: These numbers protect unit economics in a market where
the median ticket is small (~PKR 1,500–3,000) and customers are on
expensive prepaid data plans. Missing them is a product failure even
if every feature technically works.

**Enforcement**:
- A change that breaches a latency or cost budget on a release-blocking
  benchmark MUST be reverted or accompanied by a justified Complexity
  Tracking entry (see Governance).
- Per-conversation token-budget tripwires MUST be implemented as
  Agents SDK guardrails, not advisory.

## Pakistan Regulatory & Infrastructural Constraints

The platform operates inside the following non-negotiable regulatory and
infrastructural envelope. Architectural choices MUST be compatible with
these constraints at every release.

- **PECA 2016 (Prevention of Electronic Crimes Act)**: communication
  records MUST be retained per applicable rules; lawful-intercept
  readiness MUST be documented per release; surveillance access MUST be
  audited.
- **State Bank of Pakistan (SBP)**: digital wallet flows are pass-
  through to licensed PSPs (JazzCash, EasyPaisa) and Raast (via a
  licensed PSO). Kaamai MUST NOT operate as a PSP/PSO. Escrow ledgers
  MUST be auditable and reconcilable against rail statements daily.
- **PTA (Pakistan Telecommunication Authority)**: VoIP/voice egress
  MUST route through a PTA-licensed peer; SMS MUST go via a licensed
  aggregator (Jazz/Telenor).
- **NADRA**: Verisys access MUST be via a licensed aggregator. CNIC
  imagery MUST NEVER leave the PII bucket; downstream services receive
  only verification verdicts and signed assertions.
- **Personal Data Protection Bill** (when enacted, posture today
  anticipates it): PII encrypted at rest (KMS-backed) and in transit
  (TLS 1.3 minimum); purpose limitation; documented retention schedules;
  right-to-erasure via pseudonymization (financial records retained per
  regulator).
- **Data residency**: PII MUST be encrypted such that data leaving
  Pakistan-resident colo or `asia-south1` boundaries is unreadable
  without keys held inside that boundary.
- **Connectivity**: 2G must remain a supported channel for IVR/SMS
  user flows for the lifetime of the product.

## Development Workflow & Quality Gates

All code changes flow through the following workflow. Steps are
mandatory unless explicitly marked optional.

1. **Spec → Plan → Tasks → Implementation** (Principle II). Trivial
   changes (typo, single-line bugfix, dep bump) may go directly to
   implementation; everything else requires the SDD trail.
2. **Branching**: feature work happens on a branch named `<feature-name>`
   (e.g., `kaamai-platform`). The constitution and SDD docs live on the
   feature branch alongside the code they describe.
3. **Smallest viable diff**: unrelated refactors MUST NOT be folded
   into a feature PR. If cleanup is warranted, it ships as its own PR.
4. **Code references**: modified or inspected files MUST be cited as
   `start:end:path` in plan/PR descriptions; new code proposals MUST be
   in fenced blocks.
5. **CI gates** (all MUST pass):
   - Lint + format (ruff, black, gofmt, eslint/prettier).
   - Type check (mypy/pyright, go vet, tsc).
   - Unit tests (pytest, go test, vitest).
   - Contract tests (`tests/contract/`).
   - Integration tests (`tests/integration/`) for any service-touching
     change.
   - Eval harness (`tests/eval/`) for any LLM-touching change.
   - Secret scan; SBOM check; image vulnerability scan.
6. **Code review**: at least one reviewer; reviewers MUST verify
   compliance with Principles I–VI and flag Complexity Tracking
   entries that lack adequate justification.
7. **Rollouts**: non-LLM services use blue/green or rolling deploys
   with automated health checks. LLM-touching changes use the canary
   schedule from Principle III with prompt-version pin rollback.
8. **ADR consent flow**: when a plan or task surfaces an architecturally
   significant decision (impact + viable alternatives + cross-cutting),
   the agent MUST emit the prescribed ADR suggestion line and wait for
   user consent before creating an ADR. ADRs MUST NEVER be auto-created.
9. **Human-as-tool**: when intent is ambiguous, when dependencies
   surface that aren't in the spec, when multiple valid architectures
   exist with significant tradeoffs, or at completion checkpoints,
   the agent MUST ask 2–3 targeted clarifying questions rather than
   guess.
10. **Authoritative-source mandate**: code that calls external systems
    (NADRA, JazzCash, EasyPaisa, Raast, WhatsApp BSP, Twilio) MUST be
    validated against the actual API surface via MCP tools or CLI
    interactions, not against assumed/remembered behavior.

## Governance

This constitution supersedes all other practices. In any conflict
between this document and a CLAUDE.md guideline, plan-template gate,
or informal convention, the constitution wins.

**Amendment procedure**:
1. Proposer opens a PR that edits `.specify/memory/constitution.md`,
   prepending an updated Sync Impact Report.
2. The PR description MUST justify the version bump per the
   semantic-versioning rules below.
3. Templates and runtime guidance documents flagged in the Sync Impact
   Report MUST be updated in the same PR (or have follow-up issues
   linked and dated).
4. Approval requires at least one maintainer review and explicit user
   consent on any ADR suggestions surfaced by the amendment.

**Versioning policy**:
- **MAJOR**: backward-incompatible governance change, principle removal,
  or principle redefinition that invalidates prior decisions.
- **MINOR**: new principle or new mandatory section added; material
  expansion of an existing principle's scope or rule set.
- **PATCH**: clarifications, wording fixes, typo corrections, or
  non-semantic refinements that do not change what is permitted or
  required.

**Compliance review**: at every release candidate, the release lead
MUST attest that the candidate complies with Principles I–VI and the
Pakistan Regulatory & Infrastructural Constraints. A non-compliant
release candidate MUST NOT be promoted; the blocker is logged in
Complexity Tracking on the originating plan.

**Complexity Tracking**: when a feature must violate a non-blocking
rule (e.g., introduce a third primary language runtime, or temporarily
exceed a latency budget on a non-critical path), the violation MUST be
recorded in the plan's Complexity Tracking table with: violation, why
needed, simpler alternative rejected because. Principle V (Trust,
Safety & Fairness) violations CANNOT be tracked away; they MUST be
fixed before release.

**Runtime development guidance**: agent-runtime guidance lives in
`CLAUDE.md` (project root) and in agent-native command files where
present. Those documents MUST reference this constitution rather than
restating its rules.

**Version**: 1.0.0 | **Ratified**: 2026-05-14 | **Last Amended**: 2026-05-14
