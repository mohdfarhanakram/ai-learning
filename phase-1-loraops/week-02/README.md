# Week 2 — Local LLM integration

Wire a local LLM into the retrieval pipeline. Make it answer questions over retrieved chunks.

## Build this week

- Pull and benchmark local models on M-series: `llama3.1:8b`, `qwen2.5:14b`, `mixtral:8x7b`
- Integrate Ollama into `lora-ops-assistant`
- First chat loop: user question → retrieve top-K → augment prompt → generate answer
- Compare: same question, different models — quality, latency, tokens/sec

## Reading

- Anthropic — "Building effective agents" (concept primer)
- "Attention Is All You Need" (skim figures)
- MLX docs

## Takeaway

Pick the right model for the use case by trade-off, not hype. Local inference on Apple silicon is genuinely production-viable for many workloads.
