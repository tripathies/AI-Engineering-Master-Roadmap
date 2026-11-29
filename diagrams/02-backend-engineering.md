# 02 — Backend Engineering Diagrams

## A. Request lifecycle

```mermaid
sequenceDiagram
 participant C as Client
 participant G as API Gateway
 participant A as Auth / Policy
 participant API as Backend API
 participant DB as Database
 participant M as Model / downstream service
 C->>G: HTTPS request + access token
 G->>A: Verify identity / limits
 A-->>G: Identity + authorization context
 G->>API: Validated request
 API->>DB: Read/write application state
 DB-->>API: Record / status
 API->>M: Call downstream service
 M-->>API: Result / stream
 API-->>C: Response or SSE events
```

## B. Synchronous vs asynchronous work

```mermaid
flowchart TD
 U[Client request] --> API[Backend API]
 API --> Q{Will work finish within interactive request budget?}
 Q -->|Yes| SYNC[Process synchronously]
 SYNC --> RES[Return response / stream]
 Q -->|No| JOB[Create job record]
 JOB --> QUEUE[Publish queue message]
 QUEUE --> WORKER[Worker consumes job]
 WORKER --> DEP[Parse / embed / evaluate / generate]
 DEP --> STORE[Persist result + state]
 STORE --> EVT[Notify / expose job status]
 EVT --> CLIENT[Client fetches result]
```

## C. Resilient queue consumer

```mermaid
flowchart TD
 MSG[Message received] --> VALID[Validate schema + idempotency key]
 VALID --> DONE{Already processed?}
 DONE -->|Yes| ACK[Acknowledge duplicate]
 DONE -->|No| RUN[Execute bounded operation]
 RUN --> OK{Success?}
 OK -->|Yes| SAVE[Persist outcome]
 SAVE --> ACK
 OK -->|Transient failure| RETRY[Retry with exponential backoff + jitter]
 RETRY --> LIMIT{Retry limit reached?}
 LIMIT -->|No| RUN
 LIMIT -->|Yes| DLQ[Dead-letter queue + alert]
 OK -->|Permanent failure| DLQ
```

## D. AuthN, AuthZ and data boundary

```mermaid
flowchart LR
 U[User / workload] --> IDP[Identity provider]
 IDP --> TOKEN[Signed token / claims]
 TOKEN --> API[API validates issuer, audience, expiry]
 API --> AUTHZ[Authorization: role + tenant + resource]
 AUTHZ --> DATA[(Permitted data)]
 AUTHZ --> TOOLS[Permitted tools]
 AUTHZ --> DENY[Reject unauthorized request]
```

Authentication establishes identity; authorization decides what that identity may do.
