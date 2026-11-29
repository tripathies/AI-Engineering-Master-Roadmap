# 08 — AI Security and Governance Diagrams

## A. Trust boundaries

```mermaid
flowchart TD
 USER[User input: untrusted] --> EDGE[API edge: auth, rate limit, validation]
 DOC[Retrieved docs: untrusted content] --> CTX[Context builder with provenance labels]
 EDGE --> POLICY[Policy + authorization enforcement]
 CTX --> POLICY
 MCP[External MCP / tools: external trust boundary] <--> POLICY
 POLICY --> MODEL[LLM: probabilistic component]
 MODEL --> OUT[Output validation + moderation]
 OUT --> ACT{Requested side effect?}
 ACT -->|No| RESP[Return safe response]
 ACT -->|Yes| AUTHZ[Recheck authorization and resource scope]
 AUTHZ --> APPROVE[Human approval if policy requires]
 APPROVE --> EXEC[Action executor]
 EXEC --> AUDIT[Audit event + trace]
```

## B. Permission-aware RAG

```mermaid
sequenceDiagram
 participant U as User
 participant ID as Identity service
 participant R as Retrieval service
 participant V as Vector / keyword index
 participant L as LLM
 U->>ID: Authenticated request
 ID-->>R: User, tenant, groups and claims
 R->>V: Search with mandatory ACL / tenant filters
 V-->>R: Only permitted candidate chunks
 R->>R: Re-check policy and source status
 R->>L: Approved context + source metadata
 L-->>U: Grounded answer with citations
```

## C. Agent tool authorization

```mermaid
flowchart TD
 M[Model proposes tool + arguments] --> S[Schema validation]
 S --> ID[Resolve user and workload identity]
 ID --> P[Policy engine: action + resource + scope]
 P --> R{Allowed?}
 R -->|No| DENY[Reject and audit]
 R -->|Yes| H{High-impact / irreversible?}
 H -->|Yes| HUMAN[Human approval bound to exact payload]
 HUMAN --> CHECK[Revalidate authorization and approval]
 CHECK --> RUN[Execute under least-privilege identity]
 H -->|No| RUN
 RUN --> AUDIT[Result, actor, target, approval and trace audit]
```

## D. Red-team coverage

```mermaid
flowchart LR
 A[Prompt injection] --> T[Controlled adversarial test suite]
 B[Indirect injection] --> T
 C[Data exfiltration] --> T
 D[Cross-tenant access] --> T
 E[Unsafe tool execution] --> T
 F[MCP / supply-chain compromise] --> T
 G[Resource exhaustion] --> T
 T --> FIND[Findings + severity + evidence]
 FIND --> FIX[Mitigation]
 FIX --> RETEST[Retest + regression gate]
```
