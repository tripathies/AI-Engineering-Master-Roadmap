# 02 — Backend Engineering

## Outcome
Build the service layer around AI systems: identity, APIs, persistence, streaming, queues, validation, resilience and operational visibility.

## Reference request architecture

```mermaid
flowchart TD
 U[Web / mobile client] --> GW[API gateway / load balancer]
 GW --> AUTH[Authentication + authorization]
 AUTH --> API[Application API]
 API --> DB[(SQL / NoSQL)]
 API --> CACHE[(Redis)]
 API --> Q[Message queue]
 Q --> W[Background workers]
 W --> OBJ[(Object storage)]
 API --> OBS[Logs / metrics / traces]
 W --> OBS
```

## The 20 concepts

### 1. REST APIs
REST is an architectural style for resource-oriented services using HTTP semantics. A client calls resource endpoints such as `/documents` or `/conversations`; the server validates identity and payload, executes application logic and returns a representation. Use clear resource names, consistent status codes, versioning, pagination and idempotent semantics. In an AI application, endpoints commonly create jobs, submit prompts, fetch conversation state or retrieve evaluation results. **Probe:** design endpoints for document upload and asynchronous ingestion.

### 2. HTTP and Status Codes
HTTP defines request/response semantics, methods, headers, status codes and caching behaviour. 2xx indicates success, 3xx redirection, 4xx client-side problems and 5xx server-side failures. Distinguish 400 invalid request, 401 unauthenticated, 403 unauthorized, 404 missing, 409 conflict, 422 semantic validation, 429 throttled and 5xx service failure. Correct codes enable clients, gateways and monitoring to respond consistently. **Probe:** when should an API return 401 versus 403 or 429?

### 3. Async and Await
Async programming allows a process to suspend while waiting for I/O and let the event loop run other tasks. `await` yields control while a coroutine waits for network, database or file operations. It improves concurrency for I/O-bound workloads, not CPU-heavy work by itself. Avoid blocking calls inside async handlers; use thread/process pools or external workers for blocking and CPU-intensive tasks. **Probe:** why does async not automatically make CPU-bound inference faster?

### 4. Streaming with SSE
Server-Sent Events (SSE) provide one-way server-to-client streaming over HTTP. The server emits events as text tokens, progress updates or status messages become available; the client reconnects using event IDs where supported. SSE is suitable for token streaming when the client does not need to send continuous messages over the same connection. Implement heartbeats, disconnect cancellation and proxy buffering configuration. **Probe:** why choose SSE over polling for an LLM response?

### 5. WebSockets
WebSockets establish a persistent, bidirectional connection after an HTTP handshake. Both client and server can send messages over one connection, useful for collaborative sessions, live voice interaction or interactive agent status. They require connection lifecycle management, authentication, heartbeat, backpressure, reconnect strategy and horizontal fan-out (often via pub/sub). **Probe:** compare WebSockets, SSE and ordinary request/response.

### 6. Authentication with JWT
A JSON Web Token is a signed token carrying claims such as subject, issuer, audience and expiry. A backend verifies signature and claims before trusting it; JWTs are commonly used for stateless access-token validation. Validate issuer, audience, expiry and allowed algorithms; use short lifetimes and secure refresh-token handling. A valid token proves identity/claims, not permission to access every resource. **Probe:** why is decoding a JWT not the same as verifying it?

### 7. OAuth 2.0
OAuth 2.0 is an authorization framework for delegated access. Common flows include Authorization Code with PKCE for user-facing apps and Client Credentials for service-to-service access. Access tokens are scoped and time-limited; OpenID Connect adds an identity layer. Enterprises use OAuth to connect applications to identity providers and APIs without sharing user passwords. **Probe:** explain authorization code + PKCE and when client credentials is appropriate.

### 8. SQL vs NoSQL
Relational databases model structured data with tables, constraints, joins and transactions; NoSQL includes document, key-value, wide-column and graph stores optimised for different access patterns. Choose based on consistency, query patterns, schema evolution, relationships, scale and operational capability—not fashion. An AI platform may use SQL for users/jobs/metadata, object storage for files and a vector index for embeddings. **Probe:** why might a system use multiple storage technologies?

### 9. Database Indexing
An index is an auxiliary data structure that speeds up reads by helping the database locate rows without scanning the full table. B-tree indexes support many equality/range/order queries; specialised indexes support text, spatial or vector search. Indexes consume storage and slow writes, so build them around real query plans and cardinality. **Probe:** why can adding many indexes degrade ingestion performance?

### 10. Transactions and ACID
A transaction groups operations into an all-or-nothing unit. ACID means atomicity, consistency, isolation and durability. Use transactions when related records must remain consistent—for example, creating a job and its audit event. Long-running AI calls should not usually hold a database transaction open; persist state transitions and use an outbox or saga pattern for cross-service workflows. **Probe:** how do you maintain consistency when a database update and queue publish must both happen?

### 11. Caching with Redis
Redis is an in-memory data store used for low-latency cache, counters, sessions, rate-limit state, queues and ephemeral coordination. Define cache keys, TTL, invalidation, eviction and stampede protection. Cache only data whose freshness and tenant boundaries are understood. For AI systems, cache deterministic metadata or validated results; semantic response caching needs similarity and authorization safeguards. **Probe:** explain cache-aside and a cache stampede.

### 12. Message Queues
A message queue decouples producers from consumers and buffers work when demand and processing capacity differ. Producers publish messages; workers consume and acknowledge them. Design for at-least-once delivery, duplicate messages, poison messages, retries, dead-letter queues and ordering requirements. Use queues for document ingestion, batch evaluations, audio processing and long-running agent tasks. **Probe:** why must a queue consumer be idempotent?

### 13. Background Jobs
A background job executes work outside the immediate user request, usually with persisted state and progress. The API returns a job ID; workers process the task and update status/results. Use this for large file parsing, embedding generation, report creation or long model workflows. Include timeout, cancellation, retry, concurrency limit and observability. **Probe:** design a job lifecycle from queued to succeeded/failed/cancelled.

### 14. Rate Limiting
Rate limiting constrains requests by user, tenant, IP, API key or resource to protect fairness and capacity. Algorithms include fixed window, sliding window, token bucket and leaky bucket. Return 429 with retry guidance and apply separate limits to expensive model calls, uploads and normal reads. **Probe:** how would you prevent one tenant exhausting the shared LLM quota?

### 15. Idempotency Keys
An idempotency key identifies a logical operation so retries do not create duplicate effects. The server stores the key, request fingerprint and outcome for a defined retention period. Use it for payments, job creation, tool actions and other operations where client retries may occur after timeouts. Reject reuse of a key with a different payload. **Probe:** what happens if the server completes a request but the response is lost?

### 16. Retries with Backoff
Retries recover from transient errors such as network resets, 429s and selected 5xx responses. Exponential backoff increases delay after each failure; jitter prevents clients retrying in lockstep. Retry only safe/idempotent operations, honour Retry-After, cap attempts and use circuit breakers to avoid amplifying outages. **Probe:** why can aggressive retries cause a cascading failure?

### 17. File Uploads to S3
Object-storage uploads commonly use pre-signed URLs so clients upload directly without routing large payloads through the application server. The backend authorizes the upload, constrains object key/type/size, issues a short-lived URL and validates the completed object. Trigger asynchronous scanning, parsing and indexing only after validation. **Probe:** how do you prevent an uploaded document from becoming a malware or data-exfiltration path?

### 18. Pagination
Pagination splits large result sets into manageable pages. Offset pagination is simple but can become slow and unstable as data changes; cursor/keyset pagination uses a stable ordering key and scales better for large feeds. Define deterministic sort order, page-size limits and tenant filters. **Probe:** why is cursor pagination often better for frequently changing data?

### 19. Input Validation with Pydantic
Pydantic validates and parses Python data against declared types and constraints, producing typed objects or structured validation errors. Validate at trust boundaries: request bodies, tool inputs, configuration and model-generated structured output. Validation does not replace authorization or business-rule checks. **Probe:** distinguish type validation, semantic validation and authorization.

### 20. Logging and Monitoring
Logs record discrete events; metrics aggregate measurable behaviour; traces connect work across services. Add correlation/request IDs, tenant-safe identifiers and model/provider metadata while redacting secrets and PII. Monitor error rate, latency percentiles, queue depth, token use and downstream failures. **Probe:** how would you trace one user request through API, retrieval, model provider and worker?

## Enterprise design choices
Use synchronous APIs for quick bounded work; return a job ID and queue work that may exceed request timeouts. Stream when partial output improves user experience. Use SQL for transactional records, object storage for large files, Redis for ephemeral low-latency state, and queues for decoupled work. Add identity, tenant isolation, quotas and audit events at service boundaries.

## Failure scenarios to rehearse
Duplicate queue delivery; partial upload; expired JWT; stale cache; database connection pool exhaustion; unbounded WebSocket connections; worker crash after side effect; retry storm; missing correlation ID; and a tenant filter omitted from a query.
