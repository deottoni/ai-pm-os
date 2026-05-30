# Case-Study-Generator.md

> This document synthesizes outputs from the `/Execution` pipeline into a structured, publish-ready case study.
>
> It follows the placeholder and assumption standards defined in `/Foundation/Placeholder-Guide.md`.

---

## 1. Purpose

This document converts a completed initiative into:

- A standardized case study
- A publish-ready artifact (if allowed)
- A reusable strategic reference
- A structured learning record

It ensures that:

- Outcomes are quantified
- Architecture is documented
- Evaluation rigor is visible
- Lessons are captured

---

## 2. When To Use

Use after:

- Execution is complete
- Metrics have stabilized
- Evaluation results are available

This is the final step in the OS.

---

## 3. Inputs Required

Paste relevant HANDOFF BLOCKS from:

- Opportunity.md
- AI-Use-Case-Judge.md
- Agent-System-Blueprint.md
- Escalation-Trust-Architecture.md
- Evaluation-Plan.md
- Instrumentation-and-Monitoring.md

Optionally include:

- Final performance metrics
- Before/after numbers
- Lessons learned

{{Paste HANDOFF BLOCKS and final metrics here}}

If required data is missing:
→ The LLM must ask clarification questions before generating the case study.

---

## 4. Required Placeholders

The following must be available or derivable:

- {{initiative_name}}
- {{primary_problem}}
- {{target_customer}}
- {{primary_value_mechanism}}
- {{ai_recommendation}}
- {{primary_success_metrics}}
- {{baseline_metrics}}
- {{post_launch_metrics}} (if available)
- {{key_risks}}
- {{cost_model}}

If missing:
→ Ask before proceeding.

---

## 5. LLM Execution Mode (Question-First)

If unclear:

- Final performance metrics
- Time window of evaluation
- Scope of rollout
- Whether case study is public or internal
- Confidential data constraints

The model must:
1. Ask clarification questions.
2. Wait for answers.
3. Then generate output.

Do not invent impact metrics.

---

## 6. Instructions to LLM

Generate two versions:

1) Internal Detailed Case Study  
2) Public-Safe Case Study (if permitted)

The internal version must include:

- Baselines
- Architecture detail
- Cost details
- Failure points
- Lessons learned

The public version must:

- Remove confidential metrics unless allowed
- Focus on impact and approach
- Avoid sensitive operational details

If no permission guidance is provided:
→ Default to public-safe mode.

---

## 7. Output Format

# Version 1: Internal Case Study

## Overview
- Initiative:
- Timeline:
- Target Segment:
- Strategic Goal:

---

## Problem

- Structured problem statement:
- Revenue or operational stakes:

---

## Opportunity

- Selected approach:
- Why this over alternatives:
- Monetization model:

---

## AI Justification

- Why AI was appropriate:
- Scope level:
- Guardrails applied:

---

## System Architecture

- Input layer:
- Processing layer:
- Tool orchestration:
- Confidence scoring:
- Escalation design:

---

## Evaluation Strategy

- Offline evaluation:
- Online evaluation:
- Rollout method:
- Kill criteria:

---

## Metrics & Outcomes

### Baseline
- Metric 1:
- Metric 2:
- Cost baseline:

### Post-Launch
- Metric 1:
- Metric 2:
- Escalation rate:
- Cost per interaction:
- Revenue impact (if available):

Include confidence levels for reported numbers.

---

## Economic Analysis

- Cost per interaction:
- Cost per success:
- Margin impact:
- Sensitivity analysis:

---

## Risks & Failures

- What didn’t work:
- Where risk materialized:
- What was adjusted:

---

## Lessons Learned

- Strategic lessons:
- System design lessons:
- Escalation insights:
- Evaluation insights:
- Economic insights:

---

# Version 2: Public-Safe Case Study

## Title

Clear, outcome-oriented title.

---

## Context

High-level company or use case description (non-confidential).

---

## Problem

Concise problem statement.

---

## Approach

High-level system design overview.

---

## Safeguards

Brief escalation and evaluation summary.

---

## Impact

Quantified results (if allowed) OR directional improvements.

---

## Key Takeaways

- Insight 1
- Insight 2
- Insight 3

---

## 8. Assumptions

List assumptions made in the write-up and confidence levels.

---

## 9. HANDOFF BLOCK

## HANDOFF BLOCK

- initiative_name:
- internal_case_study_complete: yes
- public_case_study_complete: yes
- baseline_metrics:
- post_launch_metrics:
- economic_impact:
- lessons_learned:
- assumptions:
- open_questions: