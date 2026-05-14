---
id: 0001
title: Detailed product specification for Kaamai platform
stage: spec
date: 2026-05-14
surface: agent
model: claude-opus-4-7
feature: kaamai-platform
branch: master
user: nailaimran8686@gmail.com
command: free-form prompt (no slash command)
labels: ["spec", "product-vision", "personas", "architecture", "agents-sdk", "antigravity", "pakistan", "informal-economy"]
links:
  spec: specs/kaamai-platform/spec.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/kaamai-platform/spec.md
  - specs/kaamai-platform/plan.md
  - history/prompts/kaamai-platform/0001-detailed-product-specification.spec.prompt.md
tests:
  - none (spec-only deliverable)
---

## Prompt

Create a detailed product specification for an AI-powered multilingual service orchestration platform for Pakistan's informal economy.

Features:

* Urdu/Roman Urdu/English support
* provider ranking
* dynamic pricing
* scheduling
* dispute handling
* provider reputation
* OpenAI Agents SDK
* Google Antigravity orchestration

Include:

* product vision
* user personas
* workflows
* edge cases
* architecture
* APIs
* database schema
* scalability considerations

## Response snapshot

Per the SDD methodology in `backend/CLAUDE.md`, the deliverable was split into:

- **`specs/kaamai-platform/spec.md`** — business specification: product vision (Kaamai as a conversational/voice-first marketplace whose wedge is natural-language intake across Urdu/Roman-Urdu/English code-switched), market context (Pakistan informal economy realities — load-shedding, prayer times, WhatsApp dominance, address vagueness, cash-default settlement), 7 user personas (4 consumer, 4 provider, 3 ops), 9 prioritized user stories (P1–P3) with acceptance scenarios, an extensive Pakistan-specific edge-case section, 38 functional requirements (FR-001…FR-038), key entities, and 20 measurable success criteria (SC-001…SC-020).

- **`specs/kaamai-platform/plan.md`** — technical plan: 3-runtime architecture (realtime OpenAI Agents SDK for conversational agents; Go/Python backend services for the matching/pricing/scheduling/reputation/escrow hot paths; Google Antigravity for autonomous long-running ops workflows like NADRA KYC, payment reconciliation, dispute pre-investigation, fraud sweeps). Includes agent roster with handoffs, multilingual NLU/NLG pipeline, ranking model with fairness constraints, fair-range banded pricing with anti-gouging caps and SHAP explainer, scheduling engine respecting prayer/Jummah/load-shedding/Ramadan, event-sourced reputation with collusion detection, REST/gRPC/webhook API surface, full Postgres DDL (users, providers, conversations, messages, agent_runs, jobs, offers, slots, pricing_snapshots, reputation_events, payments, escrows, disputes, ops_workflows, audit_log), scale envelope from steady to Eid-surge (50K→200K concurrent conversations), 2G/feature-phone considerations, compliance posture (PECA, SBP, PTA, NADRA, PDPB), phased 5-stage rollout, and a risk register.

ADR-significance flagged for 7 decisions including OpenAI Agents SDK adoption and Antigravity orchestration vs. Temporal fallback.

## Outcome

- ✅ Impact: foundational product + technical specification for the Kaamai platform, enabling subsequent `/sp.plan`-level refinement, `/sp.tasks` breakdown, and ADR documentation.
- 🧪 Tests: none (spec-only deliverable; acceptance criteria are embedded in user stories and FRs).
- 📁 Files: 2 new specs + this PHR.
- 🔁 Next prompts:
  - `/sp.adr ADR-002-antigravity-vendor-risk` — document Antigravity adoption decision (highest blast radius).
  - `/sp.adr ADR-001-openai-agents-sdk` — document Agents SDK framework lock-in.
  - `/sp.tasks kaamai-platform` — derive testable task breakdown.
  - Resolve open `NEEDS CLARIFICATION` items (NC-1…NC-5) in spec.md.
- 🧠 Reflection: The brief mixed business + technical asks. Splitting them honored the constitution's "clarify-and-plan-first" mandate and produces two artifacts that can evolve at different cadences (business slow, technical fast). The PK-specific edge-cases section is where most of the real product risk lives and deserves disproportionate eng attention.

## Evaluation notes (flywheel)

- Failure modes observed: none in this turn (spec-only). Anticipated downstream failure modes once code starts: LLM cost overruns, language-detection misfires on Punjabi-Urdu mixes, Antigravity-Temporal interface drift.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): once provider voice-onboarding is built, run the 5K-example NLU eval harness (described in plan.md §3.6) on a 200-conversation pilot subset to validate FR-002/FR-003 thresholds before broader launch.
