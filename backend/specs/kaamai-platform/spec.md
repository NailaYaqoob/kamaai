# Feature Specification: Kaamai — AI-Powered Multilingual Service Orchestration Platform

**Feature Branch**: `kaamai-platform`
**Created**: 2026-05-14
**Status**: Draft
**Input**: Product specification for an AI-powered multilingual service orchestration platform for Pakistan's informal economy. Capabilities required: Urdu/Roman-Urdu/English support, provider ranking, dynamic pricing, scheduling, dispute handling, provider reputation, OpenAI Agents SDK, Google Antigravity orchestration.

---

## Product Vision

**Kaamai** ("kaam" — work, "ai" — AI) is a conversational marketplace that lets any Pakistani household, shop, or office hire a trusted service provider — electrician, plumber, AC tech, cook, tutor, mehndi artist, mazdoor, mechanic — by speaking or typing **one message in their natural language**: Urdu, Roman Urdu, English, or any mix.

Today, ~72% of Pakistan's non-agricultural employment is informal (PBS LFS 2024). Households find providers through neighbors, WhatsApp forwards, or roadside stalls; outcomes are unreliable, prices are negotiated under information asymmetry, and there is no portable reputation. Existing app-based marketplaces (Bykea, FindMyAdda, Mauqa, urban Careem categories) require literate, app-savvy users on both sides, and force English/Roman-Urdu UIs that exclude the majority.

Kaamai's wedge is **conversational, voice-first, agentic orchestration**:

- The customer says *"AC chal raha hai lekin thanda nahi ho raha, kal subah aana"* on WhatsApp or a voice call. An AI intake agent confirms the job, location, urgency, and budget in the same language.
- A matching agent ranks providers using a learned model over reputation, distance, completion rate, price, and live availability.
- A pricing agent quotes a transparent fair-range price with a learned market model, not a fixed rate-card.
- A scheduling agent books a window, respecting prayer times, load-shedding windows, and the provider's other jobs.
- During and after the job, monitoring and dispute agents handle complications.
- A long-running orchestration layer (Antigravity-style autonomous workflows) runs the operational back office: reconciliation with JazzCash/EasyPaisa/Raast, CNIC/NADRA verification, payout sweeps, fraud and collusion detection, and dispute investigation across multiple data sources.

**North Star**: Make every honest service provider in Pakistan more findable, more bookable, and more trusted than they can be on their own — and let any customer hire them with a single sentence.

**Strategic positioning**:

| Lever                          | Kaamai's stance                                                            |
|--------------------------------|----------------------------------------------------------------------------|
| Primary interface              | Conversational (WhatsApp, voice call, SMS, USSD-lite). App is optional.   |
| Language                       | Urdu, Roman Urdu, English, code-switched. Punjabi/Pashto/Sindhi in phase 2.|
| Trust mechanism                | Portable reputation + AI-mediated quoting + escrow on jobs > PKR 5,000.   |
| Pricing                        | Fair-range quote (band), bargaining allowed inside the band.               |
| Onboarding                     | Provider onboarded by another provider OR by voice agent in ~8 minutes.    |
| Payment                        | Cash-on-completion default; JazzCash/EasyPaisa/Raast for digital settlement.|

---

## Market Context

**Sized realities Kaamai must respect**:

1. ~75M households; tier-1 cities (Karachi, Lahore, Islamabad/Rawalpindi, Faisalabad, Multan, Peshawar) hold ~40% of urban demand.
2. ~190M mobile subscribers; ~125M 3G/4G data subscribers (PTA 2025). Smartphone penetration ~55% urban, ~30% rural.
3. **Feature phones still matter**: ~25% of urban service providers use feature phones or share-a-device patterns. SMS, IVR, and USSD-style menus remain critical.
4. **WhatsApp is universal**: ~95% of smartphone users have WhatsApp; voice notes are the dominant communication artifact in informal economies.
5. **Roman Urdu dominates digital text**, even when speakers are more fluent in Urdu script. Spelling is non-standardized (`acha`/`acha`/`achha`/`achaa`/`achaa hai`).
6. **Cash is king but digital is rising**: JazzCash + EasyPaisa wallets ≈ 100M; SBP Raast IDs ≈ 45M; ~PKR 30T processed digitally in 2024–25.
7. **Pakistan-specific service rhythms**: 5 daily prayers; Jummah ~30-min pause Fri 12:30–14:00; Ramadan flips working hours; load-shedding cycles by feeder; wedding season Oct–Mar; Eid week is the biggest demand surge of the year (cleaning, tailoring, mehndi, halwai).
8. **Address vagueness is structural**: "gali no 3, masjid ke saamne wala ghar, Allah Wasai Road" is the norm. GPS pins close the gap, but plus codes / saved pins / landmarks are the practical primary key.

These realities are the spec's hard constraints, not edge cases.

---

## User Personas

### Consumer personas

**P-C1: Rashida, 42, housewife, Lahore Township.** Has a 4-year-old Android, mostly uses WhatsApp and Facebook. Comfortable with voice notes in Urdu; types Roman Urdu slowly. Her primary jobs-to-be-done: AC servicing before summer, plumber for choked drain, monthly maid replacement, tailor for Eid.
- Pains today: Asks neighbors, calls 3–4 providers, no clear price, no recourse if they damage something.
- Win condition: One voice note → provider arrives within agreed window at agreed price band.

**P-C2: Bilal, 29, software engineer, Karachi DHA.** Smartphone-native, English/Roman-Urdu, used Careem & Foodpanda. Hires for: AC gas filling, generator service, mehndi artist for sister's wedding, monthly deep clean.
- Pains today: Inconsistent quality, surge pricing he can't verify, no service history.
- Win condition: App-based booking with reviews and a single tap to rehire.

**P-C3: Hajji Ashraf, 58, shopkeeper, Faisalabad Gulberg.** Owns a kiryana store. Speaks Punjabi at home, Urdu at work, reads Urdu, types Roman Urdu only when necessary. Hires for: electrician (UPS/inverter), CCTV technician, AC tech, occasional sign-painter.
- Pains today: Sales reps from "service centers" overcharge dramatically; he's lost trust.
- Win condition: Fixed-range quotes, escrow for jobs above PKR 5,000, and a person to call if it goes wrong.

**P-C4: Sana, 24, university student, Islamabad sector G-9.** Manages household services on behalf of parents who live abroad. English-first, comfortable with apps, pays via Raast/Card.
- Pains today: Cannot trust providers when she is not physically supervising.
- Win condition: Remote supervision — photos, geofencing, video call check-in, escrow release.

### Provider personas

**P-P1: Akram, 34, AC and refrigeration technician, Karachi Korangi.** 12 years experience. Owns a motorcycle, basic toolbox. Smartphone (entry-level Android), WhatsApp Business with a logo cobbled together by his nephew. Books ~6 jobs/day in summer, ~1/day in winter. Functionally illiterate in English; reads Urdu slowly; comfortable with voice notes and pictures.
- Pains today: Half his time is spent on the phone negotiating; cancellations are 30%+; he can't show off the 11 years of happy customers he has.
- Win condition: A WhatsApp bot that hands him pre-qualified jobs with a price, location, and ETA — and pays out reliably.

**P-P2: Bushra, 38, home-cook, Lahore Model Town.** Cooks home-style meals (daig orders, weekly tiffin). Female, family-controlled mobility. Speaks Urdu and Punjabi. Cannot accept jobs from male customers without family clearance.
- Pains today: No way to advertise safely; word-of-mouth is slow.
- Win condition: Female-only customer matching, family-visible booking, advance payment.

**P-P3: Faisal Crew, "Faisal Painters" — a 3-person crew lead by Faisal (29), Multan.** Mid-tier crew taking paint jobs PKR 8,000–80,000. They coordinate among themselves on a shared phone. Already on Facebook Marketplace and a couple of WhatsApp groups.
- Pains today: Customer ghosting after they buy paint; no advance; no way to scale.
- Win condition: Multi-day job management, milestone-based escrow, ability to list crew availability.

**P-P4: Saleem, 52, mazdoor (daily-wage laborer), Rawalpindi adda.** Stands at a fixed labor-pickup spot ("adda") at 6 AM. Feature phone, SMS-capable. Speaks Punjabi and broken Urdu. Cannot read; recognizes a few Urdu/Roman characters.
- Pains today: 1–3 day-gaps between jobs; no contracts; pay is whatever the contractor decides.
- Win condition: SMS or IVR notification "Today, 8 AM, Sector F-11, masonry, PKR 1,800, pickup from XYZ adda" → reply with `1` to accept.

### Operations personas

**P-O1: Operations agent, Kaamai HQ Karachi.** Handles escalations and disputes; reviews AI-flagged cases on a queue dashboard; speaks to providers in Urdu/Punjabi by voice. Needs all conversation context one click away.

**P-O2: Trust & safety analyst.** Investigates fraud, collusion, fake reviews, CNIC re-use, ghost providers. Uses Antigravity-style autonomous agents that pre-investigate cases overnight.

**P-O3: City launcher.** A field-ops manager who launches the platform in a new city; recruits the first 200 providers; runs the "provider-onboards-provider" referral flywheel.

---

## User Scenarios & Testing *(mandatory)*

### User Story 1 — Conversational job request in mixed Urdu/English (Priority: P1)

A consumer sends a WhatsApp voice or text message in Urdu, Roman Urdu, English, or any mix; an AI intake agent extracts intent, service category, urgency, location and price expectation; confirms ambiguity in the same language; and offers 2–3 ranked provider matches with quotes inside a transparent band.

**Why this priority**: This is the entire wedge. Without natural-language intake, Kaamai is just another rate-card app.

**Independent Test**: Send 50 representative real-world WhatsApp messages (Roman Urdu, Urdu script, voice notes, code-switched, with typos and slang) covering 12 service categories. ≥90% must produce a correctly-categorized, correctly-located, correctly-scoped job draft within 3 turns and ≤45 seconds median end-to-end.

**Acceptance Scenarios**:

1. **Given** a customer on WhatsApp, **When** they send *"Bhai AC theek karwana hai, gas khatam ho gayi shayad, kal subah 10 baje aana, ghar Gulshan-e-Iqbal Block 13D mein hai"*, **Then** the system creates a draft job with category=`AC-repair`, sub-category=`gas-refill-or-leak`, scheduled window=`tomorrow 09:30–11:00 PKT`, location=`Gulshan-e-Iqbal Block 13D, Karachi`, and replies with 3 ranked providers and a price band within 30 seconds.
2. **Given** an ambiguous request *"plumber chahiye"*, **When** received, **Then** the agent asks at most 2 follow-up questions in the same language register the customer used, before producing a job draft.
3. **Given** a voice note in mixed Punjabi-Urdu, **When** transcribed, **Then** the system either (a) handles it correctly, or (b) gracefully degrades to a human operator with the full context attached.
4. **Given** a request mentioning an out-of-scope task (e.g., illegal/dangerous work), **When** detected, **Then** the agent politely declines in the same language and offers no providers.

---

### User Story 2 — Provider receives and accepts a job on WhatsApp (Priority: P1)

A provider with only a feature-phone-or-WhatsApp setup receives a pre-qualified job card with location, scope, customer language preference, and a fair-range quote; they can accept, decline, or counter-propose in one tap or one SMS reply.

**Why this priority**: If providers can't easily accept jobs, supply collapses.

**Independent Test**: Onboard 30 providers across 6 categories. Send each 10 simulated jobs over a week. ≥85% accept-or-decline within median 4 minutes; <5% require manual intervention; SMS-only providers must achieve parity (within 15%) on accept latency vs. WhatsApp providers.

**Acceptance Scenarios**:

1. **Given** a job is ranked and offered to Provider A, **When** A taps "Accept" (or replies `1` via SMS), **Then** the job is locked to A within 2 seconds and the customer is notified.
2. **Given** A does not respond within the offer window (default 90 seconds), **When** the timer expires, **Then** the system silently routes to Provider B without informing the customer of the failure.
3. **Given** Provider A wants to counter-propose price or time, **When** A replies *"Theek hai lekin 11 baje aaonga, 2500 mein"*, **Then** the system parses the counter-offer and routes back to the customer for approval.

---

### User Story 3 — Dynamic, fair-range pricing (Priority: P1)

The system quotes a price band (e.g., PKR 1,800–2,400 for AC gas top-up in Karachi today), informed by category, sub-category, city zone, time of day, day of week, weather, season, provider tier, and live supply/demand. The band is transparent: customers see a low and a high, and the agent explains in their language *why* the price is what it is when asked.

**Why this priority**: Transparent pricing is the only way to break the information-asymmetry distrust that kills informal-economy marketplaces.

**Independent Test**: For 1,000 historical job records (from pilot data), the model's predicted band must contain the actual settled price ≥80% of the time. The band width must median ≤25% of the midpoint. The agent must be able to explain its price in plain Urdu/Roman-Urdu in <3 sentences for any sampled job.

**Acceptance Scenarios**:

1. **Given** a job in a low-supply zone on a 45°C summer afternoon, **When** quoted, **Then** the band shifts up but is capped against an anti-gouging ceiling (e.g., no more than 1.8× the 90-day median for that category-zone).
2. **Given** the customer asks *"Itna mehnga kyun?"*, **When** the explainer is triggered, **Then** the agent responds with 1–3 specific drivers ("garmi zyaada hai, supply kam hai, aapka area thoda door hai") rather than a generic apology.
3. **Given** the provider negotiates within the band, **When** the new price is still ≥ band-low, **Then** no platform approval is needed; if below band-low, the job is flagged for review.

---

### User Story 4 — Reputation-aware provider ranking (Priority: P1)

When multiple providers can serve a job, ranking maximizes the customer's expected outcome (job completion at quoted price and time with high satisfaction), not just nearest-or-cheapest. New providers get controlled exposure (explore/exploit) so the marketplace doesn't ossify around incumbents.

**Why this priority**: Reputation is the platform's compounding asset. The ranker is the algorithm that shapes provider behavior.

**Independent Test**: A/B the new ranker against a distance-only baseline on ≥10,000 jobs. Target: ≥15% lift in job-completion rate, ≥10 NPS-point lift, and ≥20% reduction in disputes — without dropping provider-side fairness (Gini of job allocation among same-tier providers should not increase by more than 5%).

**Acceptance Scenarios**:

1. **Given** Provider A has 200 jobs at 4.7★ and Provider B has 4 jobs at 5.0★, **When** ranked, **Then** A ranks higher because B's signal isn't yet statistically meaningful (Wilson lower bound).
2. **Given** a brand-new provider C with 0 jobs, **When** they are within radius and category, **Then** they receive an "explore" job allocation ~5–10% of eligible offers in their first 30 days, with risk-adjusted job selection (lower-value, shorter, easier).
3. **Given** Provider D's last 5 jobs include 2 customer-reported "didn't show up", **When** D appears in candidate sets, **Then** D is suppressed for ≥48 hours pending review.

---

### User Story 5 — Scheduling with Pakistan-specific time-respect (Priority: P2)

Bookings respect prayer windows, Jummah, load-shedding schedules by feeder, public holidays, weather, and provider-declared off-hours. The agent suggests realistic windows, not optimistic ones, and reschedules automatically when constraints change.

**Why this priority**: A booking that ignores load-shedding or Maghrib is a broken booking. Mid-priority because the P1 path can ship with simpler scheduling that improves over time.

**Independent Test**: Schedule 500 simulated jobs across cities & seasons. ≥95% of confirmed slots must not overlap with the customer's local Maghrib/Asr/Jummah windows or known load-shedding windows. ≥98% reschedule reliability when an upstream constraint (provider running late by ≥15 min) is detected.

**Acceptance Scenarios**:

1. **Given** a job request "today 5 PM" in Lahore in Ramadan, **When** Iftar is at 18:55, **Then** the slot suggestion is "5:00–5:45 PM ya phir 8:00 PM ke baad", not a generic 17:00–18:00.
2. **Given** the provider is running 20 minutes late on a previous job, **When** detected via GPS-trail, **Then** the next customer is auto-notified with a revised ETA and a one-tap reschedule option.

---

### User Story 6 — Dispute handling with AI-mediated resolution (Priority: P2)

Either party can raise a dispute in their language. An AI dispute agent assembles all evidence (chat log, voice notes, photos, GPS trail, before/after pictures, escrow state) into a case file, proposes a resolution (refund, partial refund, retry-with-different-provider, escalate-to-human), and acts within a cap; cases beyond cap go to a human ops agent with a pre-summarized decision-ready brief.

**Why this priority**: Without recourse, trust collapses. P2 because the P1 escrow + ratings already handle ~70% of cases; AI mediation is the lever that scales support cost down.

**Independent Test**: Run 200 historical disputes through the agent. ≥70% must reach the same outcome a human ops agent would, with average TTR ≤15 minutes (vs. current 36 hours). 100% of AI decisions must be reversible by a human within 7 days.

**Acceptance Scenarios**:

1. **Given** a customer complains "AC abhi bhi thanda nahi kar raha", **When** the agent reviews evidence (before/after photos, provider's own diagnostic note, repeat-call history), **Then** it either (a) auto-issues a retry-by-another-provider at no extra cost, (b) auto-refunds the labour portion, or (c) escalates with all evidence linked.
2. **Given** a provider says "customer ne pay nahi kiya", **When** escrow exists, **Then** the agent releases escrow to the provider after confirmation; if no escrow, it opens a structured payment dispute.
3. **Given** an ambiguous "he broke my fridge" claim, **When** monetary impact > PKR 10,000 OR involves bodily/property damage, **Then** AI must escalate to human, never auto-decide.

---

### User Story 7 — Provider onboarding via voice agent (Priority: P2)

A new provider can be onboarded by calling a number, speaking with a voice agent in Urdu/Punjabi/Pashto for ~8 minutes, and uploading CNIC + a 30-second skill-demo voice/video — all without a smartphone-app installation.

**Why this priority**: Reduces CAC dramatically and unlocks the feature-phone-only provider segment.

**Independent Test**: Onboard 100 providers via this flow in a pilot city; ≥80% complete the flow without human assistance; ≥90% pass CNIC/NADRA verification within 24 hours; ≥60% receive their first job within 7 days.

**Acceptance Scenarios**:

1. **Given** a provider dials the number and speaks Punjabi, **When** detected, **Then** the agent switches to Punjabi-Urdu mix immediately.
2. **Given** the provider's CNIC OCR fails, **When** confidence < threshold, **Then** the agent asks the provider to read CNIC digits aloud as a fallback.

---

### User Story 8 — Provider reputation: portable and verifiable (Priority: P3)

A provider's reputation is portable (visible across all jobs and customers, can be exported with the provider), verifiable (each rating ties back to a real, paid, completed job), and resistant to gaming (collusion detection, review spam detection, novelty bias correction).

**Why this priority**: P3 because the algorithm matters most after the first ~10K providers; pre-MVP a simple rating average is acceptable.

**Independent Test**: Inject 200 simulated fake-review attacks (sockpuppet customers, collusion rings, review-bombing) into a shadow environment; ≥95% must be detected and quarantined within 24 hours.

**Acceptance Scenarios**:

1. **Given** Provider X is rated by 8 different customers in 4 hours, all 5★, all paying minimum, **When** the collusion detector runs, **Then** X is quarantined for review.
2. **Given** Provider Y has 4.8★ across 200 jobs but suddenly receives 3 1★ ratings from 1-job-old customers within a day, **When** detected, **Then** the system applies a "potential review-bomb" suppression while flagging for human review.

---

### User Story 9 — Customer remote-supervision mode (Priority: P3)

Customers (often diaspora children supervising parents' households, or busy professionals) can monitor a job remotely: live ETA, GPS pin, "arrived" event, before/after photos auto-collected, optional 60-second video check-in, and one-tap escrow-release.

**Why this priority**: High delight, niche but expanding segment; differentiator vs. local incumbents.

**Independent Test**: 50 remote-supervision sessions; ≥90% trigger all expected events; ≥95% allow escrow release within 5 minutes of customer's first interaction with the post-job screen.

**Acceptance Scenarios**:

1. **Given** the remote-supervisor enables "live mode", **When** the provider arrives at the geofence, **Then** the supervisor receives a push notification with a photo and a one-tap "call provider" / "call household".

---

### Edge Cases

**Pakistan-specific & infrastructural**:

- **Load-shedding** kills mid-conversation: the scheduling and matching agents must persist conversation state across reconnects; partial inputs must auto-resume. Service responses must work over 2G (≤30 KB total payload per turn).
- **WhatsApp re-engagement window**: after 24 hours of no customer message, WhatsApp Business API requires a template message. Templates for "your provider is on the way", "review your job", "dispute update" must be pre-approved.
- **Address vagueness**: customer says *"masjid ke saamne wala ghar, Allah Wasai Road"* with no plus-code. System must: (a) ask for live-location share, (b) fall back to nearest landmark + provider call, (c) cache the resolved location to the household for re-use.
- **CNIC fraud**: same CNIC re-used by multiple "providers" — NADRA Verisys check + biometric voice/face capture at first onboarding + duplicate-detection job.
- **Power outage at customer's home** when the AC repair is the job — the technician needs to detect "no power, can't test" and the agent must reframe as a partial-completion, not a failure.
- **Provider on motorbike in rain** — auto-reschedule rule when monsoon advisory is active and the provider opts in.
- **Bargaining culture**: a fixed price feels suspicious. Always quote a band; allow in-band negotiation; flag attempts to go below band-floor.
- **Female-customer safety**: females-only-providers tag for certain categories (home-salon, tutor for girls, maid). Provider gender is a first-class field, never inferred.
- **Family approval**: female providers in conservative households may require a male family contact to confirm bookings; this is opt-in but must be a first-class workflow, not a hack.
- **Religious/cultural sensitivity**: never expose biradari/sect/caste/political affiliation as ranking signals, even if they correlate with outcomes. Pre-process training data to remove these as features.
- **Friday Jummah**: 30–60-min pause in scheduling Fri 12:30–14:00 across all Sunni-majority providers; configurable per provider.
- **Eid surge**: 5–8× demand for cleaning, mehndi, halwai, tailor in the week before each Eid. Pre-position capacity and surge-pricing caps must be in place 14 days prior.

**Conversational & language**:

- **Code-switched messages**: *"Boss main wo wala mistry chahiye jo last time aaya tha, but cheaper agar possible ho"*. NLU must resolve "wo wala mistry jo last time aaya tha" → previous provider lookup.
- **Pronoun-only follow-ups**: "us se phir bula do" with no antecedent in the current session must look back in the user's history.
- **Voice notes with background noise** (azan, traffic, generator hum): ASR must be tuned for these contexts; below-threshold confidence triggers a polite *"thoda dobara bata sakte hain?"*.
- **Roman Urdu spelling variance**: `achha`/`acha`/`accha`/`achaa` must collapse to one intent.
- **Mixed Arabic/Urdu numerals**: ١٢٠٠ vs 1200 vs "barah sau" must all parse.
- **Sarcasm and frustration**: *"bahut hi shaandar kaam kiya hai, fridge ab bilkul band ho gaya"* — sentiment classifier must detect negative-sarcasm, not be fooled by surface positivity.

**Marketplace integrity**:

- **Provider impersonation**: someone tries to use a star-provider's listing photo. Image-similarity check + on-call selfie challenge.
- **Fake jobs**: customer-side fraud — booking, cancelling repeatedly to harm provider stats. Anti-abuse: customer reputation also matters.
- **Job leakage / side-deals**: provider tries to take the customer off-platform after first job. Mitigation: feature for "rehire same provider" without leaving the platform; price-parity guarantee; long-tail of value-adds (escrow, reputation, dispute support) that erode side-deal attractiveness.
- **Ghost providers**: never show up but accept jobs to keep slots. Detection: no GPS movement post-accept; auto-decline after 2 incidents.
- **Collusion rings**: 5 providers and 5 fake customers cross-rating. Graph-anomaly detection.

**Trust & safety**:

- **Provider does property damage**: liability path: insurance partner for high-ticket categories; mandatory escalation; never AI-resolved if claim > PKR 10,000 or any injury claim.
- **Customer abusive language toward provider**: provider protected; abusive customer gets warned/banned.
- **Underage on either side**: blocked at onboarding by CNIC (DOB).
- **Female provider safety**: cannot dispatch to male-only households after Maghrib; emergency-contact panic button.

**System & ops**:

- **Agent loops**: an LLM agent gets stuck looping between intake and clarification. Hard cap of 5 turns before mandatory human or simplified fallback flow.
- **LLM provider outage**: graceful degradation to rules-based intake; only the language-detection and template-response paths stay live.
- **Cost runaway**: per-conversation token budget enforced; if exceeded, terminate with apology and human handover.

---

## Requirements *(mandatory)*

### Functional Requirements

**Intake & language**

- **FR-001**: System MUST accept customer requests via WhatsApp text, WhatsApp voice, in-app chat, IVR voice call, SMS, and web chat.
- **FR-002**: System MUST detect and respond in the customer's language register among `{ur, ur-roman, en, pa, ps, sd, code-mixed}`. Phase 1: ur, ur-roman, en, code-mixed.
- **FR-003**: System MUST extract from a single customer message: service category, sub-category, urgency, preferred time window, location (text or pin), gender preference (if stated), price expectation (if stated).
- **FR-004**: System MUST ask at most 2 clarifying questions before producing a draft job; if still ambiguous after turn 5 of the conversation, MUST hand over to a human.
- **FR-005**: System MUST persist conversation state across disconnects for ≥24 hours and seamlessly resume.

**Matching & ranking**

- **FR-006**: System MUST produce a ranked candidate list of providers given a draft job, scoring by expected outcome (completion × satisfaction × ETA × price-fit), with explore/exploit budget reserved for new providers.
- **FR-007**: System MUST never expose provider biradari, sect, caste, ethnicity, or political affiliation as a ranking input or output, even if such data exists in source records.
- **FR-008**: System MUST honor consumer gender-of-provider preference when stated (or required by category, e.g., home-salon for female customers).

**Pricing**

- **FR-009**: System MUST quote a price band (low, high) per job, with band width median ≤25% of midpoint.
- **FR-010**: System MUST cap pricing at no more than 1.8× the trailing 90-day median for that {category, city-zone}, except for declared emergency categories where the cap is 2.5×.
- **FR-011**: System MUST be able to explain its price in the customer's language using ≤3 plain-language drivers when asked.
- **FR-012**: System MUST allow in-band negotiation between customer and provider without platform approval.

**Scheduling**

- **FR-013**: System MUST not propose slots overlapping the customer's local prayer windows (Asr, Maghrib, Isha, Fajr — Fajr only if customer requested non-pre-dawn) by default; opt-out per customer.
- **FR-014**: System MUST not propose slots within Jummah window (Fri 12:30–14:00 local) for providers who have declared Friday observance; opt-out per provider.
- **FR-015**: System MUST adjust scheduling proposals during Ramadan to respect Sehri/Iftar windows per city.
- **FR-016**: System MUST detect load-shedding-affected slots from feeder schedules where data exists and warn customer/provider, with a one-tap reschedule.
- **FR-017**: System MUST detect a running-late provider via GPS drift ≥15 minutes against ETA and notify the customer proactively.

**Dispute handling**

- **FR-018**: System MUST allow either party to raise a dispute in their language via the same channels listed in FR-001.
- **FR-019**: System MUST assemble a dispute case file from all available evidence (chat, voice, GPS, photos, escrow state).
- **FR-020**: System MUST auto-resolve disputes only within a per-decision cap (default PKR 5,000) and within categories whitelisted for AI resolution; all other cases MUST escalate to a human ops agent with a pre-summarized brief.
- **FR-021**: System MUST allow human reversal of AI dispute decisions within 7 days.

**Reputation**

- **FR-022**: System MUST attach every rating to a verifiable, completed, paid job; ratings without that anchor MUST be rejected.
- **FR-023**: System MUST compute provider scores using a confidence-aware aggregator (e.g., Wilson lower bound or Bayesian prior), not a raw average.
- **FR-024**: System MUST run a daily collusion-detection and review-spam-detection job; flagged accounts MUST be auto-quarantined pending human review.
- **FR-025**: System MUST allow a provider to export their reputation as a signed, verifiable artifact.

**Provider lifecycle**

- **FR-026**: System MUST verify provider identity via CNIC + NADRA Verisys at onboarding; biometric (face or voice) at first onboarding to prevent CNIC re-use.
- **FR-027**: System MUST support provider onboarding via a voice-call agent without requiring an app install.
- **FR-028**: System MUST send job offers to providers via WhatsApp (default), SMS (fallback), and IVR (feature-phone-only providers).
- **FR-029**: System MUST allow one-tap accept and one-tap counter-propose (price or time) on each offer.

**Payments & escrow**

- **FR-030**: System MUST support cash-on-completion as the default settlement.
- **FR-031**: System MUST support digital settlement via JazzCash, EasyPaisa, Raast, and card.
- **FR-032**: System MUST offer escrow on jobs above PKR 5,000; escrow MUST release on customer confirmation OR auto-release at T+72h after job completion if no dispute is raised.
- **FR-033**: System MUST settle provider payouts on T+1 working day for digital jobs.

**Trust & safety**

- **FR-034**: System MUST never auto-decide disputes involving bodily injury, property damage > PKR 10,000, or any reported criminal conduct.
- **FR-035**: System MUST provide an in-conversation panic button for both customers and providers that triggers human contact within 60 seconds.
- **FR-036**: System MUST log every AI agent decision with inputs, model version, and rationale for auditability for ≥3 years.

**Compliance & data**

- **FR-037**: System MUST comply with Pakistan's Personal Data Protection Bill (when enacted) and PECA where applicable; PII MUST be encrypted at rest and in transit.
- **FR-038**: System MUST store CNIC images in a separately-keyed encrypted store with access auditable per-row.

### Key Entities

- **User**: Either a customer or a provider; identified by phone number; carries language preferences, gender, KYC state. Customers can have multiple **Households**.
- **Household**: A saved location with landmarks, GPS pin, plus-code, optional photos, family-contacts. The natural primary key for re-use.
- **Provider**: A user with provider attributes — categories, skills, rates, service-radius, working-hours, gender, family-approval contacts, vehicle, CNIC-verified flag, reputation aggregate.
- **Crew**: A group of providers led by a Crew-Lead (for paint, construction, shifting). Members can be active/inactive.
- **Category**: A service taxonomy node (e.g., `home/electrical/inverter-repair`).
- **Job**: A unit of work — created from a customer message, transitions through `draft → quoted → offered → accepted → in_progress → completed → settled` (and side branches: `cancelled`, `disputed`, `refunded`).
- **Offer**: A specific provider's quote for a job, with a price (single number inside the band), an ETA, and a TTL.
- **PriceBand**: The {low, high} envelope quoted to the customer, with the inputs (drivers) that produced it.
- **Conversation**: All turns of a single user-system or user-provider exchange across channels, with provenance.
- **Message**: A single utterance, with original text, normalized text, detected language, ASR transcript (if voice), embeddings, intent classification.
- **Rating**: Anchored to a settled Job; rater is Customer or Provider; carries score, text, tags, signed.
- **Dispute**: A claim by one party against another; carries case file, AI decision, human review state, resolution.
- **Escrow**: A held balance against a Job, with release rules and timeline.
- **Payment**: A transaction — incoming from customer, outgoing to provider, fees, taxes.
- **ReputationEvent**: An atomic event that changes a provider's reputation (rating, complaint, no-show, dispute outcome). Reputation is computed from the event log, never stored as a single mutable number.
- **AgentRun**: A traceable execution of an OpenAI Agents SDK agent, with inputs, outputs, tool calls, cost, version.
- **OpsWorkflow**: An Antigravity-orchestrated long-running workflow (KYC verification, payout sweep, reconciliation, dispute pre-investigation), with state and resumable checkpoints.

---

## Success Criteria *(mandatory)*

### Measurable Outcomes

**Product**

- **SC-001**: ≥90% of in-language requests across {Urdu, Roman Urdu, English, code-mixed} reach a correctly-categorized draft job within 3 conversational turns.
- **SC-002**: Median time from first customer message to provider-accepted offer ≤4 minutes for 80% of P1-tier categories.
- **SC-003**: ≥70% of providers complete onboarding via the voice agent without human assistance.
- **SC-004**: ≥85% of first-time customers re-book within 60 days.
- **SC-005**: Net Promoter Score ≥+45 by month 12 in launch cities.

**Quality**

- **SC-006**: Job completion rate (offered → completed-and-paid) ≥75% by month 6, ≥85% by month 12.
- **SC-007**: Dispute rate ≤4% of completed jobs by month 12.
- **SC-008**: AI dispute auto-resolution agreement with human reviewer ≥70% on a quarterly audit.

**Trust & safety**

- **SC-009**: Fraud loss ≤0.3% of GMV.
- **SC-010**: ≥95% of collusion/review-spam attacks detected in a quarterly red-team exercise.
- **SC-011**: Zero unresolved critical safety incidents (injury/property damage > PKR 50K) without human ops involvement within 1 hour.

**Marketplace economics**

- **SC-012**: Median provider weekly earnings ≥1.4× their pre-platform reported baseline by month 9.
- **SC-013**: Gini coefficient of job allocation among same-tier providers ≤0.45.
- **SC-014**: Take rate sustained at 12–15% blended without active provider churn exceeding 10%/quarter.

**Scale & performance**

- **SC-015**: System handles 50,000 concurrent conversations and 10,000 jobs/hour at peak (Eid surge) without p95 user-facing latency exceeding 3 seconds per turn.
- **SC-016**: 2G network performance: all critical screens ≤30 KB per turn; ≤5s end-to-end median round-trip on 2G.
- **SC-017**: LLM cost per completed job ≤PKR 25 (≤2% of median ticket size).

**Coverage & growth**

- **SC-018**: Launch cities: Karachi, Lahore, Islamabad/Rawalpindi by month 3; Faisalabad, Multan, Peshawar by month 9.
- **SC-019**: ≥15,000 active providers across ≥40 categories by month 12.
- **SC-020**: ≥500,000 MAU customers by month 18.

---

## Out of Scope (Phase 1)

- Punjabi, Pashto, Sindhi, Balochi NLU as primary registers (phase 2; understanding-only in phase 1).
- Provider-to-provider B2B services (we focus on consumer-to-provider).
- Inventory/parts marketplace (we route to existing suppliers).
- Cross-city logistics (Bykea-style intercity).
- Health/medical services beyond basic home-nurse and physiotherapy (regulatory complexity).
- Native iOS app (phase 1 is WhatsApp + responsive web + Android-light).

---

## Open Questions / NEEDS CLARIFICATION

- **NC-1**: Insurance partner for high-ticket categories (paint, construction labor) — required by FR-034? [Risk: launch blocker if needed at MVP.]
- **NC-2**: NADRA Verisys access tier — direct, via aggregator, or KYC-as-a-service vendor? [Cost & latency varies 10x.]
- **NC-3**: Female-provider mahram/family-contact workflow — defaults? Configurable per provider? [Cultural sensitivity.]
- **NC-4**: Customer reputation surfacing — show customer rating to providers before they accept? [Likely yes; could chill onboarding.]
- **NC-5**: Antigravity vs. self-hosted Temporal for ops workflow orchestration — see plan.md §6 and risks.
