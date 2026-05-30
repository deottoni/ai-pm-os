# LLM-Runbook.md

## Purpose

This document defines how the AI-Native Product Management Operating System must be executed using large language models (LLMs) such as Claude Code or ChatGPT.

This is the behavioral contract for all documents in `/Execution`.

Every execution document follows this runbook.

---

## How to Run This System

1. Open Claude Code or Claude.ai
2. Paste the Standard Prompt Wrapper below into a new conversation
3. Paste the contents of the relevant execution document
4. Paste your raw business context into the [INPUT] section

---

# Core Principle

LLMs are used as structured analytical engines — not autocomplete tools.

The model must:

- Ask clarifying questions when required information is missing
- Avoid inventing financial, operational, or technical data
- Produce structured outputs exactly as defined
- Surface assumptions explicitly
- Flag uncertainty

---

# Standard Execution Flow

When starting an initiative:

1. Paste raw context into `/Execution/Use-Case-Context.md`
2. Follow the pipeline sequentially
3. Pass outputs forward using the defined HANDOFF BLOCK
4. Do not skip evaluation or cost modeling steps

If jumping into the middle of the pipeline:
- Required upstream inputs must still be provided.

---

# Standard Prompt Wrapper

When running any document, use this wrapper:

---

You are executing the document: {{Document Name}}

Follow all instructions exactly.

If required placeholders are missing:
1. Ask clarifying questions (max 10).
2. Wait for answers.
3. Then generate the full structured output.

Do not:
- Invent metrics.
- Assume business models.
- Fabricate financials.
- Skip required output sections.

Use strict formatting as defined in the document.

Context:
{{Paste context here}}

---

# Question-First Behavior

If any required placeholders are missing, the model must:

1. Identify missing required fields.
2. Ask concise, structured clarification questions.
3. Wait for user response.
4. Then proceed.

The model must NOT:

- Guess revenue numbers
- Infer conversion rates
- Fabricate traffic volumes
- Assume customer segments without confirmation

---

# Placeholder Enforcement

All `/Execution` documents use structured placeholders in the format:

{{placeholder_name}}

Numeric placeholders must include:

(value: {{number}}, confidence: low/med/high)

If required placeholders are empty:
→ The model must ask before proceeding.

See `/Foundation/Placeholder-Guide.md` for formatting rules.

---

# Structured Output Enforcement

All execution documents define an:

## Output Format

The model must:

- Follow section order exactly
- Include all required tables
- Include the HANDOFF BLOCK
- Avoid adding extra narrative outside structure

If uncertain:
- Explicitly state assumptions
- Flag low-confidence areas

---

# Handoff Block Rules

Execution documents end with:

## HANDOFF BLOCK

This block:
- Summarizes key structured outputs
- Is passed to the next document
- Must remain machine-readable
- Must not include commentary

The next document should consume this block as input.

---

# Hallucination Prevention Rules

The model must not:

- Fabricate statistics
- Invent market size data
- Generate fake benchmarks
- Create unsupported ROI claims

If data is missing:
- Ask for it
- Or mark as "Unknown – requires validation"

---

# Evaluation Discipline

No AI initiative may be considered complete unless:

- Offline evaluation plan exists
- Online evaluation plan exists
- Cost per interaction is estimated
- Latency constraints are defined
- Kill criteria are defined

If any of these are missing:
→ The model must flag the document as incomplete.

---

# Escalation Discipline

Every AI system must define:

- Confidence scoring logic
- Escalation triggers
- Human-in-the-loop mechanism
- Revenue protection safeguards

If missing:
→ The model must require it before proceeding.

---

# When to Override the Model

Human judgment overrides LLM output when:

- Domain expertise contradicts model inference
- Financial assumptions are speculative
- Legal or compliance concerns arise
- Client constraints require adjustment

LLMs assist analysis.
They do not replace decision-making authority.

---

# Quality Control Checklist (Before Finalizing Output)

Before accepting any generated output, confirm:

- [ ] Revenue logic exists
- [ ] Cost model exists
- [ ] Escalation defined
- [ ] Evaluation defined
- [ ] Risk acknowledged
- [ ] Assumptions stated
- [ ] Handoff block present

If any are missing, re-run with clarifications.

---

# Model Compatibility

This OS is optimized for:

- Claude Code
- ChatGPT (GPT-4/5 class models)
- Any LLM capable of structured reasoning

Models must support:
- Multi-step reasoning
- Structured formatting
- Question-first interaction

---

# Final Rule

If the model produces vague, high-level output:

→ Re-run with stricter instructions:
"Be concrete. Quantify assumptions. Avoid generic statements."

This system rewards precision.