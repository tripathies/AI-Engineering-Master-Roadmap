# 10 — Practical Projects

Build projects in increasing complexity. Each project should have a working implementation, architecture diagram, README, tests, evaluation evidence, deployment notes and an interview-ready design explanation.

## Project 1 — Secure LLM API service

**Goal:** Build a backend service that accepts a prompt and returns a model response.

**Build:** FastAPI, Pydantic validation, JWT/OAuth integration, managed model API, streaming SSE, Redis rate limit, structured logs and request IDs.

**Architecture:** client → API gateway → auth → FastAPI → model endpoint → streamed response.

**Acceptance criteria**
- Reject invalid payloads and unauthorized requests.
- Stream tokens and handle client disconnects.
- Enforce per-user quotas and request size limits.
- Store provider/model/prompt version and token usage.
- Never log API keys or raw sensitive prompts.
- Include unit tests and an API contract.

**Interview discussion:** sync vs async, SSE vs WebSockets, rate limiting, retry safety, model timeout and cost calculation.

## Project 2 — Enterprise RAG knowledge assistant

**Goal:** Answer questions from a controlled document collection with verifiable citations.

**Build:** PDF/Office parsing, chunking, embeddings, pgvector or vector DB, BM25, hybrid search, reranker, metadata filters, LLM generation and citation validation.

**Architecture:** documents → parser → chunks → embeddings/index; query → ACL filter → hybrid retrieval → reranker → context → model → citation validator.

**Acceptance criteria**
- Every chunk retains source ID, page/section and document version.
- User/tenant permissions are enforced before context assembly.
- Compare at least two chunking strategies.
- Measure Recall@k, MRR/nDCG, faithfulness and answer relevance.
- Demonstrate deletion/re-indexing when a source document changes.
- Abstain when evidence is insufficient.

**Interview discussion:** RAG vs fine-tuning, HNSW, BM25 vs vectors, reranking, ACLs and citation grounding.

## Project 3 — Agentic IT support assistant

**Goal:** Investigate an IT issue using approved read-only tools and prepare a recommended remediation.

**Build:** agent loop, tool calling, ReAct-style execution, state/checkpoints, short-term memory, MCP integration, trajectory tracing and human approval.

**Safety boundary:** start with read-only tools. Add a simulated write action only after authorization, idempotency and approval are implemented.

**Acceptance criteria**
- Agent selects the correct tool for known scenarios.
- Tool arguments are schema-validated and permission-checked.
- Maximum steps, time and cost are enforced.
- Every tool call and observation is traceable.
- Destructive actions require explicit approval.
- Duplicate tool execution does not duplicate side effects.

**Interview discussion:** orchestrator-worker, planning vs reactive loop, HITL, stop conditions and MCP trust.

## Project 4 — Model routing and cost optimizer

**Goal:** Route simple, complex and sensitive requests to appropriate model endpoints.

**Build:** rule/classifier router, two or more model endpoints, fallback policy, token budget, prefix/semantic cache where safe, per-request cost accounting and dashboards.

**Acceptance criteria**
- Define task categories and routing rules.
- Compare quality, P95 latency and cost against a single-model baseline.
- Fallback on defined provider failures without infinite retry.
- Prevent cross-tenant cache leakage.
- Report cost per successful task, not only token cost.

**Interview discussion:** managed API vs self-hosted inference, model cascade, GPU break-even and cache correctness.

## Project 5 — Self-hosted open-weight model serving

**Goal:** Run an open-weight model using a local or cloud GPU inference runtime and expose a controlled API.

**Build:** Ollama for local experimentation; vLLM or another production inference engine for throughput testing; Docker image; GPU VM; optional Kubernetes deployment; load test and monitoring.

**Acceptance criteria**
- Record model licence, weights, tokenizer and quantization.
- Estimate model weights + KV-cache + runtime memory.
- Benchmark concurrency, tokens/sec, TTFT and P95.
- Compare quantized and unquantized quality.
- Add readiness checks, resource limits and rollback procedure.

**Interview discussion:** GPU sizing, quantization, continuous batching, PagedAttention and when Kubernetes is justified.

## Project 6 — Evaluation and observability platform

**Goal:** Detect quality regressions before deployment and diagnose production failures.

**Build:** golden dataset, human labels, LLM judge, rubric, pairwise comparisons, traces, OpenTelemetry, Langfuse, CI eval gates and user feedback.

**Acceptance criteria**
- Version dataset, prompt and model configuration.
- Track retrieval, answer, tool trajectory, safety, latency and cost separately.
- Calibrate LLM judge against human-reviewed samples.
- Fail CI on critical regression thresholds.
- Run a controlled A/B test and report confidence/guardrails.
- Include uplift analysis as an extension for incremental impact.

**Interview discussion:** faithfulness vs relevance, context precision/recall, trajectory evals, P95 and judge bias.

## Project 7 — Production deployment platform

**Goal:** Deploy the application, workers and retrieval components with repeatable infrastructure and controlled releases.

**Build:** Docker, Compose for local stack, GitHub Actions, IaC, cloud container service or Kubernetes, environment configs, secret manager, health checks, autoscaling, canary, alerts and rollback.

**Acceptance criteria**
- Build immutable images and scan dependencies.
- Deploy to development/staging/production with separate configuration.
- Use workload identity or short-lived credentials.
- Run tests and evaluation gates before promotion.
- Demonstrate canary release and rollback.
- Monitor availability, latency, queue depth, token usage and cost.

**Interview discussion:** Container Apps vs Kubernetes vs serverless, GPU placement, CI/CD and infrastructure state.

## Project 8 — AI security red-team lab

**Goal:** Test a RAG/agent application against realistic attacks and prove mitigations.

**Build:** direct and indirect prompt injection cases, jailbreak tests, PII redaction, RAG ACL tests, least-privilege tools, sandboxed execution, secret rotation, audit events and human approval.

**Acceptance criteria**
- Attempt cross-tenant document retrieval and prove denial.
- Test malicious instructions inside retrieved documents.
- Verify model cannot grant itself tool permissions.
- Confirm secrets do not appear in prompts/logs/traces.
- Require approval for high-impact actions.
- Record red-team findings, severity, remediation and retest.

**Interview discussion:** OWASP LLM risks, MCP trust, tool sandboxing, authorization and data poisoning.

## Capstone — Enterprise AI Operations Copilot

Combine all eight domains into one system: secure employee authentication; RAG over approved internal knowledge; an agent that can inspect systems through read-only tools; model routing; streamed UI; quality evaluation; CI/CD deployment; monitoring; audit and human approval for actions.

### Capstone architecture

```mermaid
flowchart TD
 UI[Web UI] --> API[API + Identity]
 API --> POLICY[Policy + Tenant ACL]
 POLICY --> AGENT[Agent Orchestrator]
 AGENT --> RAG[RAG Service]
 RAG --> IDX[(Vector + Keyword Index)]
 AGENT --> ROUTER[Model Router]
 ROUTER --> MANAGED[Managed Model API]
 ROUTER --> SELF[Self-hosted GPU Model]
 AGENT --> TOOLS[Read-only IT / HR tools]
 AGENT --> APPROVAL[Human approval]
 APPROVAL --> ACTION[Approved action executor]
 API --> OBS[Tracing + Metrics + Audit]
 AGENT --> OBS
 RAG --> OBS
 OBS --> EVAL[Evaluation + Feedback]
 DEP[CI/CD + Containers + IaC] --> API
 DEP --> AGENT
 DEP --> RAG
```

### Capstone acceptance criteria
- All user and tool access is authenticated and authorized.
- RAG answers cite approved, current sources.
- Agent actions are bounded and auditable.
- High-impact actions require approval.
- Model choice is justified by measured quality, latency and cost.
- CI runs tests and evaluation gates.
- Canary and rollback are demonstrated.
- Security red-team cases are documented and retested.
- Architecture decisions include alternatives and trade-offs.

## Required deliverables for every project
1. Problem statement and non-functional requirements.
2. Architecture diagram and sequence/data-flow diagram.
3. Repository with reproducible setup.
4. Infrastructure and deployment instructions.
5. Test suite and evaluation report.
6. Threat model and operational runbook.
7. Cost/latency measurements.
8. Interview explanation: design choices, alternatives, failures and lessons.
