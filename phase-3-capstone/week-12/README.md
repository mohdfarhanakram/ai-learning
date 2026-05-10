# Week 12 — Capstone: dual-cloud deploy + polish

Deploy to two clouds. Show production-readiness. Ship the architecture story.

## Build this week

Deploy `compliance-rag-platform` to:

**AWS deployment**
- AWS Bedrock for LLM inference
- OpenSearch Serverless for vector search
- Lambda + API Gateway for the agent layer
- Terraform module: `terraform/aws/`

**Azure deployment**
- Azure OpenAI for LLM inference
- AI Search for vector search
- Container Apps for the agent layer
- Terraform module: `terraform/azure/`

**Shared layer**
- Self-hosted Langfuse for observability
- GitHub Actions CI/CD

## Documentation in `/docs`

- Architecture diagram (one for each cloud)
- Threat model (STRIDE applied to LLM)
- Sequence diagrams for the multi-agent flow
- Runbook (deploy, monitor, incident response)
- Cost model at 1, 10, 100 tenants

## Takeaway

A multi-tenant LLM service that a regulated enterprise could deploy is a fundamentally different artifact than a hosted demo.
