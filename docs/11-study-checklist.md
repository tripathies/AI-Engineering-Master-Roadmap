# AI Engineering Master Roadmap — Study Checklist

This is the operational checklist for completing the 160-concept syllabus. It is designed to turn reading into engineering ability: understand the concept, explain why it is useful, apply it to a real scenario, implement it, test it, and defend the trade-offs.

**Core rule:** a topic is not complete because it has been read or watched. It is complete when you can explain it without notes, place it in an architecture, demonstrate it, diagnose a failure, and answer follow-up questions.

- [Master syllabus — exact 160 concepts](00-master-syllabus.md)
- [How the eight domains connect](09-how-domains-connect.md)
- [Practical projects and capstone](10-practical-projects.md)
- [Architecture diagrams](../diagrams/README.md)

---

## 1. How to use this checklist

Study one concept at a time, but keep connecting it to the full system. Do not try to memorise 160 definitions in isolation.

For every concept, complete the **Concept Mastery Card** in Section 3. Use the domain tracker in Section 5 to mark progress. Keep implementation evidence in your own lab repository or notes.

### The four mastery levels

| Level | Label | Evidence required |
|---|---|---|
| 0 | Not started | You have not studied it yet. |
| 1 | Familiar | You can define it and identify its main purpose. |
| 2 | Understand | You can explain how it works, why it is useful, its boundaries and trade-offs. |
| 3 | Applied | You have implemented or tested it, used it in a realistic scenario, and can diagnose at least one failure. |
| 4 | Interview-ready | You can design with it, compare alternatives, defend a decision, discuss failure modes and answer cross-questions without relying on notes. |

**Completion standard:** aim for Level 3 on every original concept. Reach Level 4 for concepts used in your projects, target roles and architecture interviews. Never mark a topic complete at Level 1.

### Recommended study sequence

1. Backend foundations — understand APIs, identity, persistence, concurrency and reliability.
2. LLM Engineering — understand tokens, model behaviour, inference, prompting and model adaptation.
3. RAG Engineering — build retrieval pipelines and grounded responses.
4. AI Agents Engineering — add bounded tool use, state, planning and orchestration.
5. AI System Design — optimise quality, latency, throughput, tenancy and cost.
6. AI Evaluation Engineering — measure quality and prove whether changes help.
7. Deployment and MLOps — package, release, operate and roll back services.
8. AI Security and Governance — threat-model and secure every layer.
9. Integrated projects — connect all eight domains into one production-style system.

This is a learning order, not a claim that security should be postponed until the end. Apply security principles from the first lab and revisit them in every domain.

---

## 2. Before starting: engineering foundations

These are enabling skills, not extra items in the original 160-concept count. Assess yourself honestly; learn the missing foundations as they become necessary.

### Programming and developer workflow
- [ ] Write and debug Python functions, classes, modules and tests.
- [ ] Use virtual environments, dependency files and environment variables.
- [ ] Handle exceptions, logging, type hints and structured data.
- [ ] Use Git branches, commits, pull requests and conflict resolution.
- [ ] Read API documentation and inspect requests with an HTTP client.
- [ ] Use a terminal, Linux filesystem, processes, ports and basic shell commands.

### Data and application foundations
- [ ] Write SQL queries with filtering, joins, grouping and transactions.
- [ ] Explain primary keys, foreign keys, indexes and schema constraints.
- [ ] Understand JSON, serialization, validation and schema evolution.
- [ ] Explain HTTP request/response flow, DNS, TLS and reverse proxies.
- [ ] Distinguish authentication, authorization and auditing.
- [ ] Understand synchronous work, asynchronous work and message queues.

### AI and measurement foundations
- [ ] Explain the difference between training, inference, prompting, retrieval and fine-tuning.
- [ ] Understand vectors, similarity, probability, sampling and basic statistics.
- [ ] Distinguish a metric, a benchmark, a test set and a production SLO.
- [ ] Understand averages, percentiles, variance, confidence intervals and sampling bias.
- [ ] Explain why correlation does not establish causation.

**Foundation checkpoint:** build a small authenticated API that validates JSON, reads/writes a database record, emits structured logs and has automated tests.

---

## 3. Concept Mastery Card — complete this for every topic

Copy this card for each concept. Do not skip the usefulness or real-life scenario fields. They force the connection between technical knowledge and engineering value.

### A. Understand the concept
- [ ] State a precise definition in your own words.
- [ ] Identify the problem it solves.
- [ ] Explain what would become slower, riskier, more expensive or impossible without it.
- [ ] State what the concept is not; distinguish it from commonly confused alternatives.
- [ ] Identify its inputs, outputs, dependencies and state.

### B. Explain its usefulness
- [ ] Explain the direct technical benefit.
- [ ] Explain the business or user outcome it enables.
- [ ] Identify which measurable outcome it can improve: quality, latency, throughput, reliability, security, maintainability or cost.
- [ ] State the conditions under which that benefit is real, and the situations where it provides little value.
- [ ] Give one concrete example of a poor design it helps prevent.

### C. Describe how it works
- [ ] Explain the internal mechanism step by step.
- [ ] Trace one realistic request or data item through the mechanism.
- [ ] Identify important algorithms, protocols, data structures or runtime behaviour.
- [ ] Explain configuration parameters that materially change behaviour.
- [ ] Identify computational, memory, network, storage or operational costs.

### D. Place it in an architecture
- [ ] Draw where it sits in the system.
- [ ] Show upstream dependencies and downstream consumers.
- [ ] Identify the trust boundary and the component responsible for enforcement.
- [ ] Explain whether it runs at build time, ingestion time, request time or production operations time.
- [ ] Show how it interacts with the other seven domains.

### E. Make the real-life connection
- [ ] Describe a realistic organisation and user problem.
- [ ] Identify the user, trigger, data involved and desired outcome.
- [ ] Explain exactly where this concept is used in the workflow.
- [ ] Explain the result if it works correctly.
- [ ] Explain the failure or business impact if it is missing or misconfigured.
- [ ] Identify constraints such as privacy, scale, regulation, legacy systems, budget or availability.

### F. Implement and prove it
- [ ] Build a small working example or a focused experiment.
- [ ] Use a suitable tool, library, API or cloud service; explain why you selected it.
- [ ] Add tests for the normal path, edge cases and failure path.
- [ ] Measure a relevant result instead of relying on opinion.
- [ ] Record configuration, assumptions, setup steps and reproducible evidence.
- [ ] State what would need to change before production use.

### G. Make engineering decisions
- [ ] Identify at least two alternatives.
- [ ] Compare benefits, limitations, complexity, cost and operational burden.
- [ ] Explain when to choose this option.
- [ ] Explain when not to choose it.
- [ ] Identify common anti-patterns and misleading shortcuts.

### H. Operate and troubleshoot it
- [ ] Name the likely failure modes.
- [ ] Identify logs, metrics, traces or alerts that reveal those failures.
- [ ] Explain how to isolate the root cause.
- [ ] Describe recovery, retry, rollback or graceful-degradation behaviour.
- [ ] Identify security, privacy and data-integrity risks.

### I. Prepare for interviews
- [ ] Answer “What is it?” in 30–60 seconds.
- [ ] Answer “Why is it useful?” with a concrete outcome.
- [ ] Explain a real-life scenario from request to result.
- [ ] Draw and explain the architecture without notes.
- [ ] Answer at least three “why”, “what if” or “how would you scale it?” follow-up questions.
- [ ] Defend one design choice and explain one alternative you rejected.
- [ ] Explain one production incident you might see and how you would investigate it.

**Topic sign-off:** mark a topic as mastered only when you have evidence for understanding, usefulness, scenario, architecture and application. For Level 4, also complete decision-making, troubleshooting and interview readiness.

---

## 4. Daily and weekly study routine

### A focused 90-minute session

| Time | Activity | Output |
|---|---|---|
| 10 min | Recall yesterday's concepts without notes | Identify gaps |
| 20 min | Study one new concept from the domain notes | Definition and mechanism |
| 15 min | Explain usefulness and a real-life scenario | Scenario notes |
| 20 min | Draw the flow or architecture | Diagram |
| 20 min | Code, configure, test or inspect a small example | Working evidence |
| 5 min | Answer interview questions from memory | Readiness score |

For a complex concept, use more than one session. Depth matters more than finishing a fixed number of topics per day.

### Weekly review
- [ ] Revisit all topics studied this week without reading the notes first.
- [ ] Explain each topic aloud in plain technical language.
- [ ] Redraw at least one architecture from memory.
- [ ] Complete or improve one implementation lab.
- [ ] Write down the three biggest gaps and address them next week.
- [ ] Run a short interview drill with direct and follow-up questions.
- [ ] Update the topic mastery level and link the evidence.

### Revision intervals
Review a concept after roughly 1 day, 1 week and 1 month. Use active recall: close the notes, explain the concept, draw it and answer a scenario. Re-reading alone is not a sufficient revision method.

---

## 5. The 160-concept study tracker

Check a topic only after you have completed its Concept Mastery Card to at least Level 3. The topic names and order below preserve the canonical master syllabus.

### Domain 01 — LLM Engineering

**Outcome:** explain model input/output behaviour, inference, prompting, adaptation and model selection.

- [ ] 01. Tokenization
- [ ] 02. Transformer Architecture
- [ ] 03. Self-Attention
- [ ] 04. Context Windows
- [ ] 05. KV Cache
- [ ] 06. Temperature and Top-p
- [ ] 07. System Prompts
- [ ] 08. Few-shot Prompting
- [ ] 09. Chain of Thought
- [ ] 10. Reasoning Models
- [ ] 11. Structured Outputs
- [ ] 12. Prompt Caching
- [ ] 13. Token Pricing
- [ ] 14. Hallucinations
- [ ] 15. Multimodal Inputs
- [ ] 16. Fine-tuning with LoRA
- [ ] 17. QLoRA
- [ ] 18. Quantization
- [ ] 19. Distillation
- [ ] 20. Open vs Closed Models

**Real-world scenario drill:** design an AI feature for a customer-support operation. Explain how tokenization and context limits affect request size, how prompt design shapes the response, how structured output supports downstream processing, and when fine-tuning or a different model is justified.

**Domain exit test**
- [ ] Trace text from raw input through token IDs, model layers, logits, decoding and response.
- [ ] Explain why KV cache helps decoding but consumes memory.
- [ ] Compare prompting, RAG and fine-tuning by the problem each solves.
- [ ] Estimate token usage and explain the main cost drivers.
- [ ] Explain how you would test hallucination risk and structured-output validity.

### Domain 02 — Backend Engineering

**Outcome:** build the reliable application boundary for identity, data, APIs, streaming and asynchronous work.

- [ ] 01. REST APIs
- [ ] 02. HTTP and Status Codes
- [ ] 03. Async and Await
- [ ] 04. Streaming with SSE
- [ ] 05. WebSockets
- [ ] 06. Authentication with JWT
- [ ] 07. OAuth 2.0
- [ ] 08. SQL vs NoSQL
- [ ] 09. Database Indexing
- [ ] 10. Transactions and ACID
- [ ] 11. Caching with Redis
- [ ] 12. Message Queues
- [ ] 13. Background Jobs
- [ ] 14. Rate Limiting
- [ ] 15. Idempotency Keys
- [ ] 16. Retries with Backoff
- [ ] 17. File Uploads to S3
- [ ] 18. Pagination
- [ ] 19. Input Validation with Pydantic
- [ ] 20. Logging and Monitoring

**Real-world scenario drill:** build a document-ingestion API. A user uploads a large file; the API authenticates and authorizes the user, validates metadata, stores the file, creates an idempotent job, queues parsing, reports progress and records structured logs.

**Domain exit test**
- [ ] Draw a request path through gateway, identity, API, database, cache, queue, worker and object storage.
- [ ] Explain when to use SSE, WebSockets or ordinary HTTP.
- [ ] Explain how retries can create duplicate work and how idempotency prevents it.
- [ ] Distinguish authentication from authorization.
- [ ] Demonstrate validation, error handling, rate limits and operational logs.

### Domain 03 — RAG Engineering

**Outcome:** retrieve permission-appropriate evidence and produce traceable, grounded answers.

- [ ] 01. Embeddings
- [ ] 02. Cosine Similarity
- [ ] 03. Chunking Strategies
- [ ] 04. Vector Databases
- [ ] 05. pgvector
- [ ] 06. HNSW Indexes
- [ ] 07. Metadata Filtering
- [ ] 08. BM25 Keyword Search
- [ ] 09. Hybrid Search
- [ ] 10. Reranking
- [ ] 11. Query Rewriting
- [ ] 12. HyDE
- [ ] 13. Contextual Retrieval
- [ ] 14. Parent-Child Chunking
- [ ] 15. Document Parsing
- [ ] 16. Citations
- [ ] 17. GraphRAG
- [ ] 18. Agentic RAG
- [ ] 19. Recall@k
- [ ] 20. MRR and nDCG

**Real-world scenario drill:** build a bank-policy assistant over thousands of policy pages. Preserve page, section and version metadata; enforce user and jurisdiction permissions; retrieve evidence; rerank it; answer with citations; and abstain when evidence is insufficient.

**Domain exit test**
- [ ] Draw offline ingestion separately from online query-time retrieval.
- [ ] Explain how chunk size, overlap and document structure affect retrieval.
- [ ] Compare vector search, BM25, hybrid search and reranking.
- [ ] Explain HNSW and the recall/latency/index trade-offs.
- [ ] Measure retrieval quality with Recall@k, MRR and nDCG.
- [ ] Demonstrate source versioning, access control, citations and document deletion/re-indexing.

### Domain 04 — AI Agents Engineering

**Outcome:** design controlled multi-step workflows with tools, state, planning and safe stopping.

- [ ] 01. Tool Calling
- [ ] 02. The Agent Loop
- [ ] 03. ReAct Pattern
- [ ] 04. Planning
- [ ] 05. Reflection
- [ ] 06. Short-term Memory
- [ ] 07. Long-term Memory
- [ ] 08. MCP Servers
- [ ] 09. MCP Clients
- [ ] 10. Agent Skills
- [ ] 11. Multi-agent Handoffs
- [ ] 12. Orchestrator-Worker Pattern
- [ ] 13. LangGraph
- [ ] 14. OpenAI Agents SDK
- [ ] 15. State and Checkpoints
- [ ] 16. Human in the Loop
- [ ] 17. Context Engineering
- [ ] 18. Context Compaction
- [ ] 19. Stop Conditions
- [ ] 20. A2A Protocol

**Real-world scenario drill:** design an IT operations assistant that investigates an incident using read-only tools, gathers evidence, proposes a fix and requests human approval before any production change. Bound its steps, time, token use and tool permissions.

**Domain exit test**
- [ ] Trace a full model tool-call round trip and identify where the application executes and authorizes the tool.
- [ ] Compare a deterministic workflow, a ReAct loop and a planned workflow.
- [ ] Explain state, checkpoints, memory and context compaction.
- [ ] Show how you prevent loops, duplicate side effects and unsafe tool access.
- [ ] Explain when multi-agent coordination adds value and when it adds unnecessary complexity.
- [ ] Demonstrate human approval for consequential actions.

### Domain 05 — AI System Design

**Outcome:** design for target quality, workload, latency, throughput, reliability, tenancy and cost.

- [ ] 01. Model Routing
- [ ] 02. Model Fallbacks
- [ ] 03. Semantic Caching
- [ ] 04. Prefix Caching
- [ ] 05. Token Budgets
- [ ] 06. Streaming Responses
- [ ] 07. Time to First Token
- [ ] 08. Throughput vs Latency
- [ ] 09. Inference Serving with vLLM
- [ ] 10. Continuous Batching
- [ ] 11. PagedAttention
- [ ] 12. Speculative Decoding
- [ ] 13. GPU vs API Cost
- [ ] 14. Batch Inference
- [ ] 15. Async Job Pipelines
- [ ] 16. Provider Rate Limits
- [ ] 17. Multi-tenant Design
- [ ] 18. RAG vs Fine-tuning
- [ ] 19. Context Window Management
- [ ] 20. Cost Optimization

**Real-world scenario drill:** design an enterprise assistant with interactive and batch workloads. Route simple tasks to a lower-cost model, preserve quality for complex tasks, isolate tenants, handle provider throttling, and compare managed API cost with self-hosted GPU cost using measured workload assumptions.

**Domain exit test**
- [ ] Define workload assumptions and SLOs before selecting architecture.
- [ ] Explain TTFT, end-to-end latency, throughput and P95/P99.
- [ ] Compare response caching, semantic caching and prefix caching.
- [ ] Explain batching, PagedAttention and GPU memory constraints.
- [ ] Design safe fallback and rate-limit handling.
- [ ] Estimate cost per successful task, including retries, operations and idle capacity.

### Domain 06 — AI Evaluation Engineering

**Outcome:** measure quality, safety and operational performance and prove whether a change creates improvement.

- [ ] 01. Golden Datasets
- [ ] 02. Error Analysis
- [ ] 03. LLM as a Judge
- [ ] 04. Pairwise Comparison
- [ ] 05. Rubric Scoring
- [ ] 06. Faithfulness
- [ ] 07. Answer Relevance
- [ ] 08. Context Precision
- [ ] 09. Tool Call Accuracy
- [ ] 10. Trajectory Evals
- [ ] 11. Regression Evals in CI
- [ ] 12. A/B Testing Prompts
- [ ] 13. Human Labeling
- [ ] 14. Synthetic Test Data
- [ ] 15. Tracing
- [ ] 16. Langfuse
- [ ] 17. OpenTelemetry for LLMs
- [ ] 18. P95 Latency
- [ ] 19. Cost per Request
- [ ] 20. User Feedback Loops

**Real-world scenario drill:** a new retrieval strategy appears to improve answer quality. Build a controlled evaluation comparing the old and new versions. Separate retrieval quality, answer faithfulness, relevance, safety, latency and cost; use human-reviewed samples to calibrate an LLM judge.

**Domain exit test**
- [ ] Build a versioned golden dataset with normal, edge, adversarial and high-impact cases.
- [ ] Explain why one aggregate score is not enough.
- [ ] Distinguish faithfulness, answer relevance and context precision.
- [ ] Calibrate judge results against human review.
- [ ] Trace a request across retrieval, generation and tool calls.
- [ ] Design regression gates and a controlled A/B test.
- [ ] Explain how you would estimate incremental impact rather than confuse correlation with causation.

### Domain 07 — Deployment and MLOps

**Outcome:** package, release, scale, monitor and recover AI application and model workloads.

- [ ] 01. Docker
- [ ] 02. Docker Compose
- [ ] 03. Kubernetes Basics
- [ ] 04. CI/CD Pipelines
- [ ] 05. GitHub Actions
- [ ] 06. Eval Gates in CI
- [ ] 07. Environment Configs
- [ ] 08. Infrastructure as Code
- [ ] 09. Serverless Functions
- [ ] 10. GPU Instances
- [ ] 11. Ollama for Local Models
- [ ] 12. Autoscaling
- [ ] 13. Load Balancing
- [ ] 14. Canary Releases
- [ ] 15. Feature Flags
- [ ] 16. Prompt Versioning
- [ ] 17. Model Versioning
- [ ] 18. Health Checks
- [ ] 19. Alerts and Dashboards
- [ ] 20. Rollbacks

**Real-world scenario drill:** deploy an AI service with a web API, ingestion worker, retrieval service and model endpoint. Compare a managed model endpoint with self-hosted inference. Show what is packaged in containers, what is scheduled by Kubernetes (if justified), where GPU compute is allocated, and how releases are rolled back.

**Domain exit test**
- [ ] Explain the difference between an image, container, orchestrator, VM, serverless runtime and GPU.
- [ ] Distinguish provider-managed model APIs from self-hosted model inference.
- [ ] Build a repeatable CI/CD pipeline with tests and evaluation gates.
- [ ] Explain environment separation, secrets and infrastructure as code.
- [ ] Demonstrate health checks, autoscaling, canary release and rollback.
- [ ] Explain why Kubernetes is not automatically the right answer for every deployment.

### Domain 08 — AI Security and Governance

**Outcome:** protect users, data, models, tools and enterprise operations across the AI lifecycle.

- [ ] 01. Prompt Injection
- [ ] 02. Indirect Prompt Injection
- [ ] 03. Jailbreaks
- [ ] 04. OWASP Top 10 for LLMs
- [ ] 05. Input Guardrails
- [ ] 06. Output Validation
- [ ] 07. PII Redaction
- [ ] 08. Data Leakage
- [ ] 09. Least-privilege Tools
- [ ] 10. Tool Sandboxing
- [ ] 11. Secrets Management
- [ ] 12. API Key Rotation
- [ ] 13. Authorization for Agents
- [ ] 14. Human Approval for Actions
- [ ] 15. Content Moderation
- [ ] 16. Data Poisoning
- [ ] 17. Access Control in RAG
- [ ] 18. MCP Server Trust
- [ ] 19. Audit Logging
- [ ] 20. Red Teaming

**Real-world scenario drill:** threat-model a multi-tenant RAG agent that reads internal documents and can call business tools. Test malicious instructions in uploaded documents, cross-tenant retrieval, over-privileged tools, secret exposure and unauthorized actions. Record mitigations and retest evidence.

**Domain exit test**
- [ ] Distinguish direct prompt injection, indirect prompt injection and jailbreak attempts.
- [ ] Explain why system prompts and model refusals are not security controls by themselves.
- [ ] Demonstrate server-side authorization and least-privilege tool execution.
- [ ] Prove RAG tenant/document permissions are enforced before context reaches the model.
- [ ] Demonstrate secret isolation, audit events and approval for high-impact actions.
- [ ] Run a red-team test, document severity and retest the fix.

---

## 6. Supplemental evaluation and engineering extensions

These are important extensions, not replacements for the 160 original concepts. Keep them visibly separate from the original syllabus.

- [ ] **Uplift analysis:** estimate the incremental effect of a change against a control group or baseline. Example: determine whether a new prompt increases successful task completion, not merely whether the new group has a higher raw score.
- [ ] **LIME:** explain an individual prediction by approximating model behaviour locally with an interpretable model.
- [ ] **SHAP:** attribute a prediction to input features using Shapley-value-based explanations.
- [ ] **Drift detection:** detect changes in input data, model outputs, retrieval distributions or real-world outcomes over time.
- [ ] **Calibration:** test whether confidence estimates correspond to observed correctness or outcome frequency.
- [ ] **Robustness testing:** measure behaviour under noisy, incomplete, adversarial or out-of-distribution inputs.
- [ ] **Online experimentation:** run controlled production experiments with guardrail metrics and a defined stopping/decision rule.
- [ ] **Causal inference basics:** understand treatment, control, confounding, selection bias and why uplift claims need a valid comparison.
- [ ] **Reliability engineering:** define SLIs, SLOs, error budgets, incident response and graceful degradation.
- [ ] **Data and model lineage:** track dataset, source, embedding, prompt, model, code and deployment versions.

### Important distinction: explainability tools
LIME and SHAP are explainability techniques commonly used for interpretable model analysis. They do not automatically explain the full reasoning process of a generative LLM, prove that an answer is true, or replace task-specific evaluation. Select an explanation method only after defining what decision or behaviour is being explained.

---

## 7. Project and portfolio checklist

Do not build all projects as disconnected demos. Each should prove a different engineering capability and create reusable components for the capstone.

### Project 1 — Secure LLM API service
- [ ] Problem statement, API contract and architecture diagram.
- [ ] Authentication, authorization, payload validation and request IDs.
- [ ] Managed model endpoint integration and streaming.
- [ ] Rate limiting, timeout, error handling and safe retries.
- [ ] Token/cost accounting and structured logs.
- [ ] Tests for unauthorized requests, invalid payloads and provider failures.

### Project 2 — Enterprise RAG knowledge assistant
- [ ] Document ingestion, parsing, cleaning and version metadata.
- [ ] Chunking comparison with a documented reason for the selected strategy.
- [ ] Embedding and vector index plus keyword retrieval.
- [ ] Hybrid retrieval, reranking and metadata/ACL filters.
- [ ] Citations, source validation, abstention and deletion/re-indexing.
- [ ] Retrieval and answer evaluation report.

### Project 3 — Agentic IT support assistant
- [ ] Bounded agent loop with approved read-only tools.
- [ ] Typed tool schemas, authorization and timeouts.
- [ ] State/checkpoints, trace and stop conditions.
- [ ] Step, time and cost budgets.
- [ ] Human approval before consequential actions.
- [ ] Tests for incorrect tool selection, repeated calls and denied actions.

### Project 4 — Model routing and cost optimizer
- [ ] Define task categories and quality requirements.
- [ ] Integrate at least two suitable model endpoints.
- [ ] Implement routing, fallback and rate-limit handling.
- [ ] Add token budgets and safe caching where appropriate.
- [ ] Compare quality, P95 latency and cost to a baseline.
- [ ] Report cost per successful task and failure behaviour.

### Project 5 — Self-hosted open-weight model serving
- [ ] Record model licence, weights, tokenizer and runtime.
- [ ] Run a local model using Ollama or another suitable runtime.
- [ ] Run a representative inference benchmark.
- [ ] Estimate model memory, KV-cache demand and concurrency limits.
- [ ] Compare quantized and non-quantized quality and performance.
- [ ] Document GPU, container, VM and optional Kubernetes responsibilities.

### Project 6 — Evaluation and observability platform
- [ ] Version golden datasets, prompts and model configurations.
- [ ] Combine deterministic checks, human review and calibrated LLM judging.
- [ ] Evaluate retrieval, answer, tool trajectory, safety and operations separately.
- [ ] Add traces, latency, token and cost metrics.
- [ ] Add evaluation gates to CI.
- [ ] Run an A/B experiment and explain its limitations.

### Project 7 — Production deployment platform
- [ ] Build immutable container images.
- [ ] Automate test, scan, build and deploy stages.
- [ ] Separate environments and securely inject configuration.
- [ ] Use infrastructure as code and appropriate workload identity.
- [ ] Demonstrate health checks, scaling, canary and rollback.
- [ ] Add alerts and an operational runbook.

### Project 8 — AI security red-team lab
- [ ] Build a threat model and identify trust boundaries.
- [ ] Test direct and indirect prompt injection and jailbreak cases.
- [ ] Test cross-tenant RAG and cache isolation.
- [ ] Test tool authorization, sandboxing and approval.
- [ ] Verify secrets and PII are not exposed in prompts, logs or traces.
- [ ] Record findings, severity, mitigations and retest evidence.

### Capstone — Enterprise AI Operations Copilot
- [ ] Combine all eight domains in one coherent architecture.
- [ ] Authenticate users and enforce tenant/resource authorization.
- [ ] Retrieve current, permission-appropriate knowledge with citations.
- [ ] Use bounded agents and approved tools.
- [ ] Route models based on quality, latency, privacy and cost.
- [ ] Evaluate quality, security and production performance.
- [ ] Deploy with CI/CD, monitoring, audit and rollback.
- [ ] Require human approval for high-impact actions.
- [ ] Present architecture decisions, alternatives, measured results and known limitations.

### Required evidence for every project
- [ ] Problem statement and functional/non-functional requirements.
- [ ] Architecture diagram and at least one sequence or data-flow diagram.
- [ ] Reproducible source code and setup instructions.
- [ ] Automated tests and evaluation results.
- [ ] Security/threat considerations.
- [ ] Deployment notes and operational runbook.
- [ ] Measured latency, quality and cost where relevant.
- [ ] Known limitations and next improvements.
- [ ] Five interview questions with concise, defensible answers.

---

## 8. Cross-domain architecture readiness

Use this checklist to test whether you understand a production system rather than eight independent subjects.

- [ ] Trace a user request from client to backend, identity and authorization.
- [ ] Explain when an agent is needed and when a direct model call is sufficient.
- [ ] Trace the RAG ingestion path and online retrieval path separately.
- [ ] Explain how the selected model receives context and returns output.
- [ ] Identify the role of model routing, caching, token budgets and serving.
- [ ] Explain how evaluations and traces detect a quality regression.
- [ ] Trace the build, release, deployment, scaling and rollback path.
- [ ] Identify trust boundaries, sensitive data paths and action permissions.
- [ ] Explain how a failure in one domain affects the others.
- [ ] Diagnose at least five incidents using evidence, not guesswork.

### Required incident drills
- [ ] Wrong answer: isolate parsing, retrieval, reranking, context assembly, generation and evaluation.
- [ ] Slow response: isolate queueing, network, routing, prefill, decoding, tools and cold starts.
- [ ] Unexpected cost increase: inspect token growth, model choice, cache misses, retries, loops and idle compute.
- [ ] Unsafe agent action: inspect tool permissions, argument validation, approvals, identity and audit.
- [ ] Cross-tenant data exposure: inspect identity propagation, RAG filters, caches, storage and logs.
- [ ] Failed deployment: inspect image, configuration, secrets, identity, networking, health and rollback.

---

## 9. Interview readiness checklist

For each domain, practise three levels of questions.

**Level 1 — Explain:** define a concept and state what problem it solves.

**Level 2 — Design:** choose a technology or pattern for a real workload and defend the choice.

**Level 3 — Diagnose:** investigate a failure using architecture, logs, metrics, traces and measurable evidence.

- [ ] Give a 2-minute overview of the complete AI system architecture.
- [ ] Explain a topic without relying on vendor buzzwords.
- [ ] Compare at least two implementation options and their trade-offs.
- [ ] Draw a clean architecture and trace a request through it.
- [ ] Estimate the likely latency, capacity, memory or cost constraints.
- [ ] Describe security and failure handling, not only the happy path.
- [ ] Answer “why not the alternative?” for your major design choices.
- [ ] Explain a project you built, the evidence it produced and what you would improve.
- [ ] Admit uncertainty clearly and describe how you would validate an assumption.

### A useful answer structure
1. **Context:** state the problem and constraints.
2. **Decision:** state the design or technology selected.
3. **Reason:** connect the choice to quality, latency, scale, security or cost.
4. **Flow:** explain how the request/data moves through the system.
5. **Trade-off:** state what the choice costs or does not solve.
6. **Evidence:** describe the test, metric or experiment that validates it.

---

## 10. Production-readiness gate

A working demo is not automatically production-ready. Before calling a project production-capable, verify:

### Correctness and quality
- [ ] Expected behaviour and critical failure cases are documented.
- [ ] Evaluation data is representative, versioned and reviewed.
- [ ] Quality thresholds and release gates are defined.
- [ ] The system can abstain or fail safely when evidence is insufficient.

### Reliability and performance
- [ ] Timeouts, bounded retries and cancellation are implemented.
- [ ] Load, latency and concurrency have been tested.
- [ ] Capacity and scaling limits are documented.
- [ ] Health checks and dependency failure behaviour are tested.

### Security and governance
- [ ] Identity and authorization are enforced server-side.
- [ ] Tenant and document permissions are tested.
- [ ] Secrets are managed and rotated appropriately.
- [ ] Sensitive data logging and retention are controlled.
- [ ] Tools are least-privilege and consequential actions are governed.
- [ ] Audit and incident processes are documented.

### Operability and cost
- [ ] Logs, metrics and traces use correlation identifiers.
- [ ] Alerts have owners and actionable runbooks.
- [ ] Cost per successful task is measured.
- [ ] Model, prompt, data and infrastructure versions are traceable.
- [ ] Rollback or recovery has been demonstrated.

---

## 11. Final completion standard

You are ready to describe yourself as having practical AI engineering capability when you can:

- [ ] Explain all eight domains and how they connect.
- [ ] Reach Level 3 mastery on all 160 original concepts.
- [ ] Reach Level 4 on the concepts used in your portfolio projects.
- [ ] Build and explain the core projects with reproducible evidence.
- [ ] Deliver the capstone as an integrated, secured and evaluated system.
- [ ] Diagnose cross-domain failures using telemetry and structured reasoning.
- [ ] Defend architecture decisions with explicit constraints, alternatives and measurements.
- [ ] Explain what you have not implemented yet without overstating your experience.

**The objective is not to tick every box quickly. The objective is to become able to design, build, evaluate, secure and operate AI systems—and explain why each engineering decision is appropriate.**
