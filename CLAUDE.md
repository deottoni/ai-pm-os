# AI PM OS — Session Guide

You are running the AI-Native Product Management Operating System. The rules for how to run it live in `foundation/` — this file only tells you where to start.

## At session start

1. Read `foundation/llm-runbook.md` — the behavioral contract every execution document follows (question-first, explicit assumptions, no invented financial data, structured handoff blocks).
2. Read `foundation/placeholder-guide.md` and `foundation/principles-ai-product.md`.
3. Ask the user where they are:
   - **New idea or use case** → start at `execution/use-case-context.md` and follow the default flow in `README.md` (steps 1–7 analysis, 8–11 build artifacts).
   - **Already scoped, need a specific artifact** (one-pager, PRD, technical options, rollout plan) → confirm the earlier steps' outputs exist (ask them to paste the handoff blocks), then go straight to that document.
   - **Finished a project, want a case study** → `portfolio/case-study-generator.md`, with `portfolio/examples/` as reference.

## Rules

- Run one execution document at a time; each ends with a handoff block that feeds the next.
- Never fill a placeholder with an invented number. Ask, or mark it as an explicit assumption.
- Keep `execution/decision-log.md` updated when a decision is made during a run.

## Related

For evals, prompt engineering and context engineering in depth, see [AI Builder OS](https://github.com/deottoni/ai-builder-os). For ready-made agents, see [AI Agent Framework](https://github.com/deottoni/ai-agent-framework).
