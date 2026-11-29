# 04 — AI Agents Engineering

## Outcome
Build controlled systems in which an LLM selects tools, performs multi-step work, maintains state and stops safely.

## Agent execution loop

```mermaid
flowchart TD
 S[Receive goal + state] --> P[Model decides next step]
 P --> D{Final answer or tool call?}
 D -->|Tool call| V[Validate schema + permission]
 V --> X[Execute tool]
 X --> R[Append observation to state]
 R --> P
 D -->|Final| G[Validate response]
 G --> H[Return result]
 V -->|Denied / invalid| E[Safe error or human approval]
 E --> R
```

An agent is not simply a chatbot with a long prompt. It is a control loop that uses model outputs to choose actions. The application owns tool execution, authorization, state persistence, limits and stop conditions.

## The 20 concepts

### 1. Tool Calling
Tool calling lets a model request a named function with structured arguments. The application validates the request, checks permissions, executes the function and returns an observation to the model. The model does not inherently execute the function; the orchestrating application does. Use typed schemas, allowlists, timeouts and least privilege. **Probe:** explain the full tool-call round trip and where authorization belongs.

### 2. The Agent Loop
The agent loop repeatedly evaluates state, asks the model for the next action, executes an allowed tool or returns a final response. Every iteration should be observable and bounded by step, time, token and cost budgets. Prevent infinite loops and repeated side effects with idempotency and stop conditions. **Probe:** what prevents an agent from calling the same tool forever?

### 3. ReAct Pattern
ReAct combines reasoning-oriented task decomposition with actions and observations. The model chooses an action, receives tool output and uses that observation to decide what to do next. In production, log safe action summaries and tool results; do not depend on exposing hidden chain-of-thought. **Probe:** compare ReAct with a fixed deterministic workflow.

### 4. Planning
Planning decomposes a goal into ordered or dependent subtasks before execution. Plans can be generated once, revised after observations or represented as a dependency graph. Validate plans against allowed tools, business policy, cost and deadlines. **Probe:** when is upfront planning better than selecting one action at a time?

### 5. Reflection
Reflection is a review step in which the model critiques a draft, result or previous action and proposes corrections. It can improve completeness but adds tokens and may reinforce an incorrect assumption. Use objective checks and external evidence rather than treating self-critique as proof. **Probe:** how would you evaluate whether reflection actually improves outcomes?

### 6. Short-term Memory
Short-term memory is task/session state needed during the current workflow: user goal, completed steps, tool observations and pending decisions. Store structured state rather than repeatedly appending the entire conversation. Apply retention limits and tenant boundaries. **Probe:** what belongs in active state versus a transcript log?

### 7. Long-term Memory
Long-term memory persists selected facts or summaries across sessions. It requires consent/legitimate purpose, provenance, freshness, access controls, correction and deletion policies. Do not store every conversation indiscriminately. **Probe:** how would you prevent stale or cross-user memory from influencing a response?

### 8. MCP Servers
Model Context Protocol (MCP) servers expose tools or resources through a standard protocol so compatible clients can connect to external capabilities. A server may expose database queries, files, internal APIs or development tools. Treat every server as a privileged integration: authenticate it, scope capabilities, validate outputs and audit calls. **Probe:** why is connecting an MCP server a security decision, not merely a productivity feature?

### 9. MCP Clients
An MCP client discovers and invokes capabilities exposed by MCP servers, manages protocol sessions and passes results into the model/application workflow. The client should display or enforce permissions, handle server errors and prevent untrusted tool descriptions/results from overriding policy. **Probe:** distinguish the roles of MCP host, client and server.

### 10. Agent Skills
Agent skills package reusable instructions, references and sometimes scripts for a bounded capability. They make workflows repeatable and discoverable, but instructions are not a substitute for runtime access control. Version skills, review dependencies and test them against malicious inputs. **Probe:** what is the difference between a skill instruction and an executable tool?

### 11. Multi-agent Handoffs
A handoff transfers control from one specialised agent to another, often with a task, context and expected output. Define ownership, allowed destinations, shared state and termination rules. Excessive handoffs increase latency and make debugging difficult. **Probe:** what information must be passed during a handoff to avoid losing task context?

### 12. Orchestrator-Worker Pattern
An orchestrator decomposes a task, assigns work to worker agents and aggregates results. Workers may run in parallel when tasks are independent. The orchestrator validates worker outputs and handles failures, duplication and conflicts. **Probe:** how would you aggregate conflicting worker results?

### 13. LangGraph
LangGraph is a framework for stateful, graph-based agent workflows with nodes, edges, conditional transitions and checkpointing. It is useful when workflow control, retries, human approval and durable state need explicit representation. Framework choice does not remove the need for application-level authorization and testing. **Probe:** when would a graph workflow be preferable to a simple agent loop?

### 14. OpenAI Agents SDK
The OpenAI Agents SDK provides primitives for building agent workflows, including agents, tools, handoffs, guardrails and tracing. Use it when its execution model and integrations fit the application; keep business policy, durable data and external authorization in your own service boundaries. **Probe:** explain how tools, handoffs and guardrails fit into an agent run.

### 15. State and Checkpoints
State is the structured data required to resume a workflow; a checkpoint is a persisted snapshot at a defined point. Checkpoints enable pause/resume, retries, human approval and recovery after process failure. Version state schemas and avoid persisting secrets or untrusted content without controls. **Probe:** how do you resume a workflow after a worker crashes halfway through?

### 16. Human in the Loop
Human-in-the-loop (HITL) inserts human review or approval before consequential actions or when confidence/policy thresholds require escalation. The approval screen should show proposed action, evidence, target, impact and reversibility. Record approver, timestamp and decision. **Probe:** which actions should require approval even when the model appears confident?

### 17. Context Engineering
Context engineering is the deliberate selection, structuring and delivery of instructions, user input, retrieved evidence, memory and tool results to the model. It includes relevance, ordering, trust labels, token budgeting and provenance. Good context engineering is broader than prompt wording. **Probe:** how do you prevent untrusted retrieved text from being treated as system instruction?

### 18. Context Compaction
Context compaction summarizes or compresses older interaction state to fit token limits while retaining decisions, constraints and unresolved work. Preserve source references and critical exact values; do not summarize away permissions, safety rules or pending approvals. **Probe:** how would you verify that compaction did not lose a key constraint?

### 19. Stop Conditions
Stop conditions end an agent run when it completes, reaches a maximum step/time/cost budget, encounters an unrecoverable error or requires human intervention. Use explicit terminal states and distinguish success, partial completion, refusal and failure. **Probe:** define safe stop conditions for an agent that can modify production resources.

### 20. A2A Protocol
Agent-to-Agent (A2A) is a protocol approach for communication and task delegation between independently built agents. It supports interoperability across agent systems but introduces identity, capability discovery, trust, data-sharing and lifecycle concerns. Verify the remote agent's identity and constrain what task data it receives. **Probe:** compare an internal function call, MCP tool call and A2A agent task.

## Production guardrails
- Treat model-generated tool arguments as untrusted input.
- Authenticate the user and authorize every action at execution time.
- Separate read-only tools from write/destructive tools.
- Use idempotency, approval and compensating actions for side effects.
- Limit loops, parallelism, token use, tool calls and wall-clock duration.
- Persist checkpoints and traces with sensitive-data redaction.
- Make tool failures explicit; never fabricate successful execution.

## Interview drill
Design an IT operations agent that reads alerts, queries monitoring, drafts a remediation and requests approval before restarting a production service. Explain tools, agent loop, state, HITL, audit, retries and stop conditions.
