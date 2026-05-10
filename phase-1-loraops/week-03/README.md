# Week 3 — Prompt engineering & structured output

Make the assistant's answers reliable, cited, and structured. No more parsing JSON with regex.

## Build this week

- Pydantic schema for incident reports (issue, suspected cause, recommended action, citations)
- `instructor` library for retry/repair on schema validation failure
- Citation extraction: every claim points to a source chunk + line range
- Side-by-side: function calling · JSON mode · `instructor`

## Patterns

- Few-shot examples for IoT troubleshooting
- Chain-of-thought for diagnostic reasoning
- Self-consistency for ambiguous queries
- Schema-guided generation

## Reading

- OpenAI prompt engineering guide
- Anthropic prompt engineering course
- "The Prompt Report" survey
- DSPy intro

## Takeaway

Reliable LLM output is a system design problem, not a prompt problem.
