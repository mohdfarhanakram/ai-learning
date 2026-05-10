# Week 4 — RAG v1: ship the product

Take the pipeline from "works in a notebook" to "deployable v1." See and fix the failure modes.

## Build this week

End-to-end iteration on `lora-ops-assistant`. Deliberately ship a bad version first, then fix one thing at a time:
1. Chunk size / overlap experiments
2. Top-K tuning
3. Prompt order (context before vs after question)
4. Adding metadata (doc type, section, gateway model)
5. Basic query rewriting
6. Eval set: 30-50 IoT troubleshooting questions with expected sources

Document each iteration's eval score.

Add: simple web UI (FastAPI + a single HTML page is enough), Docker compose for local deploy.

## Reading

- "Lost in the Middle" (paper)
- LlamaIndex blog on chunking strategies
- Pinecone "RAG primer" (skim)

## Takeaway

Diagnose RAG failures from first principles. The framework you choose later (LangChain, LlamaIndex) is style, not substance.
