# 09 — How All Eight Domains Connect

**Companion diagrams:** [All domain diagrams](../diagrams/README.md) · [Enterprise cloud reference architecture](../diagrams/enterprise-cloud-reference.md)

The domains are not eight isolated subjects. They form one production system. Each domain owns a different failure surface, and a mature engineer can trace an outcome across all of them.

## Integrated enterprise AI architecture

```mermaid
flowchart TB
 U[Employee / customer] --> B[02 Backend API + identity]
 B --> SEC[08 Security, policy and tenant authorization]
 SEC --> AG[04 Agent orchestration]
 AG --> RAG[03 RAG retrieval]
 RAG --> DATA[(Documents / vector + keyword indexes)]
 AG --> LLM[01 LLM model inference]
 LLM --> SYS[05 Model routing, cache, serving, budgets]
 SYS --> API[Provider API / managed model platform / self-hosted GPU]
 AG --> TOOLS[Approved tools / MCP / enterprise APIs]
 TOOLS --> B
 AG --> EVAL[06 Evaluation, traces and feedback]
 B --> DEP[07 Containers, CI/CD and runtime]
 AG --> DEP
 EVAL --> DEP
 SEC --> AUDIT[Audit / governance]
 EVAL --> AUDIT
```

## One request, end to end

1. **Backend Engineering** receives the request, authenticates the caller, validates input and establishes a correlation ID.
2. **Security and Governance** resolve tenant, user and resource permissions. Input checks run before untrusted content enters the workflow.
3. **Agent Engineering** decides whether the request needs a direct model response, retrieval, or one or more approved tools.
4. **RAG Engineering** parses the query, applies access filters, retrieves lexical/vector candidates, reranks and assembles source-backed context.
5. **LLM Engineering** provides the model behaviour: tokenization, context processing, decoding and structured output.
6. **AI System Design** routes to an appropriate model/endpoint, manages token budget, cache, concurrency, streaming and cost.
7. **Evaluation Engineering** records traces and evaluates retrieval, answer grounding, tool trajectory, latency, cost and feedback.
8. **Deployment and MLOps** package and run the services, promote versions, scale capacity, monitor health and roll back failures.
9. **Security and Governance** retain audit evidence and enforce retention, access, review and incident processes across the lifecycle.

## Dependency map

| Domain | Depends on | Produces / enables |
|---|---|---|
| LLM Engineering | model/tokenizer/provider or weights | inference capability |
| Backend Engineering | identity, databases, queues, APIs | reliable application boundary |
| RAG Engineering | backend, parsers, embedding model, storage, ACLs | grounded evidence |
| Agent Engineering | LLM, backend tools, state, policy | multi-step task execution |
| AI System Design | model endpoints, workload metrics, infrastructure | scalable cost/latency architecture |
| Evaluation Engineering | datasets, traces, labels, outputs | quality evidence and release gates |
| Deployment and MLOps | source, artefacts, infrastructure, CI | repeatable production operations |
| Security and Governance | identity, data classification, policy, audit | controlled and accountable operation |

## Example: employee HR policy assistant

- Employee asks: “Can I carry forward unused leave?”
- Backend authenticates employee and resolves country/legal entity.
- Security checks employee's document access and regional scope.
- RAG retrieves current leave policy and effective date; hybrid search helps exact policy names and natural-language questions.
- Reranker selects the most relevant sections; LLM generates a concise answer with citations.
- System design routes the query to an economical model and streams the response.
- Evaluation checks faithfulness, relevance, citation support and P95 latency.
- Deployment runs the API, worker and retrieval services with CI evaluation gates.
- Audit records source version and access decision without unnecessarily storing sensitive content.

## Cross-domain incident diagnosis

| Symptom | First domains to inspect | Why |
|---|---|---|
| Wrong policy answer | RAG, LLM, Evaluation | Determine whether evidence was missing, generation was wrong or eval missed it. |
| Slow first token | System Design, Backend, Deployment | Queueing, prefill, network, routing or cold start. |
| Agent took wrong action | Agents, Security, Backend | Tool selection, authorization, schema or side-effect control. |
| Cost spike | System Design, LLM, Evaluation | Model routing, token growth, retries, cache miss or repeated tool calls. |
| Data from another tenant | Security, RAG, Backend | ACL/filter/cache boundary failure. |
| Deployment works locally but not prod | Deployment, Backend, Security | Config, identity, networking, secrets or resource mismatch. |

## Architecture interview framework
Start with requirements and risk classification; draw the request/data flow; identify trust boundaries; define synchronous versus asynchronous work; select model and retrieval strategy; estimate throughput, latency and cost; define eval gates and SLOs; describe deployment, scaling, rollback and audit. Explain alternatives and trade-offs at every decision.
