# Week 1 — Foundations: tokens, embeddings, vector search

Building intuition for how LLMs see text. First commits on `lora-ops-assistant`.

## Build this week

- Scaffold the `lora-ops-assistant` repo
- Document loader: parse ChirpStack docs (HTML/MD/PDF) into chunks
- Embed chunks with `sentence-transformers/all-MiniLM-L6-v2`
- Cosine-similarity search
- t-SNE / UMAP visualization to see how docs cluster

## Reading

- Karpathy — "Intro to LLMs" (1hr)
- Karpathy — "Let's build GPT"
- Jay Alammar — Illustrated Transformer
- Jay Alammar — Illustrated Word2Vec

## Takeaway

Why embeddings underpin RAG. Why dimensionality matters. Why chunking is more impactful than which embedding model you choose.
