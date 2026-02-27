

# Placeholder-Guide.md

## Purpose

This document defines the placeholder, assumption, and structured input standards for all documents inside `/Execution`.

It ensures:
- Consistency across all generated outputs
- Reliable LLM behavior
- Question-first clarification when data is missing
- Explicit assumption tracking
- Clean handoffs between documents

All Execution documents must follow this contract.

---

# Placeholder Format Standard

All required structured inputs must use double curly braces:

{{placeholder_name}}

Example:

- {{target_customer}}
- {{monthly_volume}}
- {{baseline_conversion_rate}}

Placeholders must be:
- Clear
- Specific
- Singular (no compound placeholders)

Correct:
{{monthly_lead_volume}}

Incorrect:
{{leads_and_conversion_metrics}}

---

# Required vs Optional Placeholders

## Required Placeholders

If a required placeholder is missing:
→ The LLM must ask clarifying questions before generating output.

Required placeholders are:
- Revenue-impacting metrics
- Cost inputs
- User segments
- Problem definitions
- Constraints

## Optional Placeholders

If optional placeholders are missing:
→ The LLM may proceed but must mark the field:

"Unknown – requires validation"

---

# Numeric Assumption Format

All numeric assumptions must follow this structure:

(value: {{number}}, confidence: low/med/high)

Example:

Monthly lead volume:
(value: 5,000, confidence: medium)

Baseline conversion rate:
(value: 12%, confidence: low)

If no number is provided:
→ The LLM must ask before estimating.

The LLM must not fabricate numbers.

---

# Confidence Tagging Rules

Confidence levels must be:

- low → speculative / weak evidence
- medium → directional estimate
- high → validated or historical data

Every estimated financial or operational metric must include confidence.

---

# Missing Placeholder Behavior (Mandatory)

If required placeholders are empty:

The LLM must:

1. Identify missing required fields.
2. Ask concise clarification questions (max 10).
3. Wait for answers.
4. Then generate output.

The LLM must NOT:

- Invent revenue numbers
- Infer traffic volume without confirmation
- Assume customer segments
- Create market size estimates without input

---

# Assumption Declaration Section

Every Execution document must include a section:

## Assumptions

This section must:

- List all inferred or estimated values
- Include confidence level
- Distinguish between:
  - Provided by user
  - Model-inferred
  - Industry benchmark (if explicitly stated)

If assumptions are too large:
→ The model must flag risk.

---

# Example Placeholder Usage

Correct:

Target Customer:
{{target_customer}}

Monthly Volume:
(value: {{monthly_volume}}, confidence: {{confidence_level}})

Incorrect:

"Assuming around 10k users monthly."
(No confidence, no placeholder, no validation.)

---

# Handoff Block Formatting Standard

Every Execution document must end with:

## HANDOFF BLOCK

- initiative_name:
- target_customer:
- primary_revenue_lever:
- baseline_metrics:
- key_assumptions:
- constraints:
- open_questions:

Rules:

- No commentary
- No narrative
- No explanation
- Structured only
- Machine-readable

---

# Strict Rule

If required placeholders are missing and the model proceeds without clarification:

→ The output is invalid.

This guide overrides convenience.

Precision > speed.