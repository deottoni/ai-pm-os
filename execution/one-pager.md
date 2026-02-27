# One-Pager.md

> This document follows the LLM execution contract defined in `/Foundation/LLM-Runbook.md` and `/Foundation/Placeholder-Guide.md`.

---

## 1. Purpose

This document generates:

1) A human-readable executive product one pager  
2) A structured LLM-optimized product one pager   

It synthesizes:

- Problem
- Opportunity
- AI justification
- System design
- Escalation logic
- Evaluation plan
- Economic rationale

This is the communication artifact for leadership, stakeholders, or clients.

---

## 2. When To Use

Use after completing:

- Opportunity.md
- AI-Use-Case-Judge.md
- Agent-System-Blueprint.md
- Escalation-Trust-Architecture.md
- Evaluation-Plan.md

This is the first Build artifact.

---

## 3. Inputs Required

Paste the HANDOFF BLOCKS from:

- Opportunity.md
- AI-Use-Case-Judge.md
- Agent-System-Blueprint.md
- Escalation-Trust-Architecture.md
- Evaluation-Plan.md

{{Paste HANDOFF BLOCKS here}}

If required information is missing:
→ The LLM must ask clarification questions before proceeding.

---

## 4. Required Placeholders

The following must be derivable from inputs:

- {{initiative_name}}
- {{primary_problem}}
- {{selected_opportunity}}
- {{ai_recommendation}}
- {{system_objective}}
- {{primary_success_metrics}}
- {{cost_model}}
- {{kill_criteria}}

If missing:
→ Ask before proceeding.

---

## 5. LLM Execution Mode (Question-First)

If unclear:

- What success looks like
- Economic baseline
- Guardrail limits
- Rollout scope
- Stakeholder audience

The model must:
1. Ask clarification questions.
2. Wait for answers.
3. Then generate output.

Do not fabricate metrics or economic impact.

---

## 6. Instructions to LLM

Generate two versions:

1. Human-readable executive version (clear, concise, narrative)
2. Structured LLM-optimized version (strict sections, placeholders retained where useful)

The executive version must:

- Be concise (1–2 pages max equivalent)
- Avoid technical overload
- Emphasize impact, risk, evaluation, economics

The LLM version must:

- Preserve structure
- Include metric definitions
- Be machine-readable
- Reference key assumptions

---

## 7. Output Format

# Version 1: Executive One-Pager (Human-Readable)

## Initiative Overview
- Problem:
- Target Segment:
- Why Now:

## Opportunity
- Selected Opportunity:
- Value Mechanism:
- Revenue Impact Logic:

## AI Justification
- Why AI is appropriate:
- Scope level:
- Guardrails:

## System Overview
- What the system does:
- Escalation approach:
- Trust protection:

## Evaluation & Metrics
- Primary success metric(s):
- Guardrails:
- Kill criteria:

## Economics
- Cost per interaction:
- Expected impact:
- Break-even logic (if available):

## Key Risks
- Risk 1:
- Risk 2:
- Mitigation strategy:

---

# Version 2: Structured LLM Summary

## Structured Summary

- initiative_name:
- primary_problem:
- target_customer:
- primary_value_mechanism:
- ai_scope_level:
- system_objective:
- confidence_thresholds:
- primary_success_metrics:
- guardrail_metrics:
- cost_per_interaction:
- cost_per_success:
- latency_targets:
- kill_criteria:
- key_risks:
- assumptions:

---

## 8. Assumptions

List all major assumptions with confidence levels.

---

## 9. HANDOFF BLOCK

## HANDOFF BLOCK

- initiative_name:
- executive_summary_complete: yes
- structured_summary_complete: yes
- primary_metrics:
- cost_model:
- key_risks:
- assumptions:
- open_questions: