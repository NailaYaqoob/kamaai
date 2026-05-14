# Implementation Plan: Kaamai Platform

**Branch**: `kaamai-platform` | **Date**: 2026-05-14 | **Spec**: ./spec.md
**Input**: Feature specification from `specs/kaamai-platform/spec.md`

---

## Summary

Kaamai is a conversational, voice-first services marketplace for Pakistan's informal economy. The system has three concentric runtimes:

1. **Realtime conversational agents** (OpenAI Agents SDK) — sub-second, customer- and provider-facing. Intake, classification, pricing, matching, scheduling, dispute mediation. Stateless per-turn, session-scoped state in Redis, durable state in Postgres.
2. **Backend services** (Python FastAPI + Go for hot paths) — REST + WebSocket APIs, the matching engine, pricing service, scheduling engine, reputation service, escrow/payment service, messaging gateway (WhatsApp/SMS/IVR fan-in/fan-out).
3. **Autonomous operations workflows** (Google Antigravity orchestration) — long-running, multi-step background agents that own ops: KYC/NADRA verification, fraud and collusion sweeps, dispute pre-investigation, payment reconciliation across JazzCash/EasyPaisa/Raast, payout batching, taxonomy expansion, market-rate ingestion, supply gap reports.

The data plane is Postgres (OLTP) + Redis (sessions, queues, rate limits) + Kafka (event bus) + OpenSearch (search & ops dashboards) + ClickHouse (analytics & ranking-feature store) + S3-compatible object storage (recordings, CNIC, before/after photos).

The platform is built **conversation-first**: a Conversation is the primary user-facing object; Job, Offer, Escrow, etc. are derived state. This makes WhatsApp/IVR/SMS first-class, not bolted-on.

---

## Technical Context

| Dimension                  | Choice                                                                                            |
|----------------------------|---------------------------------------------------------------------------------------------------|
| Language/Version           | Python 3.12 (services & agents); Go 1.22 (matching engine, gateways); TypeScript 5.x (web).        |
| Primary Dependencies       | OpenAI Agents SDK 0.x; FastAPI; Pydantic 2; SQLAlchemy 2; gRPC; Kafka (Redpanda OSS); Redis 7.    |
| LLMs                       | GPT-4o (intake, mediation); GPT-4o-mini (classification, normalization); Whisper-large (ASR); local Urdu-tuned fast-text for routing; embedding: `text-embedding-3-large`. |
| Voice                      | Twilio Programmable Voice (PK numbers via local PTA-licensed peer); fallback ElevenLabs TTS Urdu.  |
| Messaging                  | WhatsApp Business API (Cloud or BSP — likely 360dialog or Infobip for PK); SMS via Jazz/Telenor aggregators. |
| Storage                    | PostgreSQL 16 (primary); Redis 7 (cache, sessions, queues); ClickHouse (analytics, feature store); OpenSearch (search). |
| Object Storage             | Cloudflare R2 / Wasabi (cost) with regional caching in PK colo for hot media.                     |
| Orchestration              | Google Antigravity for autonomous ops workflows; Temporal as fallback/escape hatch (see Risks).    |
| Identity                   | NADRA Verisys (via licensed aggregator); phone OTP; WhatsApp-OTP.                                  |
| Payments                   | JazzCash & EasyPaisa merchant APIs; Raast P2M (via SBP-licensed PSO); 1Link card; cash with QR receipts. |
| Geo                        | Mapbox + Google Plus Codes + custom Pakistan PoI dataset (mosques, markets, addas, bazaars).      |
| Testing                    | pytest, vitest, playwright; an in-house "language pack" evaluation harness with 5K labeled real-world examples. |
| Target Platform            | Linux (Kubernetes); WhatsApp/SMS/IVR for users; Android-light PWA for customers; provider WhatsApp + SMS + IVR + lightweight PWA. |
| Project Type               | Web + mobile-light (PWA), but the primary surface is conversational.                              |
| Performance Goals          | 50K concurrent conversations; 10K jobs/hr at peak; p95 turn-latency 3s including LLM; matching p95 ≤300ms. |
| Constraints                | 2G-tolerant (≤30KB/turn on critical paths); LLM cost ≤PKR 25 per completed job; PII separation.   |
| Scale/Scope                | 15K active providers, 500K MAU customers by month 18; 7 cities phase 1.                           |

---

## Constitution Check

*Gates from `.specify/memory/constitution.md`* — (will be re-evaluated when constitution exists; current draft heuristics below.)

- ✅ Smallest viable change per phase: the rollout in §15 ships P1 user stories before P2/P3.
- ✅ Clarify-and-plan-first separation: business in spec.md, technical here.
- ✅ Cite existing code with references: N/A — greenfield. New code lives at paths shown in §3.
- ⚠ Authoritative Source Mandate: must wire MCP tools for NADRA, JazzCash, EasyPaisa, Raast, WhatsApp BSP — see §11.
- ⚠ No hardcoded secrets: enforce SOPS-encrypted `.env` per environment; secret rotation via Vault.

---

## 1. Project Structure

### Repository layout

```text
kaamai/
├── backend/
│   ├── services/
│   │   ├── intake/                  # OpenAI Agents SDK app: intake + classification
│   │   ├── matching/                # Go: ranker, candidate gen, dispatch
│   │   ├── pricing/                 # Python: feature pipeline + model + explainer agent
│   │   ├── scheduling/              # Python: calendar, prayer windows, load-shedding
│   │   ├── dispute/                 # OpenAI Agents SDK: dispute mediator
│   │   ├── reputation/              # Python: event-sourced reputation + anti-abuse
│   │   ├── messaging/               # Go: WhatsApp/SMS/IVR gateway fan-in/fan-out
│   │   ├── voice/                   # Python: Twilio + Whisper + agent voice loop
│   │   ├── payments/                # Python: JazzCash/EasyPaisa/Raast adapters + escrow
│   │   ├── identity/                # Python: NADRA, phone OTP, biometric
│   │   └── core-api/                # FastAPI: REST + WebSocket for web/PWA
│   ├── ops-workflows/               # Antigravity workflow definitions
│   │   ├── kyc/
│   │   ├── reconciliation/
│   │   ├── payouts/
│   │   ├── dispute-investigation/
│   │   └── trust-and-safety/
│   ├── shared/
│   │   ├── domain/                  # Domain models, value objects
│   │   ├── events/                  # Avro/Protobuf event schemas
│   │   ├── policies/                # Cross-cutting policies (anti-gouging, prayer windows)
│   │   └── i18n/                    # Urdu/Roman-Urdu/English language packs
│   ├── tests/
│   │   ├── contract/                # API contract tests
│   │   ├── integration/             # End-to-end conversational tests
│   │   ├── unit/
│   │   └── eval/                    # LLM eval harness (5K labeled examples)
│   ├── infra/
│   │   ├── k8s/
│   │   ├── terraform/
│   │   └── dbt/                     # Analytics models
│   └── docs/
├── web/                             # Next.js PWA (customer + provider lite)
├── mobile-light/                    # Capacitor wrapper around web for Android-light
└── specs/                           # /sp.spec, /sp.plan outputs
```

**Structure Decision**: Polyrepo-of-services inside a monorepo. Go for latency-critical edges (matching, gateways); Python for everything LLM-touching; TypeScript for web. Antigravity workflows live as code in `ops-workflows/` with the same review/test/CI flow as services.

---

## 2. Architecture Overview

```text
                       ┌─────────────────────────────────────┐
                       │   User channels                     │
                       │   WhatsApp · IVR/SMS · Web PWA      │
                       └──────────────┬──────────────────────┘
                                      │
                              ┌───────▼────────┐
                              │  messaging-gw  │  ◄── Twilio, 360dialog, Jazz SMS
                              │  (Go, gRPC)    │
                              └───────┬────────┘
                                      │  events: message.received
                                      ▼
        ┌──────────────────────────────────────────────────────────────┐
        │                  Realtime agent runtime                      │
        │  ┌──────────────┐  ┌──────────────┐  ┌──────────────────┐    │
        │  │ Intake Agent │─▶│ Classifier   │─▶│ Pricing Agent    │    │
        │  └──────┬───────┘  └──────────────┘  └────────┬─────────┘    │
        │         │ handoffs                              │             │
        │         ▼                                       ▼             │
        │  ┌──────────────┐                       ┌──────────────────┐  │
        │  │ Match Agent  │ ◄── calls Go ranker ──│ Schedule Agent   │  │
        │  └──────┬───────┘                       └──────────────────┘  │
        │         │                                                     │
        │         ▼ handoff if dispute                                  │
        │  ┌──────────────┐                                             │
        │  │ Dispute Agent│                                             │
        │  └──────────────┘    Agents SDK: Sessions, Tools, Guardrails  │
        └────────────────────────┬─────────────────────────────────────┘
                                 │ persistent state
                                 ▼
              ┌──────────────────────────────────────────┐
              │  Core data plane                         │
              │  Postgres · Redis · Kafka · ClickHouse   │
              │  OpenSearch · S3-compatible              │
              └────────────────┬─────────────────────────┘
                               │ events
                               ▼
              ┌──────────────────────────────────────────┐
              │  Antigravity Ops Workflows               │
              │  (autonomous, long-running)              │
              │  KYC · Reconciliation · Payouts · T&S    │
              │  Dispute pre-investigation · Surge mgmt  │
              └──────────────────────────────────────────┘
```

**Why this split**:

- Realtime agents must be cheap, fast, and observable per-turn. The Agents SDK gives clean handoffs, tracing, and guardrails out of the box.
- The matching ranker is a hot path (called inside every job creation and re-offer) and lives in Go for sub-100ms p99.
- Antigravity workflows do the heavy, slow, multi-day work where browser automation, multi-system reconciliation, and persistent stateful agents pay off. They are not on the user's critical path.

---

## 3. AI / Agent Architecture (OpenAI Agents SDK)

Realtime agents are implemented using the OpenAI Agents SDK (`from agents import Agent, Runner, handoff, function_tool, ...`). Each agent has a single responsibility; the SDK's **handoff** mechanism routes between them declaratively.

### 3.1 Agent roster

| Agent              | Model         | Primary tools                                                             | Hands off to                            |
|--------------------|---------------|---------------------------------------------------------------------------|-----------------------------------------|
| **Router**         | gpt-4o-mini   | `detect_language`, `classify_intent`                                      | Intake, Provider, Dispute, Support      |
| **Intake**         | gpt-4o        | `lookup_household`, `geocode`, `propose_category`, `clarify`              | Pricing, Match                          |
| **Pricing**        | gpt-4o-mini   | `quote_band(category, zone, time)`, `explain_band`                        | Match                                   |
| **Match**          | gpt-4o-mini   | `rank_providers(job)`, `offer_to(provider_id)`, `escalate_to_ops`         | Schedule                                |
| **Schedule**       | gpt-4o-mini   | `propose_slots(constraints)`, `confirm_slot`, `reschedule`                | (terminal for booking)                  |
| **Provider**       | gpt-4o-mini   | `present_offer`, `accept_offer`, `counter_offer`, `report_arrival`        | Schedule                                |
| **Dispute**        | gpt-4o        | `build_case_file`, `decide(case)`, `escalate_to_human`                    | Support (humans)                        |
| **Onboard-Voice**  | gpt-4o realtime | `read_cnic_via_ocr`, `voice_capture`, `categorize_skills`               | Provider                                |
| **Explainer**      | gpt-4o-mini   | `explain_price`, `explain_match`, `explain_decision`                      | (terminal, returns to caller)           |

### 3.2 Conversational loop (intake → matched offer)

```python
# services/intake/agents.py  (sketch)
from agents import Agent, Runner, handoff, function_tool, RunContextWrapper, input_guardrail

@function_tool
async def classify_intent(ctx: RunContextWrapper[Conv], text: str) -> Intent:
    return await intent_svc.classify(text, ctx.context.lang)

@function_tool
async def lookup_household(ctx: RunContextWrapper[Conv]) -> list[Household]:
    return await household_repo.for_user(ctx.context.user_id)

@function_tool
async def quote_band(ctx, category: str, sub_category: str, zone: str, when: datetime) -> PriceBand:
    return await pricing_client.quote(category, sub_category, zone, when)

@function_tool
async def rank_providers(ctx, job: JobDraft, k: int = 5) -> list[Provider]:
    return await matching_grpc.rank(job, k=k)

@input_guardrail
async def language_and_safety(ctx, agent, user_input: str) -> GuardrailFunctionOutput:
    # block illegal / unsafe categories early; detect & set language register
    detect = await lang_svc.detect(user_input)
    ctx.context.lang = detect.lang
    blocked = await safety_svc.is_blocked(user_input)
    return GuardrailFunctionOutput(
        output_info={"lang": detect.lang},
        tripwire_triggered=blocked,
    )

intake_agent = Agent[Conv](
    name="Intake",
    model="gpt-4o",
    instructions=INTAKE_INSTRUCTIONS,   # see §3.4 — language-aware system prompt
    tools=[classify_intent, lookup_household, quote_band, geocode_tool],
    handoffs=[handoff(match_agent), handoff(schedule_agent)],
    input_guardrails=[language_and_safety],
)

match_agent = Agent[Conv](
    name="Match",
    model="gpt-4o-mini",
    instructions=MATCH_INSTRUCTIONS,
    tools=[rank_providers, offer_to_tool, escalate_to_ops_tool],
    handoffs=[handoff(schedule_agent)],
)

async def handle_inbound_message(msg: InboundMessage):
    conv = await Conversation.resume_or_start(msg.user_id, channel=msg.channel)
    result = await Runner.run(
        starting_agent=intake_agent,
        input=msg.text,
        context=conv,
        max_turns=5,  # enforces FR-004 (hard cap before human handover)
    )
    await Conversation.persist(conv, result)
    return result.final_output
```

### 3.3 Session and state

- **Session** is a `Conversation` row + an attached `AgentRun` stream. Resumes by `(user_id, channel)`.
- **Short-term memory**: last 20 turns kept in the Agents SDK session; older turns summarized into a `conversation_summary` slot.
- **Long-term memory**: `Household`, `JobHistory`, `ProviderRelationship` (the customer's previously-hired providers) are fetched via tools, not stuffed into the prompt.
- **Cost control**: `max_turns=5` per agent; per-conversation token budget enforced as a tripwire (terminate + human handover if exceeded).

### 3.4 Instructions: language-aware

Every agent's system prompt is parameterized by detected language register:

```
You are Kaamai's {role} agent. The customer is speaking {lang_register}
(one of: urdu-script, roman-urdu, english, urdu-english-mixed, punjabi-mixed).
Respond in the SAME register the customer most recently used. Do not switch
unless the customer switches first. Use natural Pakistani idiom. Never use
machine-translated Urdu — prefer English if uncertain. Numbers and place
names may stay in either script.

Do NOT mention biradari, sect, caste, ethnicity, or politics, even if the
user does. Steer the conversation to the job.

Hard rules:
- Ask at most 2 clarifying questions before producing a job draft.
- If, after 5 turns, the job is still ambiguous, hand off to a human via escalate_to_ops.
- Never quote a price outside the band returned by quote_band().
- Never disclose another customer's PII.
```

### 3.5 Guardrails

Implemented as Agents SDK `@input_guardrail` and `@output_guardrail`:

- **Language & safety** (input): detect blocked categories (illegal work, weapons, drugs); set `lang` slot.
- **PII redaction** (output): scrub CNIC fragments, other customer phone numbers.
- **Anti-gouging** (output, in Pricing/Match): assert the quoted price is within the band returned by the pricing service.
- **Cost ceiling** (input): if `conv.token_spend > budget`, tripwire → human handover.
- **Toxicity** (output): refuse if generated text is hostile to providers/customers.

### 3.6 Tracing & evaluation

- All `AgentRun`s are written to ClickHouse with: prompt, output, tool calls, model, tokens, latency, cost, lang, guardrail trips.
- Nightly **eval harness** replays a 5K-example labeled set across all agents on a regression rig. Failures gate the model/prompt rollout (canary 1% → 10% → 100%).
- "Golden conversations" — 50 real PII-scrubbed conversations — re-run on every prompt change; diff is human-reviewed.

---

## 4. Antigravity Orchestration (Operational Agent Workflows)

OpenAI Agents SDK is excellent in the loop with a user. It is *not* designed to drive 6-hour autonomous workflows that scrape 4 portals, reconcile 12,000 transactions, and email a daily report. That is **Antigravity's** territory — a Google-hosted autonomous-agent platform whose runtime can manage long-running browser, file-system, and tool sessions with persistent state, parallel sub-agents, and human-in-the-loop checkpoints.

We use it for everything **operational**, i.e., everything *not* in the user's per-second critical path.

### 4.1 Workflows

| Workflow                         | Trigger                                | What it does                                                                                                |
|----------------------------------|----------------------------------------|-------------------------------------------------------------------------------------------------------------|
| **KYC-Verification**             | Provider onboard event                 | Calls NADRA Verisys; if portal-only, drives the browser; runs face/voice match; on fail, opens a human review task with full evidence. |
| **Payment-Reconciliation**       | Daily 02:00 PKT                        | Pulls JazzCash/EasyPaisa/Raast/bank statements (some only via portal scrapes), matches against in-platform settlement records, flags exceptions. |
| **Payout-Sweep**                 | Daily 09:00 PKT                        | Computes T+1 provider payouts, batches by rail, submits, watches for failures, retries.                    |
| **Dispute-Pre-Investigation**    | Dispute raised                         | Assembles full evidence (chat, voice, GPS, photos, escrow, history), fingers contradictions, drafts a decision brief for the realtime Dispute agent or ops human. |
| **Trust-and-Safety-Sweep**       | Hourly                                 | Runs graph-anomaly on the rating graph; CNIC re-use checks; collusion-ring detection; quarantines flagged accounts. |
| **Market-Rate-Ingestion**        | Daily, plus event-driven for big shifts | Scrapes & queries public sources (Bykea, OLX, FindMyAdda category pages, local FB groups) for category baselines; merges with internal data to power the pricing model. |
| **Supply-Gap-Report**            | Weekly                                 | Identifies category × city × zone × time-window combinations where supply < demand; generates targeted provider acquisition campaigns. |
| **Surge-Capacity-Pre-Position**  | 14 days before each major demand event | Pre-positions capacity for Eid/wedding-season surges; messages providers about expected demand; adjusts price caps. |
| **CNIC-Verisys-Retry**           | Verification failure                   | Queues a retry with provider-facing voice agent asking for re-capture.                                      |

### 4.2 Design pattern

Each workflow is a declarative agent program:

```python
# ops-workflows/reconciliation/workflow.py  (sketch)
@antigravity.workflow(name="payment-reconciliation", schedule="0 2 * * *", timeout="3h")
async def reconciliation_workflow(ctx: WorkflowContext):
    async with ctx.checkpoint("fetch-statements"):
        # parallel sub-agents: one per rail
        jc, ep, raast, bank = await asyncio.gather(
            jazzcash_agent.fetch_statements(date=ctx.run_date),
            easypaisa_agent.fetch_statements(date=ctx.run_date),
            raast_agent.fetch_statements(date=ctx.run_date),
            bank_portal_agent.scrape_statements(date=ctx.run_date),  # browser-driving
        )

    async with ctx.checkpoint("match"):
        matches, exceptions = await reconciler.match(
            statements=[jc, ep, raast, bank],
            ledger=ctx.read_table("payments"),
        )

    async with ctx.checkpoint("resolve-exceptions"):
        for e in exceptions:
            try:
                resolution = await exception_resolver_agent.resolve(e)
                await ctx.apply_resolution(resolution)
            except NeedsHuman as nh:
                await ctx.create_ops_task(nh, severity="medium")

    await ctx.emit("reconciliation.completed", {"matched": len(matches), "exceptions": len(exceptions)})
```

Key properties:

- **Checkpoints** are persistent — a workflow can resume from the last checkpoint on failure.
- **Sub-agents** are independent and can drive different surfaces (HTTP, browser, file).
- **Human-in-the-loop tasks** are first-class via `ctx.create_ops_task(...)`.
- **Idempotency**: every external action is keyed by `(workflow_id, step_id, item_id)`.

### 4.3 Why Antigravity, not just Temporal

Temporal gives us durable execution; it does *not* give us agentic, model-driven branching with browser automation in the same shape. The ops workflows that actually pay for the platform — reconciling against bank portals that lack APIs, scraping market rates, driving NADRA portal flows — need an agent that *understands* the UI state, not a step function. Antigravity's loop-with-browser-and-tools model fits.

**Risk**: Antigravity is a third-party hosted runtime; ops-critical workflows must be portable. **Mitigation**: the workflow programs are written against an internal `WorkflowContext` interface; we maintain a Temporal-backed adapter as a hot-swap escape hatch (see Risks §16). Browser-automation sub-agents are pluggable (Antigravity-native vs. Playwright-on-Temporal). Critical financial workflows (payout-sweep, reconciliation) are mirrored on Temporal in shadow mode for the first 90 days.

---

## 5. Multilingual NLU/NLG Pipeline

Language handling is a first-class subsystem because the wedge depends on it.

### 5.1 Input pipeline

```
[Inbound message] → channel normalize → ASR (if voice) →
   script normalize (Arabic-Indic digits, ZWNJ, kashidas) →
   language detect (fast-text + GPT fallback) →
   romanization-collapse (achha/acha/accha → acha) →
   spelling normalization (FST dictionary, ~12K terms) →
   tokenization → embedding → agent context
```

- **ASR**: Whisper-large with a Pakistan-tuned fine-tune on ~200hr of crowdsourced labeled audio (urdu, roman-urdu code-mixed, urban traffic noise). Real-time streaming via Whisper-streaming proxy for IVR.
- **Language detect**: a tiny fast-text model handles 95% of cases at <5ms; GPT-4o-mini is the fallback for ambiguous mixed messages.
- **Romanization collapse** uses an FST built from a corpus of Roman-Urdu spelling variants — `achha|acha|accha|acchaa → acha`.
- **Embeddings**: `text-embedding-3-large` over the normalized form; we also keep the raw form for in-prompt verbatim quoting.

### 5.2 Output pipeline (NLG)

- Agents generate in the customer's detected register.
- A **register classifier** double-checks output language matches input ±1 turn.
- **Phrasebook**: pre-approved templates for common ops messages (booking confirm, on-the-way, dispute opened) in Urdu/Roman-Urdu/English are WhatsApp-template-approved and used outside the 24h session window.

### 5.3 Voice (IVR + voice notes)

- **IVR**: Twilio + GPT-4o-realtime; bidirectional streaming; barge-in supported; intent confirmed by a low-latency 2-line summary; commits to text-mode for downstream agents.
- **Voice notes** on WhatsApp: routed to Whisper; transcript is the primary signal; raw audio retained for evidence.

### 5.4 Phase-2 languages

Punjabi, Pashto, Sindhi are handled in phase 2 by adding ASR fine-tunes and translating the agent instructions; the architecture does not change.

---

## 6. Provider Ranking

### 6.1 Objective

Maximize **E[customer-satisfied completed job at quoted price]** subject to fairness constraints.

Score for provider `p` on job `j` at time `t`:

```
score(p, j, t) = w1 * reputation_lcb(p, j.cat)
               + w2 * completion_rate(p, j.cat, T-90d)
               + w3 * geo_fit(p.last_loc, j.loc, traffic(t))
               + w4 * price_fit(p.expected_price, j.band)
               + w5 * recency_freshness(p, T-7d)
               + w6 * availability_now(p, t)
               - λ * load(p, t)
               + β * explore_bonus(p)
```

- **reputation_lcb**: Wilson lower bound on (positive ratings / total ratings) for that category, with a Bayesian prior of 3 jobs at the city-category median.
- **completion_rate**: completed-and-paid / accepted over T-90d.
- **geo_fit**: a learned function of distance, traffic at time `t`, and provider's typical route.
- **price_fit**: how well the provider's typical price falls inside the customer's quoted band.
- **explore_bonus**: zero for established providers; positive (and decaying) for the provider's first ~30 jobs; total explore budget capped per category-zone at 5–10%.
- **load** penalizes providers already saturated for the day.

Weights `w_i, λ, β` are learned weekly by **counterfactual evaluation** on the historical offer log (we log every offer's full candidate set, accepted or not).

### 6.2 Fairness constraints

- Same-tier providers should see a **Gini coefficient of job allocation ≤ 0.45** within a city-category-week. A daily allocator post-processes the raw scores to push allocations toward fairness without hurting customer outcomes more than `ε` (default 2 pp completion rate).
- **No protected-class signals**: biradari, sect, caste, ethnicity, political affiliation, religion are filtered out of any feature pipeline by a deny-list; a quarterly bias audit checks correlations between proxies (name patterns, area names) and rank.

### 6.3 Cold start

- New providers receive an "explore" allocation: low-value, short-duration, in-category jobs only. After 10 completed jobs with ≥ city-category median rating, they exit explore.
- Brand-new categories use a manually-curated provider pool until ≥30 completed jobs.

### 6.4 Implementation

- Go service `matching/`, gRPC API `rank.Rank(JobDraft) → CandidateList`.
- Feature store: ClickHouse hot view + Redis last-mile cache (15s TTL on provider availability).
- Model: gradient-boosted decision tree (LightGBM) retrained nightly; weights deployable independently.

---

## 7. Dynamic Pricing

### 7.1 Approach

A **fair-range** model, not a fixed rate-card. For each `(category, sub-category, city-zone, hour-of-week, week-of-year)`:

```
band(j) = (quantile(0.30, history), quantile(0.70, history))
        scaled by [supply/demand factor, weather factor, distance factor]
        bounded above by anti-gouging cap (1.8× 90-day median; 2.5× for emergencies)
        bounded below by minimum-wage floor for labor categories
```

### 7.2 Features

- 90-day historical settled prices for the cell.
- Live supply: count of providers in radius marked available.
- Live demand: count of jobs in the cell in the last hour.
- Weather (heatwave → AC surge; rain → motorbike-provider scarcity).
- Distance from provider's last known location to job location.
- Seasonality (Eid pre-week, wedding season).

### 7.3 Explainer

`Explainer` agent takes the quote and the top-3 feature contributions, and produces:

> *"Aaj garmi 44°C hai, isliye AC technicians ki demand zyaada hai. Aapke area mein 2 providers available hain, isliye 2,400 ke aas paas quote hai — band ke andar 2,100 se 2,700."*

The top-3 features come from SHAP values on the underlying gradient boosting model.

### 7.4 Anti-gouging

- Hard cap: 1.8× 90-day median (2.5× for declared emergency categories).
- Soft cap with friction: a band that breaches 1.5× is shown with an in-line "kyun mehnga hai?" prompt that always launches Explainer.
- Audit: a daily Antigravity workflow scans all quoted bands for cap breaches and flags exceptions.

### 7.5 Bargaining

Providers can quote anywhere inside the band, including counter-offers. Above-band counter-offers require explicit customer approval and are rate-limited per provider. Below-band-floor offers are blocked (this protects providers from race-to-the-bottom).

---

## 8. Scheduling Engine

### 8.1 Inputs

- Customer's preferred window (parsed by Intake).
- Customer's location → city → prayer time table for that day.
- Provider's working hours, religious observance flags, current load, current location, vehicle.
- Load-shedding schedule for customer's feeder (from K-Electric / LESCO / IESCO published schedules where available).
- Weather advisory.
- Public holidays + Ramadan flag.

### 8.2 Slot generation

```
candidate_slots = [s for s in next_72h
   if s outside customer's prayer windows (with 15min buffer)
   and s outside Jummah (Fri 12:30-14:00 local) if provider observes
   and s outside known load-shedding windows for customer's feeder
   and s within provider's working hours
   and provider has no other booking overlapping s
   and travel_time(provider.last_loc → job.loc, traffic(s)) fits before s]
```

A scoring function then ranks slots by customer convenience × provider efficiency.

### 8.3 Real-time adjustments

- GPS-drift detection: if provider's GPS-track shows they will be ≥15min late, auto-notify the next customer and offer reschedule.
- Cascade rescheduling: if Slot A reschedules, all dependent downstream slots for the same provider are recomputed.

### 8.4 Ramadan & seasonal

- Ramadan switch: scheduling assumes work pause for `[Iftar-time-15min, Iftar-time+45min]` and `[Sehri-time-30min, Sehri-time+15min]` for observing providers.
- Eid week: scheduling windows compressed; surge categories pre-positioned.

### 8.5 Implementation

- Python service `scheduling/`; state in Postgres `slots` table; hot reads via Redis `provider:availability:{provider_id}`; calendar logic in pure functions for testability.

---

## 9. Dispute Handling

### 9.1 Lifecycle

```
raised → triaged → evidence-assembled → ai-proposed → (resolved | escalated)
escalated → human-review → resolved
resolved → (auto-release-escrow | refund | retry-job | warning | ban)
```

### 9.2 Realtime path: Dispute agent (Agents SDK)

The realtime `Dispute` agent:

1. Acknowledges in the user's language.
2. Calls `build_case_file(dispute_id)` which returns a structured object: chat transcripts, voice transcripts, GPS trail, before/after photos, escrow state, both parties' history, provider's other jobs that day, similar-job pattern matches.
3. Calls `decide(case)` — the deciding tool encapsulates the AI-resolution policy and returns a structured decision with a confidence score.
4. If confidence ≥ threshold AND impact ≤ cap (default PKR 5,000) AND category is in the AI-resolvable whitelist → executes decision (refund, retry, etc.).
5. Else → `escalate_to_human(case)` with the brief.

### 9.3 Background path: Pre-Investigation workflow (Antigravity)

For every raised dispute, an Antigravity `Dispute-Pre-Investigation` workflow runs in parallel to (or in advance of) the realtime mediator:

- Crawls the provider's last 30 jobs.
- Detects pattern: does this complaint resemble previous complaints?
- Pulls bank reconciliation state.
- Compares before/after photos using a vision model.
- Generates a structured **decision brief** that the realtime Dispute agent (or human ops) consumes.

This split keeps the user-facing TTR fast while letting deep investigation happen async.

### 9.4 Reversibility

Every AI dispute decision is reversible by a human for 7 days. The audit trail captures the decision inputs and is required to be re-runnable: same inputs → same decision (modulo model-version drift, which is itself versioned).

### 9.5 Hard non-AI gates

- Bodily injury claim → human, immediately, 60s SLA.
- Property damage > PKR 10,000 → human.
- Repeat-dispute provider (≥3 in 30d) → human + automatic suspension.
- Criminal-conduct allegation → human + T&S escalation.

---

## 10. Reputation System

### 10.1 Event-sourced design

A provider's reputation is **never a stored mutable number**. It's computed from the immutable `reputation_events` log:

```
event_type ∈ { rating, completion, no_show, dispute_filed, dispute_resolved,
               quality_audit, safety_incident, fraud_flag, manual_adjustment }
```

Aggregates are materialized in Postgres `provider_reputation_current` and ClickHouse `provider_reputation_history`.

### 10.2 Scoring

- **5-star rating** anchored to a completed paid job (FR-022).
- **Wilson lower bound** with Bayesian prior of `(median_pos, median_total)` for the city-category. Below 10 events, the prior dominates.
- Tag-based sub-scores: punctuality, quality, communication, cleanup. Customers tag with one tap (binary or 3-stars).

### 10.3 Anti-abuse

- **Collusion ring detection**: graph-anomaly over (rater, ratee) bipartite graph. Suspicious patterns: dense triangles, perfect 5-star clusters from new accounts, low payment amounts.
- **Review spam**: temporal anomaly — burst of similar ratings in a short window.
- **Sockpuppet detection**: device fingerprint + SIM-card history + IP overlap.
- **Customer reputation**: customers also have a reputation; abusive customers' ratings are down-weighted.

A daily Antigravity `Trust-and-Safety-Sweep` workflow runs these checks; flagged accounts are auto-quarantined pending human review.

### 10.4 Portability

A provider can export a signed reputation artifact (`reputation_v1.signed.json`) containing their event-derived stats, signed by Kaamai's key. Used for cross-platform reputation portability (a long-term lever to keep providers on the platform: they own their record).

---

## 11. APIs

### 11.1 Surface map

| Surface           | Protocol             | Consumers                       |
|-------------------|----------------------|---------------------------------|
| `/v1/conv/*`      | REST + WS            | Web PWA, internal agents        |
| `/v1/jobs/*`      | REST                 | Web PWA, ops dashboard          |
| `/v1/providers/*` | REST                 | Web PWA, ops dashboard          |
| `/v1/payments/*`  | REST                 | Web PWA                         |
| `webhooks/*`      | REST                 | WhatsApp, Twilio, JazzCash, EP, Raast |
| `internal.rank.*` | gRPC                 | Service-to-service              |
| `internal.price.*`| gRPC                 | Service-to-service              |
| `internal.schedule.*` | gRPC             | Service-to-service              |
| Agents tool API   | function-calling     | OpenAI Agents SDK runtime       |

### 11.2 Selected endpoints (REST, public)

```
POST   /v1/conv/messages                  // ingest a message (web only; WhatsApp via webhook)
       body  { conversation_id?, channel, text?, audio_url?, location? }
       resp  { conversation_id, turn_id, assistant_text, ui_actions[] }

GET    /v1/conv/{conversation_id}         // resume / read a conversation

POST   /v1/jobs                           // create from a conv (usually invoked by agent tool)
GET    /v1/jobs/{job_id}
PATCH  /v1/jobs/{job_id}                  // status, assignment changes
POST   /v1/jobs/{job_id}/offers           // create an offer (internal)
POST   /v1/jobs/{job_id}/accept           // customer/provider accept
POST   /v1/jobs/{job_id}/disputes         // raise a dispute
POST   /v1/jobs/{job_id}/ratings          // rate after completion

POST   /v1/providers/onboard              // bootstrap provider lifecycle
GET    /v1/providers/{provider_id}/availability
PATCH  /v1/providers/{provider_id}/availability

POST   /v1/payments/intents               // create payment intent (Raast/JazzCash/EP/card)
POST   /v1/payments/confirm
GET    /v1/payments/{payment_id}

POST   /webhooks/whatsapp                 // 360dialog / Infobip ingress
POST   /webhooks/twilio/voice
POST   /webhooks/jazzcash                 // payment status
POST   /webhooks/easypaisa
POST   /webhooks/raast
```

### 11.3 Selected internal gRPC contracts

```proto
service Ranker {
  rpc Rank(RankRequest) returns (RankResponse);
  // RankRequest { job_draft: JobDraft; k: int32; explore_budget: float }
  // RankResponse { candidates: repeated Candidate { provider_id, score, reasons[], price_quote } }
}

service Pricer {
  rpc Quote(QuoteRequest) returns (PriceBand);
  rpc Explain(ExplainRequest) returns (Explanation);
}

service Scheduler {
  rpc ProposeSlots(ProposeRequest) returns (SlotList);
  rpc Confirm(ConfirmRequest) returns (Slot);
  rpc Reschedule(RescheduleRequest) returns (Slot);
}
```

### 11.4 Conventions

- **Idempotency**: every state-changing endpoint accepts `Idempotency-Key`; behavior follows Stripe's spec.
- **Versioning**: URL-major (`/v1`), field-level deprecations communicated via `Sunset` header.
- **Errors**: RFC 7807 problem+json with a Kaamai error code taxonomy (`KMA-1001`…).
- **Timeouts**: client-side default 5s; matching gRPC 300ms; LLM-touching paths 12s.
- **Retries**: exponential backoff with full jitter; `Idempotency-Key` carried through.
- **Rate limits**: per-user 60 rpm at the gateway; per-provider 30 offer-acks/min; abusive patterns throttled at 1 rpm.

### 11.5 Webhook reliability

- Signed (HMAC) request bodies; replay-window of 5 minutes.
- All inbound webhooks are immediately persisted to `inbound_events` and acknowledged before any processing, to satisfy WhatsApp/Twilio's strict ack SLAs.
- An event-router consumer processes the persisted events with at-least-once semantics; downstream handlers are idempotent.

---

## 12. Database Schema

PostgreSQL 16 is the primary OLTP store. ClickHouse is the analytics / feature-store warehouse, fed from Kafka via Debezium CDC. Schemas below are abbreviated DDL — types and constraints only.

```sql
-- ───── Identity ─────────────────────────────────────────────────────────

CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phone_e164      TEXT NOT NULL UNIQUE,
    primary_lang    TEXT NOT NULL DEFAULT 'ur-roman',
    gender          TEXT CHECK (gender IN ('male','female','other')),
    kyc_state       TEXT NOT NULL DEFAULT 'unverified',  -- unverified|pending|verified|rejected
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE user_identity (
    user_id         UUID PRIMARY KEY REFERENCES users(id),
    cnic_hash       TEXT NOT NULL,                       -- SHA-256(CNIC); raw stored in encrypted store
    cnic_image_ref  TEXT,                                -- pointer to PII-segregated S3 bucket
    nadra_verified  BOOLEAN NOT NULL DEFAULT FALSE,
    biometric_ref   TEXT,                                -- face/voice embedding ref
    verified_at     TIMESTAMPTZ
);
CREATE UNIQUE INDEX ON user_identity (cnic_hash);

CREATE TABLE households (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id     UUID NOT NULL REFERENCES users(id),
    label           TEXT,
    address_text    TEXT,
    geo_point       GEOGRAPHY(POINT, 4326),
    plus_code       TEXT,
    landmarks       JSONB,
    family_contacts JSONB,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON households USING GIST (geo_point);

-- ───── Providers ────────────────────────────────────────────────────────

CREATE TABLE providers (
    user_id            UUID PRIMARY KEY REFERENCES users(id),
    display_name       TEXT NOT NULL,
    bio                TEXT,
    photo_ref          TEXT,
    vehicle            TEXT,                              -- motorcycle|car|none
    home_city          TEXT NOT NULL,
    home_geo           GEOGRAPHY(POINT, 4326),
    service_radius_km  NUMERIC(5,2) NOT NULL DEFAULT 5.0,
    working_hours      JSONB NOT NULL,                    -- per-day windows
    observes_jummah    BOOLEAN NOT NULL DEFAULT TRUE,
    available_to_female_only_customers BOOLEAN NOT NULL DEFAULT FALSE,
    crew_id            UUID,                              -- nullable; references crews
    tier               TEXT NOT NULL DEFAULT 'explore',   -- explore|standard|trusted|elite
    suspended_until    TIMESTAMPTZ,
    created_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON providers USING GIST (home_geo);

CREATE TABLE provider_categories (
    provider_id    UUID NOT NULL REFERENCES providers(user_id),
    category_id    UUID NOT NULL,
    typical_price  NUMERIC(12,2),
    PRIMARY KEY (provider_id, category_id)
);

CREATE TABLE crews (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name         TEXT,
    lead_id      UUID NOT NULL REFERENCES users(id),
    created_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE crew_members (
    crew_id      UUID NOT NULL REFERENCES crews(id),
    user_id      UUID NOT NULL REFERENCES users(id),
    role         TEXT NOT NULL,
    active       BOOLEAN NOT NULL DEFAULT TRUE,
    PRIMARY KEY (crew_id, user_id)
);

-- ───── Categories ───────────────────────────────────────────────────────

CREATE TABLE categories (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    path          LTREE NOT NULL UNIQUE,                 -- home.electrical.inverter_repair
    label_en      TEXT NOT NULL,
    label_ur      TEXT NOT NULL,
    label_ur_rom  TEXT NOT NULL,
    keywords      TEXT[]
);
CREATE INDEX ON categories USING GIST (path);

-- ───── Conversations & Messages ─────────────────────────────────────────

CREATE TABLE conversations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id),
    channel         TEXT NOT NULL,                      -- whatsapp|sms|ivr|web|app
    detected_lang   TEXT,
    summary         TEXT,                                -- rolling summary
    state           TEXT NOT NULL DEFAULT 'open',
    opened_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    closed_at       TIMESTAMPTZ
);

CREATE TABLE messages (
    id                 UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id    UUID NOT NULL REFERENCES conversations(id),
    sender             TEXT NOT NULL,                   -- user|assistant|provider|system
    raw_text           TEXT,
    normalized_text    TEXT,
    asr_transcript     TEXT,
    audio_ref          TEXT,
    image_refs         TEXT[],
    detected_lang      TEXT,
    embedding          VECTOR(3072),                    -- pgvector
    received_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON messages (conversation_id, received_at);
CREATE INDEX ON messages USING ivfflat (embedding vector_cosine_ops);

CREATE TABLE agent_runs (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID REFERENCES conversations(id),
    agent_name      TEXT NOT NULL,
    model           TEXT NOT NULL,
    prompt_version  TEXT NOT NULL,
    input_tokens    INT,
    output_tokens   INT,
    cost_usd        NUMERIC(10,5),
    latency_ms      INT,
    handoff_to      TEXT,
    guardrail_trip  TEXT,
    started_at      TIMESTAMPTZ NOT NULL,
    finished_at     TIMESTAMPTZ
);

-- ───── Jobs, Offers, Slots ──────────────────────────────────────────────

CREATE TABLE jobs (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    customer_id       UUID NOT NULL REFERENCES users(id),
    household_id      UUID REFERENCES households(id),
    category_id       UUID NOT NULL REFERENCES categories(id),
    sub_category      TEXT,
    description       TEXT,
    urgency           TEXT NOT NULL DEFAULT 'normal',   -- emergency|today|normal|flexible
    requested_window  TSTZRANGE,
    confirmed_slot_id UUID,                              -- references slots(id)
    price_band_low    NUMERIC(12,2),
    price_band_high   NUMERIC(12,2),
    settled_price     NUMERIC(12,2),
    state             TEXT NOT NULL DEFAULT 'draft',
    -- draft|quoted|offered|accepted|in_progress|completed|settled|cancelled|disputed|refunded
    created_via       TEXT NOT NULL,                    -- whatsapp|ivr|sms|web|app
    created_at        TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at        TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX ON jobs (customer_id, state, created_at);
CREATE INDEX ON jobs (category_id, state);

CREATE TABLE offers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id          UUID NOT NULL REFERENCES jobs(id),
    provider_id     UUID NOT NULL REFERENCES providers(user_id),
    price           NUMERIC(12,2) NOT NULL,
    eta_seconds     INT,
    offered_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at      TIMESTAMPTZ NOT NULL,
    state           TEXT NOT NULL DEFAULT 'pending',
    -- pending|accepted|declined|expired|counter|withdrawn
    counter_price   NUMERIC(12,2),
    counter_eta     INT,
    counter_reason  TEXT
);
CREATE INDEX ON offers (provider_id, state, offered_at);
CREATE INDEX ON offers (job_id, state);

CREATE TABLE slots (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    provider_id   UUID NOT NULL REFERENCES providers(user_id),
    job_id        UUID REFERENCES jobs(id),
    window        TSTZRANGE NOT NULL,
    state         TEXT NOT NULL DEFAULT 'tentative',   -- tentative|confirmed|cancelled
    EXCLUDE USING gist (provider_id WITH =, window WITH &&) WHERE (state IN ('tentative','confirmed'))
);

-- ───── Pricing ──────────────────────────────────────────────────────────

CREATE TABLE pricing_snapshots (
    job_id              UUID NOT NULL REFERENCES jobs(id),
    band_low            NUMERIC(12,2),
    band_high           NUMERIC(12,2),
    model_version       TEXT NOT NULL,
    drivers             JSONB NOT NULL,                  -- top SHAP features
    anti_gouging_cap    NUMERIC(12,2),
    created_at          TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (job_id, created_at)
);

-- ───── Reputation (event-sourced) ───────────────────────────────────────

CREATE TABLE reputation_events (
    id            BIGSERIAL PRIMARY KEY,
    provider_id   UUID NOT NULL REFERENCES providers(user_id),
    event_type    TEXT NOT NULL,                       -- rating|completion|no_show|...
    job_id        UUID REFERENCES jobs(id),
    rater_id      UUID REFERENCES users(id),
    payload       JSONB NOT NULL,                      -- {score, tags[], text, ...}
    occurred_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    void_reason   TEXT                                 -- non-null if voided (collusion etc.)
);
CREATE INDEX ON reputation_events (provider_id, occurred_at);

CREATE MATERIALIZED VIEW provider_reputation_current AS
SELECT
    p.user_id AS provider_id,
    COUNT(*) FILTER (WHERE e.event_type='rating' AND (e.payload->>'score')::numeric >= 4) AS positives,
    COUNT(*) FILTER (WHERE e.event_type='rating') AS total_ratings,
    AVG((e.payload->>'score')::numeric) FILTER (WHERE e.event_type='rating') AS avg_rating,
    COUNT(*) FILTER (WHERE e.event_type='no_show') AS no_shows,
    COUNT(*) FILTER (WHERE e.event_type='dispute_filed') AS disputes
FROM providers p
LEFT JOIN reputation_events e ON e.provider_id = p.user_id AND e.void_reason IS NULL
GROUP BY p.user_id;

-- ───── Payments & Escrow ────────────────────────────────────────────────

CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id          UUID REFERENCES jobs(id),
    payer_id        UUID NOT NULL REFERENCES users(id),
    payee_id        UUID REFERENCES users(id),
    rail            TEXT NOT NULL,                     -- cash|jazzcash|easypaisa|raast|card
    amount          NUMERIC(12,2) NOT NULL,
    currency        CHAR(3) NOT NULL DEFAULT 'PKR',
    status          TEXT NOT NULL,                     -- intent|authorized|captured|failed|refunded
    rail_ref        TEXT,
    idempotency_key TEXT UNIQUE,
    created_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at      TIMESTAMPTZ NOT NULL DEFAULT now()
);

CREATE TABLE escrows (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id        UUID NOT NULL REFERENCES jobs(id),
    amount        NUMERIC(12,2) NOT NULL,
    state         TEXT NOT NULL,                       -- held|released|refunded|disputed
    held_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    auto_release_at TIMESTAMPTZ NOT NULL
);

-- ───── Disputes ─────────────────────────────────────────────────────────

CREATE TABLE disputes (
    id                UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    job_id            UUID NOT NULL REFERENCES jobs(id),
    raised_by         UUID NOT NULL REFERENCES users(id),
    against           UUID NOT NULL REFERENCES users(id),
    category          TEXT NOT NULL,                   -- no_show|quality|damage|payment|safety|other
    state             TEXT NOT NULL DEFAULT 'raised',
    case_file_ref     TEXT,                            -- S3 ref to assembled file
    ai_decision       JSONB,
    ai_confidence     NUMERIC(4,3),
    human_decision    JSONB,
    resolved_at       TIMESTAMPTZ,
    raised_at         TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- ───── Workflow tracking ────────────────────────────────────────────────

CREATE TABLE ops_workflows (
    id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name          TEXT NOT NULL,
    state         TEXT NOT NULL,                       -- queued|running|paused|done|failed
    checkpoint    TEXT,
    payload       JSONB,
    started_at    TIMESTAMPTZ NOT NULL DEFAULT now(),
    finished_at   TIMESTAMPTZ
);

CREATE TABLE ops_tasks (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    workflow_id     UUID REFERENCES ops_workflows(id),
    type            TEXT NOT NULL,
    severity        TEXT NOT NULL,
    payload         JSONB NOT NULL,
    assignee        TEXT,
    state           TEXT NOT NULL DEFAULT 'open',
    opened_at       TIMESTAMPTZ NOT NULL DEFAULT now(),
    closed_at       TIMESTAMPTZ
);

-- ───── Audit & inbound events ───────────────────────────────────────────

CREATE TABLE inbound_events (
    id            BIGSERIAL PRIMARY KEY,
    source        TEXT NOT NULL,                       -- whatsapp|twilio|jazzcash|easypaisa|raast
    payload       JSONB NOT NULL,
    signature     TEXT,
    received_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
    processed_at  TIMESTAMPTZ
);

CREATE TABLE audit_log (
    id            BIGSERIAL PRIMARY KEY,
    actor_id      UUID,                                -- user, system, or ops-agent
    action        TEXT NOT NULL,
    target_type   TEXT NOT NULL,
    target_id     UUID,
    before        JSONB,
    after         JSONB,
    at            TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

**PII segregation**: The `cnic_image_ref` and other raw-PII pointers refer to an object-store bucket protected by a different IAM principal than the general application. Access requires a separate signed token issued by `identity-service` and is row-audited.

**ClickHouse**: a mirror of `messages`, `agent_runs`, `offers`, `pricing_snapshots`, and event streams via Debezium CDC; the ranker's feature store materializes from ClickHouse hourly.

---

## 13. Scalability Considerations

### 13.1 Load envelope

| Surface              | Steady (urban midday) | Peak (Eid -1 week) | Stretch goal           |
|----------------------|-----------------------|--------------------|------------------------|
| Inbound messages/s   | 200                   | 3,000              | 10,000                 |
| Concurrent convs     | 5,000                 | 50,000             | 200,000                |
| Job creations/hr     | 600                   | 10,000             | 40,000                 |
| Match calls/s        | 50                    | 800                | 3,000                  |
| Pricing calls/s      | 50                    | 800                | 3,000                  |
| LLM tokens/s         | 5K in/2K out          | 80K in/30K out     | 300K in/120K out       |

### 13.2 Service-level scaling strategy

- **messaging-gateway (Go)**: stateless behind L7; horizontal autoscale on inbound RPS. Inbound writes only to `inbound_events` and Kafka before ack. Capable of 50K rps/instance.
- **agent runtime (Python)**: stateless workers consuming a "needs-turn" Kafka topic; concurrency-bounded by LLM rate limits and a per-conversation token-budget guard. Sticky session via Redis (lease per conversation).
- **matching (Go)**: shard by city; in-memory candidate index per shard (Redis-loaded at startup, kept fresh via Kafka delta consumer); p99 < 150ms target.
- **pricing (Python)**: LightGBM model in-memory; serves at p99 < 50ms.
- **postgres**: vertical primary + read replicas; partition `messages`, `offers`, `agent_runs`, `reputation_events` by month; `inbound_events` weekly. Logical replication shard for very-large `messages` if needed.
- **clickhouse**: partitioned by day; ZSTD compression; ~30× smaller than Postgres mirror.
- **kafka (Redpanda)**: 3 brokers initial; topic-per-event with at-least-once; consumer groups per service.

### 13.3 Cost ceilings

- **LLM cost/job ≤ PKR 25** (SC-017). Achieved by:
  - Routing 70%+ of turns to `gpt-4o-mini`.
  - Aggressive context summarization (rolling summary slot).
  - Tool-augmentation rather than long context.
  - Cache-friendly prompt templates (prefix-cache hits).
  - Whisper streaming with VAD-cut so we only transcribe speech, not silence.
- Per-conversation budget tripwire enforced by the SDK guardrail (§3.5).

### 13.4 Latency budgets

| Path                                | Budget p95          |
|-------------------------------------|---------------------|
| WhatsApp inbound → ack to BSP       | 1.5s                |
| User message → first assistant byte | 1.8s                |
| Matching gRPC                       | 300ms               |
| Pricing gRPC                        | 150ms               |
| Scheduling gRPC                     | 250ms               |
| Total turn (LLM-bound)              | 3s                  |
| Provider offer → notif on phone     | 4s                  |

### 13.5 2G and low-end-device awareness

- All assistant responses on WhatsApp are kept ≤500 chars by default (with a "more" link). Voice-note replies are an alternative.
- PWA: critical screens ≤30KB gzipped per turn; offline-friendly with service worker.
- Image uploads (CNIC, before/after) resized client-side to ≤200KB and progressively uploaded.
- IVR responses are pre-generated short clips for the most common paths (≤5s playback to first byte).

### 13.6 Surge readiness

- Eid -14 days: pre-position capacity, surge price caps tightened by 0.2×, ops shifts staffed up.
- Surge mode: matching's explore budget drops to zero (stick with proven providers); LLM mini-tier used 90%+.
- Circuit breakers: if LLM provider degrades, fall back to template-based intake for top-10 categories.

### 13.7 Geographic locality

- Pakistan-resident colo (Multinet/PTCL data centers) for hot media + a regional CDN edge.
- Core compute in GCP `asia-south1` (Mumbai) initially; latency to PK ~30–50ms.
- Voice (Twilio) needs PK PoP for sub-200ms; configured via PTA-licensed peer.

---

## 14. Trust, Safety & Compliance

### 14.1 Pakistan-specific compliance

- **PECA 2016** (Prevention of Electronic Crimes Act): retention of communication records as required; lawful-intercept readiness documented.
- **State Bank of Pakistan**: digital wallet flows are pass-through to licensed entities (JazzCash, EasyPaisa) and Raast; Kaamai is not a PSP/PSO but maintains an escrow ledger that must be auditable.
- **PTA**: VoIP/voice egress via licensed peer; SMS via licensed aggregator.
- **Personal Data Protection Bill**: encryption at rest (KMS-backed), encryption in transit (TLS 1.3), purpose limitation, retention schedules.
- **NADRA**: Verisys access via licensed aggregator; CNIC imagery never leaves PII bucket.

### 14.2 Safety mechanisms

- Panic button (FR-035): in-app and via WhatsApp quick-reply; triggers an ops-agent call within 60s, captures GPS.
- Female-provider safety: post-Maghrib dispatch policy + emergency contact + share-my-trip equivalent.
- Underage block at onboarding via CNIC DOB.
- Provider-side abuse-report: customer abuse mirrors job-side dispute flow.

### 14.3 Data lifecycle

- Messages: 18 months hot, archived thereafter; voice recordings 90 days unless attached to a dispute or legal hold.
- CNIC images: encrypted segregated bucket, access audited per-row, retained for the life of the provider account + 7 years per FBR / SBP guidelines.
- Right-to-erasure: pseudonymization of historic conversations on request; financial records retained per regulator.

### 14.4 Bias and fairness

- Quarterly bias audit on ranking outputs vs. proxies (name patterns, neighborhoods).
- Held-out test set with synthetic same-skill providers; verifies allocation parity within ±5%.

---

## 15. Observability & Operations

- **Metrics**: Prometheus + Grafana. Per-service RED + saturation; per-agent token spend, tool-call frequency, guardrail trips; matching-engine p99 by city.
- **Logs**: structured JSON via Loki; PII redaction on the log path.
- **Tracing**: OpenTelemetry through the gateway, services, and agent runs; agent runs correlated with tool calls and DB queries.
- **LLM eval**: `eval/` harness runs nightly + on every prompt change; results published to a dashboard; rollouts gated by score thresholds.
- **On-call**: 24×7 ops; pagerduty rotation; runbooks in `infra/runbooks/`.
- **SLOs**:
  - 99.5% messaging-ingress success (rolling 30d).
  - 99% turn-completion within 5s.
  - 99.9% payment-rail success.
- **Cost dashboard**: per-conversation, per-job, per-agent LLM cost; alerts at 80% of monthly budget.

---

## 16. Phased Rollout

| Phase | Months | Scope                                                                                           | Gate                                                          |
|-------|--------|-------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| 0     | 1–2    | Single-city closed pilot (Karachi DHA/Clifton), 5 categories, 200 providers, 1,000 customers.   | ≥50% job-complete rate; conversation NPS ≥ 0.                  |
| 1     | 3–6    | Karachi-wide; +Lahore; 12 categories; voice agent for provider onboarding; WhatsApp + web PWA.   | SC-001 ≥85%, SC-002 ≤6 min, SC-006 ≥65%, GMV ≥ PKR 50M/mo.    |
| 2     | 7–9    | +Islamabad/Rawalpindi; 25 categories; dispute AI rolled to top-5 categories; SMS/IVR provider path. | Dispute auto-resolve agreement ≥65%; provider weekly earnings +30%. |
| 3     | 10–12  | +Faisalabad, Multan, Peshawar; 40 categories; reputation portability; Antigravity-driven surge. | SC-005 NPS ≥+45 in launch cities.                              |
| 4     | 13–18  | Phase-2 languages (Punjabi, Pashto); crew workflows; Eid-scale stress event passed.             | Successful Eid surge handled within SLOs.                      |

---

## 17. Risks & Mitigations

| #  | Risk                                                                                       | Likelihood | Impact | Mitigation                                                                                          |
|----|---------------------------------------------------------------------------------------------|------------|--------|------------------------------------------------------------------------------------------------------|
| R1 | OpenAI cost or rate-limit constrains us at scale.                                          | M          | H      | Multi-model abstraction; mini-tier routing; on-prem fallback (Llama-3 or open Urdu-tuned) for hot path. |
| R2 | Antigravity is a young hosted product; vendor risk for ops-critical workflows.             | M          | H      | All workflows implemented against an internal `WorkflowContext` interface with a Temporal adapter on shadow. Critical financial workflows mirrored on Temporal for 90 days. |
| R3 | WhatsApp Business policy/template denials disrupt re-engagement.                           | M          | M      | Diversify channels (SMS, IVR) for re-engagement; pre-approve a broad template library; BSP relationship management. |
| R4 | NADRA Verisys access cost/latency makes onboarding too slow.                                | M          | M      | Pre-aggregator deal; tiered KYC (light for low-value jobs, full for escrow ≥ PKR 5K).               |
| R5 | LLM hallucinated quotes outside band.                                                       | L          | H      | Pricing-band assertion guardrail (§3.5) — invalid outputs are rejected and re-generated.            |
| R6 | Provider side-deals / disintermediation.                                                    | H          | M      | One-tap rehire; escrow-on-rehire; reputation gating to high-value jobs; price-parity guarantee.     |
| R7 | Fake reviews / collusion rings damage trust.                                                | M          | H      | Daily T&S sweep; sockpuppet detection; verified-job anchoring; novelty bias correction.             |
| R8 | Female-safety incident in dispatch.                                                         | L          | VH     | Hard policy guards (post-Maghrib rules); emergency contact; mahram-approval workflow; insurance.    |
| R9 | Surge-pricing PR backlash (anti-gouging perception).                                        | M          | M      | Hard caps; transparent explainer; ramp caps automatically before Eid; comms-ready narrative.        |
| R10| Regulatory pivot (SBP/PECA/PTA) demands new compliance posture.                             | M          | M      | Quarterly compliance review; modular policy layer; legal counsel on retainer.                       |

---

## 18. Architectural Decision Records — Candidates

The following are candidate ADRs to surface explicitly:

- **ADR-001**: Use OpenAI Agents SDK for realtime agents (vs. LangGraph, custom orchestrator). Significance: long-term framework dependency, vendor coupling.
- **ADR-002**: Use Google Antigravity for ops workflows (vs. Temporal, AWS Step Functions, custom). Significance: vendor risk and portability strategy.
- **ADR-003**: Conversation as the primary entity (vs. Job-first). Significance: data-model and API shape implications.
- **ADR-004**: Event-sourced reputation (vs. denormalized mutable score). Significance: schema, perf, anti-abuse implications.
- **ADR-005**: Fair-range banded pricing (vs. fixed rate-card or auction). Significance: marketplace dynamics, trust narrative.
- **ADR-006**: Multi-model routing — gpt-4o + gpt-4o-mini + Whisper + local fallback. Significance: cost, latency, sovereignty.
- **ADR-007**: PII separation via independently-keyed object bucket and service. Significance: compliance, blast radius of any future breach.

📋 **Architectural decision detected**: This plan introduces 7 significant architectural decisions (see ADR candidates above). Document reasoning and tradeoffs for each? Run `/sp.adr ADR-001-openai-agents-sdk` to begin (then for ADR-002 … ADR-007). Highest-priority to record first: ADR-002 (Antigravity vendor risk) and ADR-001 (Agents SDK framework lock-in), since both have the largest blast radius if revisited later.

---

## 19. Complexity Tracking

No constitution violations to track at this time. The plan deliberately keeps:

- One database engine for OLTP (Postgres) — no premature multi-store.
- One streaming bus (Kafka/Redpanda).
- One realtime agent framework + one orchestration framework, each with a documented escape hatch.

If we later need to violate a constitution rule (e.g., introduce a 3rd primary language runtime, fork a new microservice for a single feature), the violation will be tracked here with explicit justification.
