# 04 — AI Agents Engineering Diagrams

## A. Agent tool-call loop

```mermaid
stateDiagram-v2
 [*] --> ReceiveGoal
 ReceiveGoal --> PlanOrChooseAction
 PlanOrChooseAction --> ValidateAction
 ValidateAction --> ExecuteTool: allowed + valid
 ValidateAction --> Approval: approval required
 ValidateAction --> Recover: invalid / denied
 Approval --> ExecuteTool: approved
 Approval --> Recover: rejected / expired
 ExecuteTool --> AppendObservation
 AppendObservation --> CheckCompletion
 CheckCompletion --> PlanOrChooseAction: continue within budget
 CheckCompletion --> FinalValidation: complete
 Recover --> CheckCompletion
 FinalValidation --> [*]
```

## B. Orchestrator-worker pattern

```mermaid
flowchart TD
 USER[User goal] --> ORCH[Supervisor / orchestrator]
 ORCH --> PLAN[Create tasks + dependencies]
 PLAN --> W1[Research worker]
 PLAN --> W2[Data / analysis worker]
 PLAN --> W3[Verification worker]
 W1 --> AGG[Collect structured results]
 W2 --> AGG
 W3 --> AGG
 AGG --> CHECK{Evidence and consistency sufficient?}
 CHECK -->|No| ORCH
 CHECK -->|Yes| FINAL[Final response / action proposal]
 FINAL --> HUMAN[Human approval for consequential action]
```

## C. MCP interaction

```mermaid
sequenceDiagram
 participant Host as AI host application
 participant Client as MCP client
 participant Server as MCP server
 participant Tool as Enterprise system
 Host->>Client: Request available capability
 Client->>Server: Initialize / discover tools
 Server-->>Client: Tool schemas + capabilities
 Host->>Client: Invoke selected tool with arguments
 Client->>Server: Call tool
 Server->>Tool: Authenticated API request
 Tool-->>Server: Result
 Server-->>Client: Structured result
 Client-->>Host: Untrusted tool observation
```

## D. Safe action boundary

```mermaid
flowchart TD
 MODEL[Model proposes action] --> SCHEMA[Validate tool name + argument schema]
 SCHEMA --> AUTH[Authorize user, agent and resource]
 AUTH --> RISK{Impact / reversibility}
 RISK -->|Low risk, read-only| RUN[Execute with scoped identity]
 RISK -->|High impact| HUMAN[Show exact action for human approval]
 HUMAN --> RECHECK[Revalidate authorization and parameters]
 RECHECK --> RUN
 RUN --> AUDIT[Record result + trace + audit event]
 SCHEMA --> DENY[Reject]
 AUTH --> DENY
 HUMAN -->|Rejected / expired| DENY
```
