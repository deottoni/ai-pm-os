# AI-Use-Case-Judge.md

> This document follows the LLM execution contract defined in `/Foundation/LLM-Runbook.md` and `/Foundation/Placeholder-Guide.md`.

---

## 1. Purpose

This document determines whether the selected initiative is truly an AI-appropriate use case.

It prevents:

- Forcing AI where deterministic systems are sufficient
- Overengineering solutions
- Introducing unnecessary cost and risk
- Building AI features that do not create structural leverage

This document must be completed before system design.

---

## 2. When To Use

Use after completing:

- Opportunity.md

This is Step 4 in the Execution pipeline.

Do not proceed to Agent-System-Blueprint without passing this gate.

---

## 3. Inputs Required

Paste the HANDOFF BLOCK from Opportunity.md below:

{{Paste HANDOFF BLOCK here}}

If required fields are missing:
→ The LLM must ask clarification questions before proceeding.

---

## 4. Required Placeholders

The following must be present:

- {{selected_opportunity}}
- {{primary_value_mechanism}}
- {{target_customer}}
- {{baseline_metrics}}
- {{monetization_model}}

If missing:
→ Ask before proceeding.

---

## 5. LLM Execution Mode (Question-First)

If unclear:

- Nature of problem (deterministic vs probabilistic)
- Data availability
- Required precision
- Economic stakes
- Latency tolerance

The model must:
1. Ask concise clarification questions.
2. Wait for answers.
3. Then generate output.

The model must not assume AI is appropriate by default.

---

## 6. AI Use Case Evaluation Criteria

Evaluate the initiative against the following structured criteria.

### A. Problem Type

Is the problem:

- Deterministic (rule-based, predictable)?
- Probabilistic (requires inference, ambiguity resolution, pattern recognition)?

If deterministic systems can reliably solve it:
→ AI likely not required.

---

### B. Data Availability

- Is sufficient data available?
- Is labeled data available?
- Can performance be evaluated objectively?
- Will new data be generated post-launch?

If no data foundation exists:
→ AI may not be viable.

---

### C. Precision Requirements

Does the system require:

- Near-perfect accuracy?
- Regulatory-level certainty?
- Financial exactness?

If yes:
→ AI may introduce unacceptable risk.

---

### D. Economic Justification

Does AI:

- Increase revenue?
- Reduce cost materially?
- Increase throughput?
- Create defensibility?

Is model cost justified relative to value created?

---

### E. Latency Constraints

Does the use case require:

- Real-time response?
- Sub-second performance?
- Long-form generation?

Are latency expectations compatible with model performance?

---

### F. Risk Exposure

If AI fails:

- Financial exposure?
- Brand damage?
- Legal risk?
- Customer trust erosion?

Is there safe escalation design possible?

---

## 7. Output Format

### AI Suitability Assessment

#### Problem Type Assessment
- Deterministic vs Probabilistic:
- Justification:

#### Data Assessment
- Data sufficiency:
- Evaluation feasibility:
- Confidence level:

#### Precision Risk
- Required precision:
- Acceptable error margin:
- Risk level:

#### Economic Justification
- Value created:
- Cost introduced:
- Net leverage:

#### Latency Feasibility
- Required response time:
- Model feasibility:

#### Risk Exposure
- Failure impact:
- Escalation viability:

---

### AI Recommendation

One of:

- Proceed with AI
- Proceed with constrained AI scope
- Do not use AI (prefer deterministic solution)

Justification:

---

### Alternative Non-AI Approaches (if applicable)

List structured alternatives.

---

### Guardrails Required (if proceeding)

- Required evaluation controls:
- Escalation requirements:
- Monitoring requirements:
- Cost control constraints:

---

### Assumptions

List inferred assumptions with confidence level.

---

## 8. HANDOFF BLOCK

## HANDOFF BLOCK

- initiative_name:
- ai_recommendation:
- ai_scope_level:
- justification_summary:
- required_guardrails:
- primary_risks:
- assumptions:
- open_questions: