# Rollout-Plan.md

> This document follows the LLM execution contract defined in `/Foundation/LLM-Runbook.md` and `/Foundation/Placeholder-Guide.md`.

---

## 1. Purpose

This document defines how the AI system goes live.

It specifies:

- Staged rollout design
- Feature flag and traffic routing logic
- Rollback trigger criteria
- Stakeholder communication plan

No AI system should go from build to full production without a defined rollout path.

---

## 2. When To Use

Use after completing:

- Technical-Options.md
- Product-Requirements.md

This step fits between Technical-Options and Instrumentation-and-Monitoring.

Do not proceed to instrumentation before defining how and when the system will be exposed to real traffic.

---

## 3. Inputs Required

Paste the HANDOFF BLOCKS from:

- Technical-Options.md
- Product-Requirements.md
- Evaluation-Plan.md

{{Paste HANDOFF BLOCKS here}}

If required information is missing:
→ The LLM must ask clarification questions before proceeding.

---

## 4. Required Placeholders

The following must be derivable:

- {{initiative_name}}
- {{system_objective}}
- {{kill_criteria}}
- {{primary_success_metrics}}
- {{guardrail_metrics}}
- {{recommended_option}} (from Technical-Options)
- {{rollout_risk_tolerance}}

If missing:
→ Ask before proceeding.

---

## 5. LLM Execution Mode (Question-First)

If unclear:

- Feature flag infrastructure available
- Internal team size for initial testing
- External user segments eligible for beta
- Traffic ramp increments acceptable
- Stakeholder communication preferences
- On-call ownership during rollout

The model must:
1. Ask clarification questions.
2. Wait for answers.
3. Then generate output.

Do not assume traffic volumes or feature flag tooling.

---

## 6. Instructions to LLM

Generate a rollout plan covering:

1. Stage design (internal → beta → % ramp)
2. Feature flag / traffic routing logic
3. Rollback trigger criteria
4. Stakeholder communication plan

Be specific about entry criteria for each stage and exit criteria that gate progression.

---

## 7. Output Format

# Rollout Plan

---

## Stage Design

### Stage 1 — Internal
- Audience:
- Traffic %:
- Duration:
- Entry criteria:
- Exit criteria (what must be true before advancing):

### Stage 2 — Beta
- Audience:
- Traffic %:
- Duration:
- Entry criteria:
- Exit criteria:

### Stage 3 — Percentage Ramp
- Ramp increments (e.g., 5% → 10% → 25% → 50% → 100%):
- Dwell time per increment:
- Promotion criteria per increment:

### Stage 4 — Full Production
- Entry criteria:
- Any final sign-off required:

---

## Feature Flag & Traffic Routing

- Feature flag tooling:
- Flag name(s):
- Routing logic (user segment / random / percentage):
- Holdout group defined: yes/no
- Holdout size:
- Override capability for internal users:

---

## Rollback Triggers

Define conditions that require immediate rollback to the prior state:

- Trigger 1 (e.g., primary metric drops below X):
- Trigger 2 (e.g., escalation rate exceeds Y for Z hours):
- Trigger 3 (e.g., cost per interaction breaches ceiling):
- Trigger 4 (e.g., critical error or trust incident):

Rollback owner (role):
Rollback SLA (time from trigger to action):
Rollback method (flag off / redirect / full disable):

---

## Stakeholder Communication Plan

### Pre-Launch
- Who is informed before Stage 1:
- What they're told:
- Format (Slack / email / doc):

### Per-Stage Milestone
- Who receives stage advancement notifications:
- What's shared (metrics snapshot / go/no-go decision):

### Incident Communication
- Who is notified on rollback trigger:
- Communication SLA:
- Postmortem process:

---

## Assumptions

List inferred assumptions with confidence level.

---

## HANDOFF BLOCK

## HANDOFF BLOCK

- initiative_name:
- rollout_stages_defined: yes
- feature_flag_defined: yes
- rollback_triggers_defined: yes
- communication_plan_defined: yes
- rollout_risk_tolerance:
- assumptions:
- open_questions:
