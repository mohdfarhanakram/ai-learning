# Week 7 — Single agent: regs + CAMARA APIs

Build a real agent before reaching for a framework. Tool-calling against CAMARA APIs.

## Build this week

In `fraudguard-ai`:
- Agent loop that can: search regulations · call CAMARA API endpoints · reason about findings
- Tools: `search_regulations`, `camara_sim_swap_check`, `camara_number_verify`, `camara_device_status`
- CAMARA APIs mocked initially (with real spec-conformant responses), then live where possible
- Reflection step — agent critiques its own draft before output

## Reading

- ReAct (paper)
- Toolformer (skim)
- Anthropic — "Building effective agents" (re-read in this context)
- CAMARA API specifications for the four APIs above

## CAMARA upstream

Start scoping the heavy contribution: pick a CAMARA repo with open issues, file an intent-to-contribute, draft the first PR.

## Takeaway

Agent design patterns: ReAct, plan-and-execute, reflection, tool-use error handling. Frameworks become *style*, not substance, once you understand the loop.
