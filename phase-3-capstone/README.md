# Phase 3 — `compliance-rag-platform` (capstone)

Weeks 10-12. Productize the work into a vertical-agnostic, multi-tenant RAG SaaS that a regulated enterprise could deploy.

## What gets built

| Week | Build |
|---|---|
| [Week 10](week-10/) | LLM security — red-team `fraudguard-ai`, ship guardrails (PII, prompt injection) |
| [Week 11](week-11/) | Multi-tenancy + governance docs (model card, DPIA, NIST + EU AI Act mapping) |
| [Week 12](week-12/) | Dual-cloud deploy (AWS Bedrock + Azure OpenAI), Terraform IaC, capstone polish |

By end of Phase 3: a deployable `compliance-rag-platform` repo with full architecture diagrams, threat model, governance documentation, and one-command provisioning to either AWS or Azure.

## Why vertical-agnostic

The same RAG engine serves banking, IoT, healthcare, or legal. Productizing across verticals is what architects do; engineers productize for one customer.

## What this phase teaches

LLM threat modeling · OWASP LLM Top 10 · governance and audit documentation · multi-tenant data isolation · dual-cloud deployment · IaC for AI workloads.
