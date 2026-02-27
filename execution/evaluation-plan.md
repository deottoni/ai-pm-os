# Evaluation-Plan.md

> This document follows the LLM execution contract defined in `/Foundation/LLM-Runbook.md` and `/Foundation/Placeholder-Guide.md`.

---

## 1. Purpose

This document defines how the initiative will be evaluated and governed.

It specifies:

- Offline evaluation plan (before launch)
- Online evaluation plan (after launch)
- Metrics definitions
- Guardrail metrics
- Kill criteria
- Cost model (per interaction, per outcome)
- Latency targets and constraints
- Monitoring + alerting principles

No initiative proceeds to build artifacts without this.

---

## 2. When To Use

Use after completing:

- Agent-System-Blueprint.md
- Escalation-Trust-Architecture.md

This is Step 7 in the Execution pipeline.

Do not proceed to One-Pager / PRD without evaluation discipline.

---

## 3. Inputs Required

Paste the HANDOFF BLOCKS from:
- Agent-System-Blueprint.md
- Escalation-Trust-Architecture.md

You can paste both, one after the other.

{{Paste HANDOFF BLOCKS here}}

If required fields are missing:
→ The LLM must ask clarification questions before proceeding.

---

## 4. Required Placeholders

The following must be present:

- {{system_objective}}
- {{observability_metrics}}
- {{confidence_thresholds}} or {{confidence_bands}}
- {{escalation_rules}}
- {{latency_constraints}} (even if “unknown”)
- {{baseline_metrics}} (even if partial)

If missing:
→ Ask before proceeding.

---

## 5. LLM Execution Mode (Question-First)

If unclear:

- What “success” means numerically
- Baseline values (current performance)
- Acceptable error rates
- Cost budget constraints
- Latency tolerance
- Rollout risk tolerance

The model must:
1. Ask up to 10 clarifying questions.
2. Wait for answers.
3. Then produce the plan.

Do not invent baseline conversion rates or volumes.

---

## 6. Instructions to LLM

Create a complete evaluation plan:

1. Define success metrics (primary + secondary)
2. Define guardrail metrics (trust, safety, cost)
3. Define offline evaluation strategy
4. Define online evaluation strategy
5. Define segmentation strategy (who gets what)
6. Define kill criteria
7. Define cost model and budgets
8. Define latency targets and failure handling
9. Define monitoring and alert thresholds

Be explicit with metric definitions.
Avoid generic metrics without measurement method.

---

## 7. Output Format

### Evaluation Goals

- Objective:
- What must be true to declare success:

---

### Primary Success Metrics (Outcome Metrics)

For each metric:

- Metric name:
- Definition:
- How measured (event / calculation):
- Baseline (value: {{baseline}}, confidence: {{confidence}}):
- Target:
- Evaluation window:

Include 1–2 primary metrics.

---

### Secondary Metrics (Supporting)

Same structure. Include 3–6.

---

### Guardrail Metrics

Must include:

#### Trust / UX Guardrails
- Escalation rate limits
- Customer dissatisfaction signals
- Repeat failure loops

#### Quality Guardrails
- Error rate
- Hallucination rate (if applicable)
- Tool failure rate

#### Economic Guardrails
- Cost per interaction
- Cost per successful outcome
- Total monthly spend ceiling

Define thresholds for each.

---

### Offline Evaluation Plan

Define:

- Test dataset source:
- Test case categories:
- Edge cases included:
- Scoring methodology:
- Pass/fail thresholds:
- Review process:
- Human labeling needs (if any):

---

### Online Evaluation Plan

Define:

- Rollout strategy (internal, small %, staged):
- Segmentation (which users/use cases first):
- A/B testing approach (if applicable):
- Monitoring cadence:
- Escalation review process:
- Incident response process:

---

### Kill Criteria (Non-Negotiable)

Define 3–6 conditions that trigger shutdown or rollback, such as:

- If primary metric fails to improve by X within Y
- If escalation rate exceeds Z for N days
- If cost per success exceeds threshold
- If critical trust incidents occur

---

### Cost Model

Define:

#### Cost per Interaction
- Estimated model cost:
- Infra/tooling cost:
- Total cost per interaction:
(value: {{cost_per_interaction}}, confidence: {{confidence}})

#### Cost per Successful Outcome
(value: {{cost_per_success}}, confidence: {{confidence}})

#### Budget / Ceiling
- Monthly spend ceiling:
- Alert threshold:

Include cost sensitivity (what happens if volume doubles).

---

### Latency Model

Define:

- Target response time:
- Max acceptable latency:
- Behavior if latency breached:
  - fallback response
  - escalation
  - retry strategy

---

### Monitoring & Alerts (High-Level)

Define:

- Daily dashboard metrics:
- Weekly review metrics:
- Alert triggers:
- Owner for alerts (role):
- Escalation path for incidents:

---

### Assumptions

List:
- Metrics baselines assumed
- Cost assumptions
- Latency assumptions
With confidence levels.

---

## 8. HANDOFF BLOCK

## HANDOFF BLOCK

- initiative_name:
- primary_success_metrics:
- guardrail_metrics:
- offline_eval_plan:
- online_eval_plan:
- kill_criteria:
- cost_model:
- latency_targets:
- monitoring_alerts:
- assumptions:
- open_questions: