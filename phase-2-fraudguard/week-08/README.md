# Week 8 — Multi-agent: researcher · verifier · writer

Orchestrate three agents into a fraud-decision pipeline.

## Build this week

In `fraudguard-ai`:
- **Researcher agent** — looks up applicable regulations for the flagged transaction
- **Verifier agent** — calls CAMARA APIs to verify telecom-side signals
- **Writer agent** — produces structured audit report with citations and decision rationale

Implement the same pipeline three ways, compare:
1. LangGraph (state-machine)
2. CrewAI (role-based)
3. Raw orchestration (OpenAI Agents SDK / Anthropic loop)

Compare on: code complexity · observability · debuggability · cost per decision.

## Reading

- LangGraph docs deep dive
- CrewAI documentation
- Anthropic agent SDK reference

## Takeaway

Frameworks are opinions. Pick the one whose opinion fits your team and your debugging style.
