# Week 5 — Production RAG over banking regulations

Take naive RAG to compliance-grade. Hybrid search, reranking, citations that an auditor would accept.

## Build this week

Start the `fraudguard-ai` repo.

- Ingest banking regulatory documents (CBUAE, Basel III, FATF AML)
- Hybrid search (BM25 + dense embeddings)
- Reranker — Cohere Rerank or BGE-reranker-v2
- Citations with article/section spans (not just doc IDs)
- Query rewriting + HyDE
- Parent-document retrieval

## Eval

50-question golden set covering common AML/KYC scenarios. Measure:
- Recall@k
- Answer faithfulness (no hallucination)
- Citation accuracy down to article level

## Reading

- "Lost in the Middle" (re-read in this context)
- Cohere reranker docs
- LlamaIndex parent-document retriever

## Takeaway

Compliance use cases demand precision over coverage. Reranking earns its complexity here.
