# Opportunity.md

> This document follows the LLM execution contract defined in `/Foundation/LLM-Runbook.md` and `/Foundation/Placeholder-Guide.md`.

---

## 1. Purpose

This document evaluates prioritized problems and determines:

- Whether they represent viable opportunities worth building
- What monetization model fits
- What evaluation approach is required
- What market positioning implications exist

This document selects one primary initiative for system design.

AI validation happens in the next step (ai-use-case-judge.md). This step answers: is this opportunity worth building?

---

## 2. When To Use

Use after completing:

- Use-Case-Context.md
- Problem-Scoping.md

This is Step 3 in the Execution pipeline.

Do not proceed to AI-System-Design before selecting a primary opportunity.

---

## 3. Inputs Required

Paste the HANDOFF BLOCK from Problem-Scoping.md below:

{{Paste HANDOFF BLOCK here}}

If required fields are missing:
→ The LLM must ask clarification questions before proceeding.

---

## 4. Required Placeholders

The following must be present (directly or inferable from handoff):

- {{primary_problem}}
- {{affected_customer_segment}}
- {{revenue_impact_mechanism}}
- {{baseline_metrics}}
- {{constraints}}

If missing:
→ Ask before proceeding.

---

## 5. LLM Execution Mode (Question-First)

If any of the following are unclear:

- Revenue model
- Customer segment
- Economic stakes
- Constraints
- Data availability

The model must:
1. Ask concise clarification questions.
2. Wait for answers.
3. Then generate output.

Do not fabricate market size.
Do not invent revenue impact.

---

## 6. Instructions to LLM

Using the structured problem definition:

1. Identify top 3 opportunity paths.
2. For each:
   - Define value mechanism.
   - Estimate revenue impact.
   - Assess feasibility.
   - Assess risk.
   - Assess data availability.
3. Suggest monetization model.
4. Suggest defensibility angle.
5. Define evaluation approach.
6. Recommend one primary initiative.

Avoid system design here.
Focus on opportunity logic.

---

## 7. Output Format

### Opportunity Candidates

#### Opportunity 1
- Description:
- Value Mechanism:
- Target Segment:
- Revenue Impact:
- Feasibility:
- Risk:
- Data Availability:
- Monetization Model Suggestion:
- Defensibility Angle:
- Evaluation Approach:

#### Opportunity 2
(same structure)

#### Opportunity 3
(same structure)

---

### Opportunity Scoring Table

| Opportunity | Revenue Impact (1–5) | Feasibility (1–5) | Risk (1–5) | Data Availability (1–5) | Composite Score |
|------------|----------------------|-------------------|------------|-------------------------|------------------|

---

### Recommended Primary Initiative

- Selected Opportunity:
- Why this over others:
- Economic Rationale:
- Key Risk:
- Required Validation Before Build:

---

### Assumptions

List:
- All inferred assumptions
- Confidence level (low/med/high)

---

### Critical Unknowns

List missing data that affects opportunity validation.

---

## 8. HANDOFF BLOCK

## HANDOFF BLOCK

- initiative_name:
- selected_opportunity:
- target_customer:
- primary_value_mechanism:
- monetization_model:
- defensibility_angle:
- baseline_metrics:
- key_risks:
- assumptions:
- open_questions: