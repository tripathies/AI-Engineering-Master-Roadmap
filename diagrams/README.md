# Architecture Diagrams

All diagrams are maintained as Mermaid source so they remain editable, reviewable and render natively in GitHub.

## Domain diagrams
1. [LLM Engineering](01-llm-engineering.md) — token-to-response lifecycle, inference and adaptation.
2. [Backend Engineering](02-backend-engineering.md) — API request lifecycle and asynchronous jobs.
3. [RAG Engineering](03-rag-engineering.md) — offline ingestion, online retrieval, and RAG variants.
4. [AI Agents Engineering](04-ai-agents-engineering.md) — agent loop, multi-agent orchestration and safe tool execution.
5. [AI System Design](05-ai-system-design.md) — AI gateway, model routing, cache and serving.
6. [AI Evaluation Engineering](06-ai-evaluation-engineering.md) — benchmark, eval gates and feedback.
7. [Deployment and MLOps](07-deployment-mlops.md) — build/release, deployment choice and runtime.
8. [AI Security and Governance](08-ai-security-governance.md) — trust boundaries and access control.

## Cross-domain diagrams
- [RAG patterns and architecture choices](rag-patterns.md)
- [Deployment decision tree](deployment-decision-tree.md)
- [Enterprise AI cloud reference architecture](enterprise-cloud-reference.md)

## How to read these diagrams
- Arrows show data/control flow, not necessarily network topology.
- Offline ingestion and online query paths are separated where latency requirements differ.
- Security and identity controls are cross-cutting; they are not a final box after the model.
- Choose architecture from requirements and measured trade-offs rather than copying a diagram unchanged.

