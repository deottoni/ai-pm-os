# Example: AI Receptionist — Home Services Company

> Hypothetical initiative. All names, metrics, and details are illustrative. Designed to show a complete end-to-end pipeline run using the AI-PM-OS framework.

---

## Initiative Context

**Company:** FixRight — a regional home services marketplace operating in 4 markets (Toronto, Vancouver, Calgary, Ottawa). Connects homeowners with vetted contractors for HVAC, plumbing, electrical, and general repair.

**Core business model:** Lead marketplace. Revenue from contractor subscription fees ($149–$499/month) and per-lead charges ($8–$22 per routed lead). 40% of calls from homeowners are for lead intake and booking. 60% are for status updates and reschedule requests.

**Problem trigger:** Inbound call volume exceeds front-desk capacity during peak hours (7–9am, 5–7pm). 23% of calls go unanswered. Missed calls convert to competitor bookings at a rate of ~38% (tracked via callback survey). Estimated monthly lost revenue: $47,000.

---

## HANDOFF BLOCK: Opportunity

```
- initiative_name: AI Receptionist — FixRight Inbound Call Handling
- selected_opportunity: Voice AI agent to handle inbound booking, status, and reschedule calls without human intervention
- target_customer: Homeowners calling to book or manage service appointments
- primary_value_mechanism: Capture missed calls → convert to booked leads → recover lost contractor-billable revenue
- monetization_model: Revenue recovery (existing leads not being captured). Secondary: contractor upsell (faster booking → higher NPS → lower churn).
- defensibility_angle: Proprietary contractor availability data + call history creates personalized scheduling advantage over generic voice AI
- baseline_metrics:
    - inbound call volume: 1,840/month (value: 1840, confidence: high)
    - unanswered call rate: 23% (value: 0.23, confidence: high)
    - missed call → competitor conversion rate: 38% (value: 0.38, confidence: med)
    - estimated monthly lost revenue: $47,000 (value: 47000, confidence: med)
    - average booking value (contractor lead fee): $14 (value: 14, confidence: high)
- key_risks: Voice AI trust gap with older homeowner demographic; contractor availability data freshness; call routing accuracy for complex multi-trade requests
- assumptions:
    - Missed call volume calculated from call log analysis (Aug–Oct)
    - Competitor conversion rate from callback survey (n=112)
    - Lead value based on trailing 90-day average
- open_questions:
    - What % of calls require multi-turn clarification (e.g., "I need a plumber but also an electrician")?
    - Is contractor availability data real-time or batch-updated?
```

---

## HANDOFF BLOCK: AI-Use-Case-Judge

```
- initiative_name: AI Receptionist — FixRight Inbound Call Handling
- ai_recommendation: Proceed with AI — strong fit
- scope_level: Level 2 — AI handles defined tasks with hard escalation on ambiguity
- justification:
    - Problem is probabilistic: caller intent varies; AI can classify and route
    - Pattern recognition creates value: booking and reschedule patterns are learnable
    - Rules-based IVR already tested and failed (contractor churn from poor UX)
    - Data exists: 18 months of call recordings, booking history, contractor schedules
    - Cost justified: $47K/month at risk; voice AI at scale costs ~$0.08–0.14/call
- guardrails_applied:
    - Confidence threshold: escalate to human if intent classification confidence < 0.72
    - Hard escalation: all complaint calls, cancellation-with-dispute, any caller requesting human
    - Scope limit: booking, status inquiry, reschedule only — no pricing discussions, no contractor vetting
- exclusions: Do not use AI for outbound calls, contractor onboarding, or payment disputes
- open_questions: None — proceed
```

---

## HANDOFF BLOCK: Agent-System-Blueprint

```
- initiative_name: AI Receptionist — FixRight Inbound Call Handling
- system_objective: Answer inbound calls, classify intent, complete booking/status/reschedule tasks, escalate appropriately
- input_types: Voice (telephony), caller ID, booking reference number
- tool_dependencies:
    - booking_lookup_api: retrieve existing appointment by caller ID or reference
    - availability_api: query contractor availability by trade, date, postal code
    - booking_write_api: create or modify appointments
    - escalation_transfer: live transfer to human agent
- memory_design: Per-call session memory only; no persistent caller profile in v1
- confidence_scoring: Intent classification confidence scored 0–1; threshold 0.72 for autonomous action
- escalation_logic:
    - Soft: "Let me get someone who can help with that" — transfers with context summary
    - Hard: Immediate transfer on complaint signal, dispute keyword, or 2x failed intent classification
    - Revenue protection: any call involving contractor billing or payment routes to human
- failure_modes:
    - Speech-to-text failure → retry once → transfer
    - Availability API timeout → inform caller of delay → offer callback
    - Booking write failure → do not confirm booking → escalate
- open_questions: None — proceed
```

---

## HANDOFF BLOCK: Evaluation-Plan

```
- initiative_name: AI Receptionist — FixRight Inbound Call Handling
- primary_success_metrics:
    - call_resolution_rate: % of inbound calls fully resolved by AI without escalation
      baseline: 0% (no AI today), target: ≥62% at 60 days post-launch
      measurement: (calls_completed_autonomously / total_ai_handled_calls)
    - missed_call_rate: % of inbound calls unanswered
      baseline: 23%, target: ≤4% at 60 days post-launch
      measurement: (unanswered_calls / total_inbound_calls)
- guardrail_metrics:
    - escalation_rate: target ≤28%; alert if >35% sustained 3+ days
    - booking_error_rate: bookings created in error or double-booked; ceiling 0.5%
    - cost_per_interaction: ceiling $0.18/call; alert at $0.22
    - caller_dissatisfaction_rate: post-call survey score <3/5; ceiling 8%
- offline_eval_plan:
    - dataset: 400 anonymized call transcripts (Aug–Oct), stratified by intent type
    - edge cases: multi-trade requests, callers with accents, partial booking references, complaint signals
    - scoring: intent classification accuracy, booking write accuracy, appropriate escalation rate
    - pass threshold: ≥88% intent accuracy, ≥95% booking write accuracy, ≥94% escalation accuracy
    - human review: 40 calls reviewed by ops team lead before launch
- online_eval_plan:
    - stage 1: internal (ops team test calls, 1 week)
    - stage 2: 15% of inbound traffic (2 weeks, Toronto market only)
    - stage 3: 40% ramp if guardrails hold, then full rollout
- kill_criteria:
    - booking_error_rate exceeds 1% for 48+ hours
    - escalation_rate exceeds 45% for 5+ consecutive days
    - caller_dissatisfaction_rate exceeds 15%
    - cost_per_interaction exceeds $0.30 at any point
    - any regulatory or privacy incident
- cost_model:
    - cost_per_interaction: $0.11 estimated (voice AI provider + telephony + infra)
    - cost_per_successful_outcome: $0.18 (accounting for escalation overhead)
    - monthly_budget_ceiling: $3,200 at full volume
- latency_targets:
    - first_response: ≤1.2 seconds after greeting detection
    - booking_confirmation: ≤3 seconds after final confirmation
    - escalation_transfer: ≤4 seconds from trigger to human pickup
- assumptions:
    - Call volume stable at 1,840/month (value: 1840, confidence: high)
    - Voice AI provider pricing at $0.06/minute (value: 0.06, confidence: med — subject to contract)
    - Average call duration: 2.8 minutes (value: 2.8, confidence: med)
- open_questions: None — proceed
```

---

# One-Pager Output

## Version 1: Executive One-Pager

### Initiative Overview

- **Problem:** FixRight misses 23% of inbound calls during peak hours. Those callers book with competitors at a 38% rate. Estimated monthly lost revenue: $47,000.
- **Target Segment:** Homeowners calling to book, check status on, or reschedule a service appointment.
- **Why Now:** Call volume grew 31% YoY. Adding headcount costs $52K+/year per agent. AI solves the capacity problem at ~$3,200/month.

### Opportunity

- **Selected Opportunity:** Voice AI agent handling inbound booking, status, and reschedule calls autonomously
- **Value Mechanism:** Convert previously unanswered calls into booked leads. Each recovered call is worth $14 in contractor lead fees.
- **Revenue Impact Logic:** Recovering 50% of missed calls at current volume = ~310 additional leads/month = ~$4,340/month recovered. Payback within the first month of stable operation.

### AI Justification

- **Why AI is appropriate:** Intent classification (book / status / reschedule) is a well-bounded probabilistic problem. Call patterns are learnable. 18 months of training data available. Rules-based IVR already tested and drove contractor churn.
- **Scope level:** Level 2 — AI handles defined tasks; hard escalation on ambiguity or complaint signal.
- **Guardrails:** Confidence threshold at 0.72. Immediate human transfer for complaints, disputes, payment topics, or 2x failed classification.

### System Overview

- **What the system does:** Answers inbound calls, classifies intent, queries contractor availability, writes bookings, and handles reschedule requests — without human involvement for in-scope calls.
- **Escalation approach:** Soft transfer with context summary for uncertain intent. Hard transfer for complaints and out-of-scope requests.
- **Trust protection:** No AI confirmation without successful booking write. Caller always offered human option.

### Evaluation & Metrics

- **Primary metrics:** Call resolution rate (target ≥62%) | Missed call rate (target ≤4%)
- **Guardrails:** Escalation rate ≤28% | Booking error rate ≤0.5% | Cost/call ceiling $0.18
- **Kill criteria:** Booking errors >1% sustained 48hrs | Escalation rate >45% sustained 5 days | Any privacy incident

### Economics

- **Cost per interaction:** $0.11 estimated
- **Expected impact:** $4,340+/month recovered revenue; $3,200/month AI cost → net positive from month 1
- **Break-even:** Requires ~229 recovered bookings/month. Current missed call volume suggests 420 recoverable calls/month — 2x the break-even threshold.

### Key Risks

- **Risk 1:** Caller trust gap — older demographic may reject voice AI. Mitigation: prominent "press 0 for human" option at all stages.
- **Risk 2:** Contractor availability data staleness. Mitigation: availability API SLA defined in integration spec; stale data triggers fallback to human.

---

## Version 2: Structured LLM Summary

```
- initiative_name: AI Receptionist — FixRight Inbound Call Handling
- primary_problem: 23% of inbound calls unanswered during peak hours; ~$47K/month in lost bookings
- target_customer: Homeowners calling to book, check status, or reschedule home services
- primary_value_mechanism: Capture missed calls → convert to booked leads → recover lost contractor lead revenue
- ai_scope_level: Level 2 — autonomous on defined tasks, hard escalation on ambiguity
- system_objective: Answer inbound calls, classify intent, complete booking/status/reschedule tasks without human involvement for in-scope calls
- confidence_thresholds: 0.72 for autonomous action; below triggers soft or hard escalation
- primary_success_metrics:
    - call_resolution_rate: target ≥62% at 60 days
    - missed_call_rate: target ≤4% at 60 days
- guardrail_metrics:
    - escalation_rate: alert >35%, ceiling 45%
    - booking_error_rate: ceiling 0.5%
    - cost_per_interaction: ceiling $0.18
    - caller_dissatisfaction_rate: ceiling 8%
- cost_per_interaction: $0.11 (value: 0.11, confidence: med)
- cost_per_success: $0.18 (value: 0.18, confidence: med)
- latency_targets: first_response ≤1.2s | booking_confirmation ≤3s | escalation_transfer ≤4s
- kill_criteria:
    - booking_error_rate >1% for 48hrs
    - escalation_rate >45% for 5 consecutive days
    - caller_dissatisfaction >15%
    - cost_per_interaction >$0.30
    - any privacy or regulatory incident
- key_risks: Caller trust gap (older demographic) | Availability data staleness | Multi-trade request classification
- assumptions:
    - Call volume stable at 1,840/month (confidence: high)
    - Voice AI provider at $0.06/min (confidence: med)
    - Average call duration 2.8 min (confidence: med)
    - Missed call competitor conversion 38% (confidence: med — survey n=112)
```

---

# Case Study Output

## Version 1: Internal Case Study

### Overview

- **Initiative:** AI Receptionist — FixRight Inbound Call Handling
- **Timeline:** 6 weeks from scoping to full rollout
- **Target Segment:** Homeowners booking or managing home services appointments
- **Strategic Goal:** Recover $47K+/month in missed-call revenue without adding headcount

---

### Problem

FixRight's front-desk team of 3 FTEs handles ~1,840 inbound calls/month. During peak windows (7–9am, 5–7pm), capacity is exceeded. 23% of calls go unanswered. Of those callers, 38% book with a competitor within 24 hours.

Revenue stakes: ~420 missed calls/month × $14 average lead fee × 38% competitor conversion = ~$2,234/month in directly attributable lost lead revenue. Including downstream contractor churn from poor booking experience, the full exposure is estimated at $47,000/month.

Rules-based IVR had been tested previously. It reduced contractor satisfaction (NPS dropped 12 points) without reducing missed call volume meaningfully. Contractors reported that homeowners hung up and called competitors rather than navigate the IVR tree.

---

### Opportunity

Three paths were evaluated:

1. **AI Voice Agent** — handle booking/status/reschedule autonomously
2. **Expanded Headcount** — hire 1 additional FTE
3. **Async Callback Queue** — capture missed callers for scheduled callback

AI voice agent selected. Rationale: only option that addresses real-time call capacity, recovers revenue immediately, and scales without linear cost. Headcount at $52K+/year exceeds AI cost by 16x. Callback queue has 22% callback completion rate based on prior test — insufficient to recover most missed calls.

Monetization model: cost recovery (existing revenue not being captured, not new revenue). ROI positive if ≥229 bookings/month recovered from previously missed calls.

---

### AI Justification

**Why AI was appropriate:**

- Intent classification is a bounded probabilistic problem (book / status / reschedule covers 91% of inbound call intents based on log analysis)
- 18 months of call recordings provide supervised learning signal
- Booking and availability query are well-defined tool calls — no free-form generation required
- Rules-based IVR already proven insufficient
- Latency requirements compatible with voice AI (≤1.2s first response achievable)

**Scope applied:** Level 2. AI handles in-scope tasks autonomously. Escalation designed for ambiguity, complaint signals, and out-of-scope requests. No AI involvement in pricing, billing, or contractor vetting.

**Guardrails applied:**
- Confidence threshold 0.72 — below this, soft or hard transfer
- Complaint signal keywords trigger immediate human transfer
- No booking confirmation without successful write API response

---

### System Architecture

- **Input layer:** Telephony (Twilio) → speech-to-text → intent classifier
- **Processing layer:** LLM with structured tool use (booking lookup, availability query, booking write)
- **Tool orchestration:** Sequential — classify intent → query context → execute action → confirm
- **Confidence scoring:** Intent classification outputs 0–1 score; thresholded at 0.72
- **Escalation design:** Soft transfer with context summary packet (caller ID, intent, partial booking state). Hard transfer on complaint signal or threshold miss.

---

### Evaluation Strategy

**Offline evaluation:**
- 400 anonymized call transcripts stratified by intent type
- Edge cases included: multi-trade requests, accented speech, partial booking references, complaint signals
- Pass thresholds: ≥88% intent accuracy, ≥95% booking write accuracy, ≥94% escalation accuracy
- 40 calls human-reviewed by ops team lead before stage 1

**Online evaluation:**
- Stage 1: Internal test calls (1 week)
- Stage 2: 15% traffic, Toronto market only (2 weeks)
- Stage 3: 40% ramp → full rollout on guardrail confirmation

**Rollout method:** Feature flag via LaunchDarkly. Holdout group: 10% of calls kept on human handling through 60-day evaluation window for baseline comparison.

**Kill criteria:** Defined before launch. Board-level sign-off not required; VP Ops is decision owner.

---

### Metrics & Outcomes

#### Baseline (pre-launch)
- Inbound call volume: 1,840/month
- Unanswered call rate: 23% (423 calls/month)
- Call resolution rate (human): 77%
- Average handling time: 4.1 minutes
- Estimated lost revenue: $47,000/month
- Cost per handled call (human): $1.84 (loaded headcount / call volume)

#### Post-Launch (Day 60, full rollout)
- AI call resolution rate: 67% (value: 0.67, confidence: high)
- Missed call rate: 3.8% (value: 0.038, confidence: high)
- Escalation rate: 24% (value: 0.24, confidence: high)
- Booking error rate: 0.2% (value: 0.002, confidence: high)
- Caller dissatisfaction rate: 6.1% (value: 0.061, confidence: med)
- Cost per AI-handled interaction: $0.13 (value: 0.13, confidence: high)
- Recovered bookings/month: ~380 (value: 380, confidence: med)
- Recovered revenue/month: ~$5,320 (value: 5320, confidence: med)
- Net monthly economics: +$2,120 after AI costs

#### Notable adjustment at Day 21:
Escalation rate was running at 31% during week 3, above the 28% target. Root cause: multi-trade requests ("I need a plumber AND an electrician") were triggering escalation on the "and" conjunction, classified as ambiguous intent. Fix: added multi-trade intent class to classifier. Escalation rate dropped to 24% within 5 days of retraining.

---

### Economic Analysis

- Cost per interaction: $0.13 (within $0.18 ceiling)
- Cost per successful booking: $0.19
- Human handling cost per call (retained for out-of-scope): $1.84
- Monthly AI cost: $2,394 at 1,840 calls/month
- Recovered revenue (Day 60): $5,320/month
- Net monthly: +$2,126 above AI costs
- Sensitivity: if call volume doubles, AI cost scales linearly; human escalation cost grows sub-linearly (fewer complex calls per agent). Economics improve at scale.

---

### Risks & Failures

**What didn't work:**
- Multi-trade intent classification initially undertrained. Required a targeted retraining cycle at Day 21.
- Availability API had a 6-hour batch refresh lag that caused 11 bookings in week 1 to be confirmed against stale data. Contractor had to manually reschedule. Fixed by moving to real-time availability pull with 30-second TTL cache.

**Where risk materialized:**
- Caller trust gap less significant than modeled. 6.1% dissatisfaction was below the 8% ceiling. Demographic concern (older callers) did not materialize as a major driver — primary dissatisfaction driver was call transfer wait time (>4 seconds).

**What was adjusted:**
- Escalation transfer latency reduced from average 4.8s to 3.1s by pre-loading agent context packet before call pickup rather than during.

---

### Lessons Learned

**Strategic:**
- AI voice agents are viable for booking-heavy inbound flows when intent space is bounded. Level 2 scope (autonomous + structured escalation) is the right starting point — full autonomy at launch would have increased risk with minimal additional revenue.

**System design:**
- Real-time data dependency (availability API) must be contractually SLA'd before launch — batch updates are not acceptable for voice booking confirmation.
- Multi-trade intent class should be in the initial training set for any multi-service platform.

**Escalation insights:**
- Transfer latency is as important as escalation accuracy. Callers are tolerant of being transferred; they are not tolerant of dead air or hold music.

**Evaluation insights:**
- Holdout group was essential. The 10% human-handled cohort provided a clean baseline for measuring AI lift on resolution rate and missed-call reduction. Without it, attribution would have been unclear.

**Economic insights:**
- Break-even modeling was conservative — actual recovered revenue exceeded the model by 23% due to underestimating competitor conversion rate. Updating the model with 90-day post-launch data would give a more accurate forward projection.

---

## Version 2: Public-Safe Case Study

### AI Receptionist for a Home Services Marketplace

---

### Context

A regional home services marketplace connecting homeowners with contractors across four markets. Revenue from contractor subscriptions and per-lead fees.

---

### Problem

Peak-hour call volume exceeded front-desk capacity. A significant portion of inbound calls went unanswered, with most callers converting to competitors within 24 hours. Estimated monthly revenue exposure: substantial. Adding headcount had been evaluated but cost was not justified given call volume variability.

---

### Approach

Designed and deployed a Level 2 voice AI agent to handle booking, status inquiry, and reschedule calls autonomously.

Key design decisions:
- Bounded intent scope (3 primary intents covering >90% of call volume) — no open-ended conversation
- Confidence threshold for autonomous action; structured escalation below threshold
- Hard escalation on complaint signal, payment discussion, or out-of-scope request
- Real-time integration with contractor availability and booking systems
- 10% holdout group maintained through 60-day evaluation window

Rollout: internal testing → 15% traffic in one market → full ramp on guardrail confirmation.

---

### Safeguards

- AI does not confirm bookings without a successful write to the booking system
- Immediate human transfer for any complaint signal or payment mention
- Caller always offered human option at any point in the flow
- Kill criteria defined and communicated to ops team before launch
- Escalation rate and booking error rate monitored daily with defined alert thresholds

---

### Impact

- Missed call rate reduced from 23% to under 4% within 60 days
- AI resolved 67% of inbound calls without human involvement
- Cost per AI-handled call significantly below cost per human-handled call
- Net positive unit economics within the first full month of stable operation
- One retraining cycle required at Day 21 (multi-trade intent class added)

---

### Key Takeaways

- Level 2 scope (defined tasks + structured escalation) is the right entry point for voice AI in high-stakes booking environments. Full autonomy at launch is not necessary to capture most of the value.
- Real-time data dependencies must be resolved before launch — a batch-refreshed availability API will create booking errors that damage trust faster than missed calls.
- Holdout groups are non-negotiable for measuring AI lift. Without a clean baseline comparison, it is impossible to distinguish AI improvement from seasonal variation or other factors.
