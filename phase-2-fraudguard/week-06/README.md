# Week 6 — Vector DB benchmark for fraud-detection workloads

Build a decision matrix. Fraud detection has tight latency budgets (sub-second) — DB choice matters.

## Build this week

Benchmark inside `fraudguard-ai`:
- pgvector (Postgres extension)
- Qdrant (self-hosted Docker)
- Pinecone (managed)
- Weaviate (self-hosted)

Across realistic banking corpus sizes (100k / 1M / 10M chunks):
- Index build time
- Query latency p50 / p95 / p99 (this is the one fraud-detection cares about)
- Recall@10
- Memory / disk footprint
- Cost projection at production scale

## Portfolio site

Side-track: scaffold `mohdfarhanakram.github.io` this week. Astro or Next.js. First page: Home + Projects.

## Takeaway

Justify vector DB choice with numbers, not vendor preference. Different SLA = different DB.
