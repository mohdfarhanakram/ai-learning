# Phase 2 — `fraudguard-ai`

Weeks 5-9. Building a multi-agent banking fraud-detection system that combines regulatory reasoning with **CAMARA telecom APIs**.

## What gets built

| Week | Build |
|---|---|
| [Week 5](week-05/) | Production RAG over banking regulations (hybrid search + reranker) |
| [Week 6](week-06/) | Vector DB benchmark — choose for fraud-detection latency budget |
| [Week 7](week-07/) | Single agent — reads regs, calls CAMARA APIs (mock at first) |
| [Week 8](week-08/) | Multi-agent — researcher + verifier + writer with audit trail |
| [Week 9](week-09/) | Eval harness + Langfuse observability — provable accuracy |

By end of Phase 2: a working `fraudguard-ai` repo that takes a fraud-flagged transaction, pulls the relevant regulatory context, calls CAMARA APIs to verify telecom-side signals, and produces a citable decision report.

## Corpus (all public)

- CBUAE consumer protection + AML regulations
- Basel III banking standards
- FATF AML/CFT recommendations
- ADGM Data Protection Regulations
- DIFC Data Protection Law
- CAMARA API specs (Linux Foundation)

## CAMARA contribution track (parallel)

This phase is when the heavy CAMARA contribution lands — finding gaps as we build, contributing examples and integrations upstream. Possible larger contribution: a reference sub-project demonstrating AI + CAMARA integration patterns.

## What this phase teaches

Production RAG · vector DB selection · agent design (ReAct + plan-and-execute) · multi-agent orchestration · evals as engineering · LLM observability and tracing.
