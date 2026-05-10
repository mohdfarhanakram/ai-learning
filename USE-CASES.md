# Use Cases

Each product is its own repo. This file is the index.

---

## 1. `lora-ops-assistant` — IoT field operations assistant

**Phase 1 · Weeks 1-4**

An AI assistant for LoRaWAN field engineers. RAG over public ChirpStack documentation, gateway manuals, and open deployment guides. Answers diagnostic questions like *"Why is sensor #1234 offline?"* with cited sources.

**Stretch:** Ingest live ChirpStack metrics → LLM-generated daily ops summary.

**Why it exists:** Smart-city, smart-utility, smart-agriculture deployments using LoRaWAN have an underserved field-operations layer. Engineers troubleshoot from PDFs and Slack threads. This is what a real assistant for that workflow looks like.

**Tech:** Sentence-Transformers · Ollama · llama-index basics · Pydantic citations

---

## 2. `fraudguard-ai` — Banking fraud detection agent (CAMARA-integrated)

**Phase 2 · Weeks 5-9**

A multi-agent system for banking fraud detection. Reads regulatory documents (CBUAE, Basel III, FATF AML guidelines), uses **CAMARA** telecom APIs (SIM Swap, Number Verification, Device Status) to verify customer claims, and produces a citable audit trail.

**Why it exists:** Modern AML/KYC fraud detection in banking pulls from telecom signals. CAMARA standardizes those signals as open APIs. This product wires them together with regulatory reasoning.

**Tech:** Hybrid search · Cohere/BGE rerank · CAMARA APIs · LangGraph multi-agent · Langfuse · ragas

**CAMARA contributions:** Substantial upstream contributions during this phase — examples, integrations, possibly a reference sub-project for AI + CAMARA integration.

---

## 3. `compliance-rag-platform` — Multi-tenant compliance RAG SaaS (capstone)

**Phase 3 · Weeks 10-12**

A vertical-agnostic, multi-tenant RAG service. Same engine deployable for banking compliance, IoT operations, healthcare, or legal. Per-tenant isolation, PII redaction (Microsoft Presidio), prompt-injection guards (Llama Guard), full audit logs, dual-cloud deploy (AWS Bedrock + Azure OpenAI), Terraform IaC.

**Why it exists:** Most GenAI demos are single-tenant POCs. Real enterprises need multi-tenant, audited, regulator-ready deployments. This shows how.

**Tech:** AWS Bedrock · Azure OpenAI · Terraform · Presidio · Llama Guard · OpenTelemetry · NIST AI RMF + EU AI Act mapping

---

## Portfolio site

A separate repo `mohdfarhanakram.github.io` aggregates these projects with screenshots, architecture diagrams, and write-ups. Built around weeks 4-6.
