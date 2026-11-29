# 05 — AI System Design

## Outcome
Design inference and application architecture around workload shape, quality, latency, throughput, reliability, tenant isolation and total cost.

## Reference architecture

```mermaid
flowchart LR
 C[Client] --> G[Gateway / auth / quota]
 G --> R[Model router]
 R -->|simple| S[Small / fast model]
 R -->|complex| L[Large / reasoning model]
 R -->|private / custom| H[Self-hosted endpoint]
 S --> O[Response normalizer]
 L --> O
 H --> O
 G --> RC[(Semantic cache)]
 O --> RC
 O --> C
 R --> M[Metrics / traces / cost]
```

## The 20 concepts

### 1. Model Routing
Model routing selects a model based on task type, complexity, sensitivity, quality target, latency and cost. A classifier, rules engine or cascade can route simple tasks to a small model and difficult tasks to a stronger model. Evaluate routing accuracy and fallback behaviour; a bad router can reduce quality before inference begins. **Probe:** design routing for summarization, code generation and regulated advice.

### 2. Model Fallbacks
A fallback sends a request to an alternate provider/model when the primary is unavailable, throttled or fails a defined quality/technical condition. Preserve request semantics, privacy class and output contract. Avoid retrying the same failed provider indefinitely and test whether the fallback is capable enough for the task. **Probe:** what failures should trigger fallback versus immediate error?

### 3. Semantic Caching
Semantic caching reuses a prior response when a new query is sufficiently similar to a cached query. It can reduce latency and model spend, but similarity does not guarantee equivalent intent. Cache keys must include tenant, permissions, model/prompt version and relevant context; exclude volatile or high-risk tasks. **Probe:** why is a globally shared semantic cache dangerous in a multi-tenant RAG system?

### 4. Prefix Caching
Prefix caching reuses model computation for an identical prompt prefix, such as stable system instructions or shared policy context. It differs from semantic caching: the prefix must match according to provider/engine cache rules. Arrange stable content before variable content where supported and measure cache-hit rate. **Probe:** compare prefix cache, response cache and semantic cache.

### 5. Token Budgets
A token budget allocates the context window among system instructions, conversation history, retrieved evidence, tool results and output reserve. Budgeting prevents overflow and controls cost. Prioritize by relevance and importance; truncate or summarize low-value content while preserving safety and source metadata. **Probe:** allocate a 32k context across instructions, history, RAG context and response.

### 6. Streaming Responses
Streaming returns partial model output as it is generated rather than waiting for completion. It improves perceived responsiveness but requires handling partial JSON, cancellation, disconnects and moderation of streamed content. For high-risk outputs, consider buffering or validating before display. **Probe:** how do you stream while still enforcing output validation?

### 7. Time to First Token
Time to First Token (TTFT) measures time from request start until the first generated token/event. It captures queueing, routing, prompt processing/prefill and provider/network overhead. Track TTFT separately from total completion latency to identify whether users wait before seeing any progress. **Probe:** which architecture changes can improve TTFT without reducing answer quality?

### 8. Throughput vs Latency
Latency is the time for one request; throughput is work completed per unit time (often requests/sec or tokens/sec). Batching may improve throughput but increase individual waiting time. Design to an SLO and workload distribution rather than maximising one metric in isolation. **Probe:** explain the trade-off between batching efficiency and interactive latency.

### 9. Inference Serving with vLLM
vLLM is an inference-serving engine designed for efficient LLM serving, including memory management and continuous batching. It exposes model endpoints and schedules concurrent requests on accelerator hardware. Choose it when self-hosting compatible models and owning GPU operations is justified; benchmark hardware, model support and operational maturity. **Probe:** compare managed model APIs with a vLLM self-hosted endpoint.

### 10. Continuous Batching
Continuous batching dynamically adds and removes sequences as requests arrive and finish, improving GPU utilisation compared with waiting for a fixed batch to complete. It is important for variable-length generation workloads. Scheduler policy affects fairness, throughput and tail latency. **Probe:** why does continuous batching suit interactive LLM traffic?

### 11. PagedAttention
PagedAttention manages KV-cache memory in blocks/pages rather than requiring each sequence to occupy one contiguous allocation. This reduces fragmentation and supports more concurrent sequences in serving engines that implement it. It improves memory utilisation; it does not remove the fundamental memory cost of long contexts. **Probe:** explain how paged KV memory helps concurrent inference.

### 12. Speculative Decoding
Speculative decoding uses a faster draft model or proposal mechanism to generate candidate tokens that a larger target model verifies. Accepted tokens can reduce sequential decoding steps while preserving target-model output distribution under the algorithm's conditions. Gains depend on draft acceptance rate and workload. **Probe:** when might speculative decoding provide little benefit?

### 13. GPU vs API Cost
Compare total cost of hosted API usage with self-hosted GPU capacity. API cost scales with usage and includes provider operations; self-hosting includes GPU rental/depreciation, idle capacity, engineering, networking, storage, monitoring and redundancy. Break-even depends on token volume, utilisation, model size, latency and operational burden. **Probe:** calculate a break-even model and state assumptions.

### 14. Batch Inference
Batch inference processes many independent inputs offline or asynchronously, often improving utilisation and reducing per-item cost. Use it for embeddings, classification, evaluation runs and document enrichment where immediate responses are unnecessary. Track job status, partial failures, input version and retry semantics. **Probe:** when should document embeddings be generated in batch instead of on demand?

### 15. Async Job Pipelines
An async pipeline separates request acceptance from long-running processing using queues, workers and persisted job state. It supports retries, concurrency controls and backpressure. Design each stage as idempotent and record intermediate outputs so failed stages can resume without repeating all work. **Probe:** design an ingestion pipeline with parse, chunk, embed and index stages.

### 16. Provider Rate Limits
Providers impose limits such as requests/minute, tokens/minute, concurrent requests or model-specific quotas. Implement per-tenant admission control, token-aware scheduling, backoff and queueing. Monitor quota headroom and distinguish provider throttling from application overload. **Probe:** how would you handle 429 responses during a sudden traffic spike?

### 17. Multi-tenant Design
Multi-tenancy serves multiple customers from shared infrastructure while isolating identity, data, cache, quotas and observability. Isolation can be logical (tenant keys/ACLs), schema/database-level or dedicated infrastructure. Choose based on regulatory requirements, threat model, scale and cost. **Probe:** trace tenant identity from API authentication through retrieval, cache and logs.

### 18. RAG vs Fine-tuning
RAG supplies external evidence at request time; fine-tuning adapts model parameters. Choose RAG for changing/private/citable facts and fine-tuning for stable task behaviour, format or style. Fine-tuning does not guarantee factual memory, and RAG does not automatically improve reasoning. **Probe:** choose an approach for frequently changing HR policy documents and a consistent output classification style.

### 19. Context Window Management
Context management controls what information enters a request and how it is ordered, compressed and removed. Use recency/relevance selection, summaries, retrieval and explicit state. A larger context can increase prefill cost and distract the model; more tokens are not always better. **Probe:** design a memory policy for a 100-turn conversation.

### 20. Cost Optimization
Cost optimization measures and reduces total workload cost while preserving quality and SLOs. Levers include model routing, prompt compression, caching, batching, shorter outputs, retrieval precision, quantization, capacity planning and eliminating redundant calls. Track cost per successful task, not just cost per token. **Probe:** reduce spend by 30% without degrading answer quality—what data do you collect first?

## Workload-to-platform decision
- Low/variable volume, fast delivery: managed API is often simplest.
- Existing enterprise cloud governance and provider choice: use a managed model catalogue/platform with private networking and identity integration where available.
- High sustained utilisation, specialised hardware/model control or strict hosting needs: evaluate self-hosted inference such as vLLM on GPU infrastructure.
- Bursty long-running tasks: queue and batch rather than holding interactive requests open.
- Never choose Kubernetes or GPUs solely because the workload uses AI; choose from measured scaling, isolation, hardware and operational needs.

## Interview drill
Design an AI assistant for 10,000 employees with bursty demand, RAG, streaming, regional data constraints and a monthly cost ceiling. Defend model routing, caching, tenant isolation, autoscaling and SLO choices.
