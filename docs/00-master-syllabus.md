# Master Syllabus — 8 Core Engineering Domains

This page is the canonical coverage checklist. Preserve the order and wording of the 20 concepts in each domain. A checked item means the topic has been studied and practised, not merely read.

## 01. LLM Engineering — 20 concepts

1. Tokenization
2. Transformer Architecture
3. Self-Attention
4. Context Windows
5. KV Cache
6. Temperature and Top-p
7. System Prompts
8. Few-shot Prompting
9. Chain of Thought
10. Reasoning Models
11. Structured Outputs
12. Prompt Caching
13. Token Pricing
14. Hallucinations
15. Multimodal Inputs
16. Fine-tuning with LoRA
17. QLoRA
18. Quantization
19. Distillation
20. Open vs Closed Models

## 02. Backend Engineering — 20 concepts

1. REST APIs
2. HTTP and Status Codes
3. Async and Await
4. Streaming with SSE
5. WebSockets
6. Authentication with JWT
7. OAuth 2.0
8. SQL vs NoSQL
9. Database Indexing
10. Transactions and ACID
11. Caching with Redis
12. Message Queues
13. Background Jobs
14. Rate Limiting
15. Idempotency Keys
16. Retries with Backoff
17. File Uploads to S3
18. Pagination
19. Input Validation with Pydantic
20. Logging and Monitoring

## 03. RAG Engineering — 20 concepts

1. Embeddings
2. Cosine Similarity
3. Chunking Strategies
4. Vector Databases
5. pgvector
6. HNSW Indexes
7. Metadata Filtering
8. BM25 Keyword Search
9. Hybrid Search
10. Reranking
11. Query Rewriting
12. HyDE
13. Contextual Retrieval
14. Parent-Child Chunking
15. Document Parsing
16. Citations
17. GraphRAG
18. Agentic RAG
19. Recall@k
20. MRR and nDCG

## 04. AI Agents Engineering — 20 concepts

1. Tool Calling
2. The Agent Loop
3. ReAct Pattern
4. Planning
5. Reflection
6. Short-term Memory
7. Long-term Memory
8. MCP Servers
9. MCP Clients
10. Agent Skills
11. Multi-agent Handoffs
12. Orchestrator-Worker Pattern
13. LangGraph
14. OpenAI Agents SDK
15. State and Checkpoints
16. Human in the Loop
17. Context Engineering
18. Context Compaction
19. Stop Conditions
20. A2A Protocol

## 05. AI System Design — 20 concepts

1. Model Routing
2. Model Fallbacks
3. Semantic Caching
4. Prefix Caching
5. Token Budgets
6. Streaming Responses
7. Time to First Token
8. Throughput vs Latency
9. Inference Serving with vLLM
10. Continuous Batching
11. PagedAttention
12. Speculative Decoding
13. GPU vs API Cost
14. Batch Inference
15. Async Job Pipelines
16. Provider Rate Limits
17. Multi-tenant Design
18. RAG vs Fine-tuning
19. Context Window Management
20. Cost Optimization

## 06. AI Evaluation Engineering — 20 concepts

1. Golden Datasets
2. Error Analysis
3. LLM as a Judge
4. Pairwise Comparison
5. Rubric Scoring
6. Faithfulness
7. Answer Relevance
8. Context Precision
9. Tool Call Accuracy
10. Trajectory Evals
11. Regression Evals in CI
12. A/B Testing Prompts
13. Human Labeling
14. Synthetic Test Data
15. Tracing
16. Langfuse
17. OpenTelemetry for LLMs
18. P95 Latency
19. Cost per Request
20. User Feedback Loops

**Evaluation extensions:** uplift analysis, LIME, SHAP, drift detection, calibration, robustness testing and online experimentation. These extend the screenshot list; they do not replace its 20 entries. Uplift analysis estimates the incremental effect of a treatment (for example, a new prompt or retrieval strategy) against a control, rather than merely comparing raw outcome rates.

## 07. Deployment and MLOps — 20 concepts

1. Docker
2. Docker Compose
3. Kubernetes Basics
4. CI/CD Pipelines
5. GitHub Actions
6. Eval Gates in CI
7. Environment Configs
8. Infrastructure as Code
9. Serverless Functions
10. GPU Instances
11. Ollama for Local Models
12. Autoscaling
13. Load Balancing
14. Canary Releases
15. Feature Flags
16. Prompt Versioning
17. Model Versioning
18. Health Checks
19. Alerts and Dashboards
20. Rollbacks

## 08. AI Security and Governance — 20 concepts

1. Prompt Injection
2. Indirect Prompt Injection
3. Jailbreaks
4. OWASP Top 10 for LLMs
5. Input Guardrails
6. Output Validation
7. PII Redaction
8. Data Leakage
9. Least-privilege Tools
10. Tool Sandboxing
11. Secrets Management
12. API Key Rotation
13. Authorization for Agents
14. Human Approval for Actions
15. Content Moderation
16. Data Poisoning
17. Access Control in RAG
18. MCP Server Trust
19. Audit Logging
20. Red Teaming

## Coverage rules

- The eight domains contain **160 original concepts** (8 × 20).
- Do not silently rename, merge or drop an original concept.
- Teach cross-domain concepts in their primary domain and explain their secondary relationships. Example: KV Cache is primarily an LLM inference concept and is also relevant to serving cost/latency in AI System Design.
- Additions must be labelled **Extension** so that source-derived topics remain distinguishable.
- A concept is complete only when definition, purpose, mechanism, architecture, enterprise use, implementation, decisions, failure modes, relationships and interview follow-ups are documented.
