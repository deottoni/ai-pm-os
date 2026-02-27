# ai-principles.md

## Purpose

This document defines the foundational principles for AI-native product management.

It governs how AI initiatives should be evaluated, designed, and iterated.

These principles apply to all documents inside `/Execution`.

This is strategic guidance — not client-facing output.

---

# 1. AI Is Probabilistic, Not Deterministic

AI systems do not guarantee correctness.

They:
- Predict
- Approximate
- Infer
- Generalize

Implication:
- Design for uncertainty.
- Build confidence scoring.
- Always include fallback paths.
- Never treat AI output as absolute truth.

Anti-Pattern:
Building AI features without evaluation or fallback.

---

# 2. Use AI Only When It Adds Structural Leverage

AI should be used when:

- The problem involves ambiguity
- Pattern recognition creates value
- Rules-based systems are insufficient
- Automation creates revenue or cost leverage
- Data is available to support improvement

Do NOT use AI when:

- A simple deterministic rule solves the problem
- The decision must be 100% precise
- There is no data foundation
- Latency requirements are incompatible

AI is a tool for probabilistic pattern recognition — not a default solution.

---

# 3. Revenue Before Intelligence

The first question is not:
“Can we build this?”

It is:
“Should we build this economically?”

Every AI initiative must define:

- Revenue impact
- Cost per interaction
- Break-even logic
- Kill criteria

AI without economic logic is experimentation, not product strategy.

---

# 4. Evaluation Is a Core Feature

AI systems require:

- Offline evaluation (controlled testing)
- Online evaluation (live performance tracking)
- Defined success metrics
- Defined failure thresholds

You cannot ship AI without defining:

- What success looks like
- What failure looks like
- When to shut it down

Anti-Pattern:
Launching AI and “monitoring it loosely.”

---

# 5. Escalation Preserves Trust

AI systems must define:

- Confidence thresholds
- Escalation triggers
- Human-in-the-loop flows
- Revenue protection safeguards

Escalation is not failure.

It protects:
- Customer trust
- Brand equity
- Revenue integrity

If escalation is undefined, the system is incomplete.

---

# 6. Design for Observability

Every AI system must track:

- Input quality
- Output quality
- Confidence distribution
- Escalation rate
- Cost per interaction
- Revenue capture

If you cannot measure it, you cannot improve it.

AI without observability degrades silently.

---

# 7. Latency Is Experience

In AI systems, especially conversational or real-time systems:

- Latency shapes perceived intelligence
- Delay reduces trust
- Inconsistent response times signal instability

Design implication:

- Define maximum acceptable latency
- Model cost vs speed trade-offs
- Consider fallback responses for slow systems

---

# 8. Data Is a Flywheel

Strong AI systems:

- Generate new data
- Improve over time
- Create switching costs
- Increase defensibility

Weak AI systems:

- Operate statically
- Do not learn
- Create no long-term leverage

Always ask:

Does this initiative create proprietary learning advantage?

---

# 9. Avoid AI Theater

AI theater is:

- Overstated capabilities
- No measurable business impact
- No economic model
- No evaluation framework
- No escalation design

If it cannot survive scrutiny from:

- CFO (cost)
- Head of Support (trust)
- Legal (risk)
- Sales (conversion)

It is not production-ready.

---

# 10. Ship Narrow, Expand Carefully

Best practice:

- Start with constrained scope
- Define strict guardrails
- Monitor heavily
- Expand automation only when performance proves reliable

Do not aim for full automation at launch.

Automation maturity is earned.

---

# AI Product Checklist

Before advancing any initiative, confirm:

- [ ] Problem requires probabilistic reasoning
- [ ] Revenue logic defined
- [ ] Cost modeled
- [ ] Escalation designed
- [ ] Evaluation plan defined
- [ ] Observability defined
- [ ] Latency constraints identified
- [ ] Kill criteria defined

If any are missing, the initiative is incomplete.

---

# Final Principle

AI systems are economic systems with probabilistic engines.

Treat them accordingly.