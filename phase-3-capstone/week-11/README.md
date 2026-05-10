# Week 11 — Multi-tenancy + AI Governance

Ship the artifacts regulated buyers actually require. Add multi-tenant isolation.

## Multi-tenancy build

In `compliance-rag-platform`:
- Per-tenant document collections (vector DB level isolation)
- Per-tenant API keys + auth
- Per-tenant audit log (every prompt, retrieval, response, cost, latency)
- Per-tenant cost dashboard
- Per-tenant rate limiting

## Governance documentation

Ship usable, filled-in documents in `/docs`:
- Model card — for the LLM(s) used
- AI System Card — for the platform
- DPIA (Data Protection Impact Assessment)
- AI incident response runbook
- Acceptable use policy
- Data sheet for representative corpora

## Compliance frameworks to map against

- 🇺🇸 NIST AI RMF — framework + playbook
- 🇪🇺 EU AI Act — risk tier + high-risk obligations
- 🌍 ISO/IEC 42001 — AI Management System
- 🇦🇪 NESA · ISR v2 · ADGM/DIFC Data Protection
- Banking-specific: CBUAE consumer protection · Basel III operational risk

Mapping doc: which artifact satisfies which framework requirement.

## Takeaway

Governance documentation is a sales tool, not bureaucracy. Regulated buyers pre-screen on it.
