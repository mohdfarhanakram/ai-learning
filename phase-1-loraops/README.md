# Phase 1 — `lora-ops-assistant`

Weeks 1-4. Building an AI operations assistant for LoRaWAN field deployments.

## What gets built

| Week | Build |
|---|---|
| [Week 1](week-01/) | Foundations — load ChirpStack docs, embed, basic vector search |
| [Week 2](week-02/) | Local LLM integration — Ollama-powered Q&A over retrieved chunks |
| [Week 3](week-03/) | Citations + structured incident reports (Pydantic + `instructor`) |
| [Week 4](week-04/) | RAG v1 — chunking strategies, eval setup, ship the product |

By end of Phase 1: a working `lora-ops-assistant` repo, deployable locally, with a chat UI that answers diagnostic questions with cited sources from public LoRaWAN/ChirpStack documentation.

## Corpus (all public)

- ChirpStack open-source docs
- Public LoRaWAN gateway manuals (Kerlink, MultiTech, RAK)
- LoRa Alliance technical specifications
- Public deployment guides

## What this phase teaches

Embeddings · vector search · local LLMs on Apple silicon · prompt engineering · structured output · the basic RAG pipeline and its failure modes.
