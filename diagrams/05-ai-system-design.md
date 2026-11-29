# 05 — AI System Design Diagrams

## A. AI gateway

```mermaid
flowchart TD
 APP1[Chat application] --> GW[Single AI gateway]
 APP2[Agent service] --> GW
 APP3[RAG service] --> GW
 GW --> AUTH[Auth, tenant, policy]
 AUTH --> QUOTA[Rate limits + token budgets]
 QUOTA --> CACHE{Safe cache hit?}
 CACHE -->|Yes| RESP[Normalized response]
 CACHE -->|No| ROUTER[Model router]
 ROUTER -->|Simple| SMALL[Small / fast model]
 ROUTER -->|Complex| LARGE[Large / reasoning model]
 ROUTER -->|Custom / private| SELF[Self-hosted endpoint]
 SMALL --> NORM[Normalize + validate]
 LARGE --> NORM
 SELF --> NORM
 NORM --> OBS[Trace, latency, tokens, cost]
 OBS --> RESP
```

## B. Failure fallback sequence

```mermaid
flowchart TD
 REQ[Request] --> PRIMARY[Primary model]
 PRIMARY --> OK{Successful and valid?}
 OK -->|Yes| OUT[Return response]
 OK -->|No| CLASSIFY[Classify error: timeout / 429 / 5xx / invalid output]
 CLASSIFY --> RETRY{Retry safe and budget available?}
 RETRY -->|Yes| BACKOFF[Backoff + jitter]
 BACKOFF --> PRIMARY
 RETRY -->|No| FALLBACK[Eligible fallback model]
 FALLBACK --> FOK{Fallback valid?}
 FOK -->|Yes| OUT
 FOK -->|No| SAFE[Graceful error / queue / human escalation]
```

## C. Cache types

```mermaid
flowchart TD
 Q[Incoming request] --> EXACT{Exact response cache match?}
 EXACT -->|Yes| R1[Return cached response]
 EXACT -->|No| SEM{Semantic similarity match and same security scope?}
 SEM -->|Yes| R2[Return validated semantic cache]
 SEM -->|No| PREFIX{Provider / engine prefix cache available?}
 PREFIX -->|Yes| P[Reuse prefix computation]
 PREFIX -->|No| FULL[Full prompt prefill]
 P --> INF[Generate response]
 FULL --> INF
 INF --> STORE[Store eligible result / metadata]
```

## D. Latency and capacity

```mermaid
flowchart LR
 IN[Requests] --> LB[Load balancer]
 LB --> Q[Admission queue]
 Q --> SCHED[Inference scheduler]
 SCHED --> GPU[GPU workers / continuous batching]
 GPU --> OUT[Streaming outputs]
 SCHED --> MET[Queue wait, TTFT, tokens/sec, P95, GPU memory]
```
