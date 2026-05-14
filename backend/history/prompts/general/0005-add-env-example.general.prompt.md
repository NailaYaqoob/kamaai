---
id: 0005
title: Add .env.example documenting expected keys
stage: general
date: 2026-05-14
surface: agent
model: claude-opus-4-7
feature: none
branch: main
user: nailaimran8686@gmail.com
command: (no slash command; user said "add .env.example")
labels: ["env-vars", "documentation", "config", "onboarding", "secrets-hygiene"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - backend/.env.example
  - history/prompts/general/0005-add-env-example.general.prompt.md
tests:
  - none (documentation artifact)
---

## Prompt

add .env.example

(Verbatim. Follow-up to the previous security-hardening commit
(`e54f748`) where I flagged `.env.example` as a recommended next step
to document expected configuration without committing real values.)

## Response snapshot

Wrote `backend/.env.example` (~95 lines, including section banners
and comments) covering every environment variable referenced — or
clearly anticipated — by the current SDD artifacts. Every entry has
an empty placeholder (`KEY=`) so newcomers know what to populate; no
real values are present.

Sections (each cross-referenced to the plan.md section that introduces
the variable):

1. **Tooling** — `GITHUB_TOKEN`, `DATABASE_URL`. The two variables
   `.mcp.json` substitutes today.
2. **AI / Agent runtime** (plan.md §3) — `OPENAI_API_KEY`.
3. **Messaging & voice** (plan.md §5, §11) — `TWILIO_ACCOUNT_SID` /
   `TWILIO_AUTH_TOKEN` / `TWILIO_PHONE_NUMBER`, `WHATSAPP_BSP_API_KEY`,
   `SMS_AGGREGATOR_API_KEY`, `ELEVENLABS_API_KEY`.
4. **Payments & identity** (plan.md §11, §14) —
   `JAZZCASH_MERCHANT_ID` / `JAZZCASH_PASSWORD` /
   `JAZZCASH_INTEGRITY_SALT`, `EASYPAISA_STORE_ID` /
   `EASYPAISA_HASH_KEY`, `RAAST_PSO_API_KEY`,
   `NADRA_AGGREGATOR_API_KEY`. Comments flag the ADR-candidate
   decisions still open (which BSP, which Raast PSO, which NADRA
   aggregator).
5. **Storage & infra** (plan.md §11) — `REDIS_URL` (with a working
   localhost default), `S3_ENDPOINT` / `S3_ACCESS_KEY_ID` /
   `S3_SECRET_ACCESS_KEY` / `S3_BUCKET` for general media, plus a
   **separate** `S3_PII_*` family for the PII-segregated bucket
   mandated by Constitution Principle V.
6. **Observability** (plan.md §15 / Principle IV) — `SENTRY_DSN`,
   `OTEL_EXPORTER_OTLP_ENDPOINT`.
7. **Runtime** — `KAAMAI_ENV` (dev | staging | prod).

The root `.gitignore` already whitelists `.env.example` and
`.env.sample` via `!.env.example` / `!.env.sample` exceptions, so the
file commits cleanly.

## Outcome

- ✅ Impact: Newcomers cloning the repo now have a single, grounded
  document for what they need to populate before running anything.
  Each variable is tied to a plan.md section, so the question "do I
  need this?" is answerable without spelunking. The PII-segregated S3
  family is split out explicitly because Principle V requires it to
  live behind separate IAM — co-locating real credentials in a single
  `.env` would silently violate that rule, and the comment in
  `.env.example` makes that mistake hard to make.
- 🧪 Tests: None — documentation artifact. Manual checks performed:
    - PASS: every key has an empty placeholder (no leaked values).
    - PASS: `.env.example` is staged (not gitignored).
    - PASS: every key referenced in current `.mcp.json` is present
      (`GITHUB_TOKEN`, `DATABASE_URL`).
    - PASS: every key listed appears in spec.md or plan.md — none
      were invented from training-data memory.
- 📁 Files: `backend/.env.example` (new); this PHR.
- 🔁 Next prompts / actions:
    - As ADR-candidate decisions resolve (BSP choice, Raast PSO, NADRA
      aggregator), rename the placeholder variables to match the
      chosen vendor's documented name (e.g., `WHATSAPP_BSP_API_KEY`
      → `THREESIXTYDIALOG_API_KEY` if 360dialog wins).
    - Consider a `.env.staging.example` and `.env.prod.example` if/when
      environments diverge meaningfully (e.g., separate `DATABASE_URL`
      pools or per-env Sentry projects).
    - Add a pre-commit check that scans `.env.example` for any value
      that looks tokenish (e.g., > 16 chars of hex or `ghp_` / `sk-` /
      `xoxb-` prefixes) and blocks the commit. Cheap safety net.
- 🧠 Reflection: A `.env.example` is the cheapest, highest-leverage
  onboarding artifact in any project. Doing it early — before the
  first developer joins — also forces a deliberate accounting of what
  the system actually needs, which surfaced the PII-bucket separation
  (Principle V) as a config-level concern, not just an architectural
  one.

## Evaluation notes (flywheel)

- Failure modes observed: none in this run. Adjacent risk worth
  watching: it's easy for `.env` to drift from `.env.example` as new
  vars are added in code without updating the example. The pre-commit
  scanner suggested above would catch leaks; a separate
  `python-dotenv`-driven diff in CI could catch drift.
- Graders run and results (PASS/FAIL): n/a — documentation artifact.
- Prompt variant (if applicable): n/a.
- Next experiment (smallest change to try): wire a CI job that
  `grep`-extracts variable names from `.env.example` and from
  `services/**/*.py` `os.environ[...]` references, then fails if the
  symmetric difference is non-empty. Catches both "added a var to
  code but forgot the example" and "removed a var from code but the
  example still mentions it".
