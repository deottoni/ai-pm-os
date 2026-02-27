# Problem-Scoping.md

> This document follows the LLM execution contract defined in `/Foundation/LLM-Runbook.md` and `/Foundation/Placeholder-Guide.md`.

---

## 1. Purpose

This document converts structured business context into clearly defined problem statements.

It separates:

- Symptoms from root causes
- Operational friction from structural constraints
- Revenue leakage from surface inefficiencies

It defines the problem space before proposing AI solutions.

---

## 2. When To Use

Use this document after completing:

- Use-Case-Context.md

This is Step 2 in the Execution pipeline.

Do not proceed to Opportunity evaluation without structured problem statements.

---

## 3. Inputs Required

Paste the HANDOFF BLOCK from Use-Case-Context.md below:

---

{{Paste HANDOFF BLOCK here}}

---

If required fields are missing:
→ The LLM must ask clarifying questions before proceeding.

---

## 4. LLM Execution Mode (Question-First)

If any of the following are unclear:
- Revenue model
- Customer segment
- Baseline metrics
- Friction areas
- Constraints

The model must:
1. Ask clarification questions.
2. Wait for answers.
3. Then generate full structured output.

Do not invent operational problems.
Do not assume revenue impact without context.

---

## 5. Instructions to LLM

Using the structured context:

1. Identify root causes behind friction areas.
2. Separate symptoms from underlying structural issues.
3. Identify revenue-impacting problem clusters.
4. Map problem space using a problem tree.
5. Generate 3–5 clear, structured problem statements.
6. Rank problem statements by economic impact and feasibility.

Avoid proposing solutions.
Focus strictly on problem definition.

---

## 6. Output Format

### Problem Space Overview
Concise explanation of the structural problem landscape.

---

### Problem Tree

Root Cause:
- Contributing Factor:
  - Surface Symptom:
  - Surface Symptom:

(Repeat for each major problem cluster)

---

### Structured Problem Statements

Problem 1:
- Description:
- Affected customer segment:
- Revenue impact mechanism:
- Severity:
- Evidence:
- Confidence level:

Problem 2:
(same format)

Problem 3:
(same format)

---

### Problem Prioritization Table

| Problem | Revenue Impact (1–5) | Feasibility to Address (1–5) | Risk Level (1–5) | Composite Priority |
|----------|----------------------|-------------------------------|------------------|-------------------|

---

### Assumptions
List inferred assumptions with confidence.

---

### Critical Unknowns
List missing information that affects prioritization.

---

## 7. HANDOFF BLOCK

## HANDOFF BLOCK

- initiative_name:
- prioritized_problems:
- primary_problem:
- affected_customer_segment:
- revenue_impact_mechanism:
- severity_estimate:
- constraints:
- assumptions:
- open_questions: