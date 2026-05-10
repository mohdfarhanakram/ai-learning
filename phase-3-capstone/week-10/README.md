# Week 10 — LLM Security

Red-team the system you just built. Threat-model end to end.

## Build this week

Start `compliance-rag-platform` repo. Take `fraudguard-ai` and:

Red-team scenarios — replicate, document, mitigate, re-test:
- Direct prompt injection
- Indirect injection (poisoned regulatory document in corpus)
- Jailbreaks (DAN-style, encoding tricks, multi-turn manipulation)
- Data exfiltration via tool use
- PII leakage through retrieval
- Cross-tenant data bleed

Add guardrail layer:
- PII detection/redaction (Microsoft Presidio) — both input and output
- Prompt-injection guard (Llama Guard or Lakera)
- Output filtering (sensitive financial data classification)
- Rate limiting + abuse detection

## Frameworks

- **OWASP LLM Top 10** — memorize all 10
- MITRE ATLAS (adversarial AI tactics)

## Tools

- Lakera Guard
- NeMo Guardrails
- Microsoft Presidio (PII detection)
- Llama Guard (Meta)
- Prompt Shields (Azure)

## Takeaway

Threat-model an LLM system end-to-end: prompt, retrieval, tools, output. Most "AI security" tutorials only cover the prompt.
