# Technical-Options.md

> This document follows the LLM execution contract defined in `/Foundation/LLM-Runbook.md` and `/Foundation/Placeholder-Guide.md`.

---

## 1. Purpose

This document evaluates multiple implementation approaches for the initiative.

It compares:

- Build vs buy vs hybrid
- Model choices
- Infrastructure options
- Cost implications
- Latency implications
- Scaling risk
- Operational complexity

It prevents prematurely locking into a single technical path.

---

## 2. When To Use

Use after completing:

- Product-Requirements.md
- Agent-System-Blueprint.md
- Evaluation-Plan.md

This is the third Build artifact.

Do not begin implementation without comparing at least 2 viable approaches.

---

## 3. Inputs Required

Paste the HANDOFF BLOCKS from:

- Product-Requirements.md
- Agent-System-Blueprint.md
- Evaluation-Plan.md

{{Paste HANDOFF BLOCKS here}}

If required information is missing:
→ The LLM must ask clarification questions before proceeding.

---

## 4. Required Placeholders

The following must be derivable:

- {{initiative_name}}
- {{system_objective}}
- {{input_types}}
- {{tool_dependencies}}
- {{latency_targets}}
- {{cost_model}}
- {{observability_metrics}}
- {{confidence_thresholds}}

If missing:
→ Ask before proceeding.

---

## 5. LLM Execution Mode (Question-First)

If unclear:

- Hosting constraints
- Existing infrastructure
- Vendor relationships
- Data storage limitations
- Security requirements
- Budget constraints

The model must:
1. Ask clarification questions.
2. Wait for answers.
3. Then generate output.

Do not assume internal engineering capacity.
Do not assume preferred vendors.

---

## 6. Instructions to LLM

Generate 2–3 implementation approaches derived from the specific constraints and use case context provided. Do not assume build/buy/hybrid is always the right framing — derive the relevant option categories from the initiative context (e.g., for a voice AI use case, options might be "Conversational AI Platform", "Custom LLM Orchestration", and "Hybrid with Human Escalation Layer").

For each approach:

1. Describe architecture at a high level.
2. Identify model options.
3. Identify tool orchestration method.
4. Evaluate latency.
5. Evaluate cost.
6. Evaluate operational complexity.
7. Evaluate scaling risk.
8. Evaluate vendor lock-in risk.
9. Identify ideal use case fit.

Include comparative table.

Be concrete and balanced.

---

## 7. Output Format

# Implementation Options

---

## Option 1 — [Derived from initiative context]

### Description
High-level architecture overview.

### Model Strategy
- Model provider:
- Hosting:
- Fine-tuning vs prompt-only:

### Tool Orchestration
- Method:
- Integration approach:

### Latency Profile
- Estimated response time:
- Risk areas:

### Cost Profile
- Per-interaction cost:
- Monthly projection:
- Scaling sensitivity:

### Operational Complexity
- Setup effort:
- Maintenance burden:
- QA overhead:

### Scaling Risk
- Volume spike behavior:
- Drift management:
- Cost volatility:

### Vendor Lock-In Risk
- Data portability:
- Switching friction:

### Best Fit When
Define ideal conditions.

---

## Option 2 — [Derived from initiative context]

(Same structure as above)

---

## Option 3 — [Derived from initiative context, if applicable]

(Same structure as above)

---

# Comparative Analysis Table

| Option | Cost (Low/Med/High) | Latency (Low/Med/High) | Complexity | Lock-In Risk | Scalability | Recommended? |
|--------|---------------------|------------------------|------------|-------------|-------------|--------------|

---

# Recommendation

- Recommended Option:
- Rationale:
- Risks to monitor:
- What would change this recommendation:

---

## Assumptions

List all inferred assumptions with confidence level.

---

## HANDOFF BLOCK

## HANDOFF BLOCK

- initiative_name:
- options_evaluated:
- recommended_option:
- cost_profile:
- latency_profile:
- operational_complexity:
- lock_in_risk:
- scaling_risk:
- assumptions:
- open_questions: