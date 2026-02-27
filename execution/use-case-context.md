# Use-Case-Context.md

> This document follows the LLM execution contract defined in `/Foundation/LLM-Runbook.md` and `/Foundation/Placeholder-Guide.md`.

---

## 1. Purpose

This document transforms raw, unstructured context into a structured business and product overview.

It extracts:

- Business model
- Revenue mechanics
- Target users
- Operational workflow
- Constraints
- Baseline metrics
- Assumptions
- Missing data

This is the foundation for all downstream documents.

---

## 2. When To Use

Use this document when:

- Starting a new initiative
- Engaging with a new company or product
- Receiving raw client input
- Evaluating an internal idea

This is always Step 1 in the Execution pipeline.

---

## 3. Raw Context Input

Paste all available information below:

- Company description:
- Website (if applicable):
- Product description:
- Target customers:
- Revenue model:
- Known metrics:
- Problem description:
- Existing solution (if any):
- Constraints (legal, technical, operational):
- AI idea (if proposed):

---

## 4. LLM Execution Mode (Question-First)

If critical fields are missing (e.g., revenue model, metrics, customer segment):

1. Ask concise clarification questions (max 10).
2. Wait for answers.
3. Then generate full structured output.

Do not fabricate:
- Revenue numbers
- Market size
- Conversion rates
- Traffic volumes

If unknown, mark as:
"Unknown – requires validation"

---

## 5. Instructions to LLM

From the raw context:

1. Extract and structure the business model.
2. Identify primary revenue drivers.
3. Map high-level operational workflow.
4. Identify friction points or bottlenecks.
5. Identify baseline metrics (if provided).
6. Identify explicit constraints.
7. Surface assumptions made.
8. Identify critical missing data.

Be concrete.
Avoid generic summaries.

---

## 6. Output Format

### Company Overview
Brief structured summary.

### Revenue Model
- Primary revenue stream:
- Secondary revenue streams:
- Pricing model:

### Target Customer Segments
- Segment 1:
- Segment 2:

### Core Workflow
Step-by-step description of how value is delivered.

### High-Friction Areas
- Friction 1:
- Friction 2:
- Friction 3:

### Baseline Metrics
- Monthly volume: (value: {{monthly_volume}}, confidence: {{confidence}})
- Conversion rate: (value: {{conversion_rate}}, confidence: {{confidence}})
- Revenue per transaction: (value: {{revenue_per_transaction}}, confidence: {{confidence}})
- Cost per transaction: (value: {{cost_per_transaction}}, confidence: {{confidence}})

If unknown → mark clearly.

### Constraints
- Legal:
- Technical:
- Operational:
- Brand/trust:

### Assumptions
List inferred assumptions with confidence level.

### Critical Missing Data
List required data for stronger analysis.

---

## 7. HANDOFF BLOCK

## HANDOFF BLOCK

- initiative_name:
- company_overview:
- primary_revenue_stream:
- target_customer:
- baseline_metrics:
- high_friction_areas:
- constraints:
- assumptions:
- missing_data: