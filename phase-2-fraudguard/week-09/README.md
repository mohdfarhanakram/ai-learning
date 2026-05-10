# Week 9 — Evals, observability, cost

Prove the GenAI app works. The competency that separates engineers from architects.

## Build this week

Add `eval-harness/` inside `fraudguard-ai`. Reusable shape:
- Golden dataset: 50 → 200 fraud scenarios with known correct decisions
- Eval types: exact match · LLM-as-judge · ragas (faithfulness/relevance) · regression suite
- CI: GitHub Actions runs evals on every PR — block regressions
- Dashboard: success rate over time, per scenario category, per agent

## Tools

- **Eval:** ragas · promptfoo · DeepEval
- **Obs:** Langfuse (self-hosted Docker)
- **Tracing:** OpenTelemetry semantic conventions for LLMs
- **Cost:** per-decision cost tracking and per-tenant projection

## Takeaway

Without evals, "it works" is a vibe. With evals, it's an engineering claim. For a fraud-detection product, the eval story IS the product story.
