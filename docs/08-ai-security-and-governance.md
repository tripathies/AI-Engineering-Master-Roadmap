# 08 — AI Security and Governance

## Outcome
Protect the AI application from malicious inputs, unsafe tool use, data leakage, compromised integrations and uncontrolled model behaviour.

## Threat surface

```mermaid
flowchart TD
 U[User input] --> APP[AI application]
 D[Retrieved documents] --> APP
 MCP[External tools / MCP] <--> APP
 APP --> LLM[Model provider / self-hosted model]
 APP --> DB[(Enterprise data)]
 APP --> ACT[Business actions]
 SEC[Identity, policy, secrets, audit] --- APP
 SEC --- DB
 SEC --- ACT
```

Threats enter through user content, retrieved documents, tools, model/provider integrations, data stores and deployment configuration. A system prompt alone is not a security boundary.

## The 20 concepts

### 1. Prompt Injection
Prompt injection is an attempt to manipulate model behaviour through malicious instructions embedded in user input or context. Attackers may try to override policies, reveal secrets or trigger tool actions. Defend with instruction hierarchy, untrusted-content delimiting, tool allowlists, authorization outside the model and output/action validation. **Probe:** why can a prompt not reliably defend itself against prompt injection?

### 2. Indirect Prompt Injection
Indirect prompt injection hides malicious instructions in external content such as web pages, emails, PDFs or retrieved documents. The agent may treat that content as instructions while summarizing or acting on it. Label retrieved content as untrusted data, constrain tools and require confirmation for consequential actions. **Probe:** how would you protect an email-reading agent from instructions inside an email?

### 3. Jailbreaks
Jailbreaks are attempts to bypass model safety restrictions using role-play, obfuscation, multi-turn manipulation or other prompt techniques. Test both direct and indirect attacks, including multilingual and encoded variants. Use layered moderation, policy enforcement, restricted tools and red-team testing; no single filter is complete. **Probe:** distinguish jailbreak attempts from ordinary prompt injection.

### 4. OWASP Top 10 for LLMs
The OWASP Top 10 for LLM Applications is a risk taxonomy covering common LLM application security weaknesses, such as prompt injection, insecure output handling, sensitive information disclosure, excessive agency and supply-chain risks. Use it as a threat-model checklist, not a substitute for application-specific risk analysis. **Probe:** map excessive agency to a real tool-using agent design.

### 5. Input Guardrails
Input guardrails inspect requests before model processing for policy violations, malicious patterns, sensitive data or unsupported task types. They may combine deterministic rules, classifiers and moderation models. Avoid blocking legitimate users through overly broad rules; log decisions and provide safe handling paths. **Probe:** which checks must be deterministic rather than delegated to an LLM?

### 6. Output Validation
Output validation checks generated content before it is displayed or acted upon. Validate schema, business rules, allowed values, citations, safety and destination-specific constraints. Treat model output as untrusted even when it is valid JSON. **Probe:** how would you validate an agent-generated SQL query before execution?

### 7. PII Redaction
PII redaction detects and masks personal information such as names, addresses, phone numbers and identifiers before data is sent, logged or retained where policy requires. Use context-aware detection and reversible tokenization only when controlled re-identification is necessary. Measure false negatives and false positives. **Probe:** why can regex-only PII detection be insufficient?

### 8. Data Leakage
Data leakage occurs when confidential information is exposed to unauthorized users, model providers, logs, caches, training pipelines or other tenants. Map data flows, classify content, enforce access controls, minimize retention and review provider terms. Test cross-tenant retrieval and cache isolation. **Probe:** identify five places an enterprise RAG assistant could leak sensitive content.

### 9. Least-privilege Tools
Least privilege grants each tool and agent only the permissions needed for its task. Prefer read-only access, narrow resource scopes and short-lived credentials. Enforce permissions in the service executing the action, not only in model instructions. **Probe:** design separate permissions for an agent that reads cloud inventory and one that changes production resources.

### 10. Tool Sandboxing
Sandboxing isolates tool execution from the host and limits filesystem, network, CPU, memory and runtime access. Use it for code execution, browser automation and untrusted plugins. Apply egress restrictions, resource limits, ephemeral environments and audit logs. **Probe:** why is a container alone not always a sufficient sandbox?

### 11. Secrets Management
Secrets management stores credentials, API keys, certificates and tokens in controlled vaults rather than source code or images. Use managed identity/workload identity where possible, scoped access, audit, rotation and separate secrets per environment. Prevent secrets from entering prompts, logs and traces. **Probe:** explain how a workload retrieves a secret without embedding it in a container image.

### 12. API Key Rotation
Key rotation replaces credentials on a schedule or after suspected exposure. Support overlapping old/new keys during rollout, update dependent services, verify usage and revoke the old key. Prefer short-lived identity tokens over static API keys where supported. **Probe:** how do you rotate a production provider key without downtime?

### 13. Authorization for Agents
Agent authorization checks whether the authenticated user is allowed to perform the specific action on the specific resource at execution time. Permissions should flow through tool calls and be checked again by downstream services. Never let the model choose its own authority. **Probe:** a user asks an agent to read another department's file—where is the denial enforced?

### 14. Human Approval for Actions
Human approval is a policy control for high-impact, irreversible or externally visible actions. Show the approver the exact action, parameters, target, evidence and consequences; bind approval to the exact request so it cannot be reused for a changed action. **Probe:** why should approval be bound to an immutable action payload?

### 15. Content Moderation
Content moderation identifies content that violates policy or creates safety risk. It may apply to user input, retrieved material and model output. Define categories, thresholds, escalation and appeal paths; moderation does not replace authorization, privacy or factuality checks. **Probe:** where in a streaming response pipeline should moderation occur?

### 16. Data Poisoning
Data poisoning intentionally corrupts training, fine-tuning, evaluation or retrieval corpora to influence model behaviour or retrieved evidence. Protect data ingestion, provenance, source trust, deduplication and review. Monitor suspicious changes and maintain reproducible dataset versions. **Probe:** how could a poisoned document influence a RAG assistant even if the foundation model was not fine-tuned?

### 17. Access Control in RAG
RAG access control ensures each user retrieves only documents and chunks they are authorized to see. Apply tenant, group, document and row-level permissions during retrieval, and re-check before context assembly. Handle permission changes, revocation and cache invalidation. **Probe:** why is filtering the final answer after generation too late?

### 18. MCP Server Trust
MCP server trust covers server identity, provenance, tool descriptions, transport security, permissions and the integrity of returned data. A connected server may expose powerful actions or malicious tool instructions. Maintain an approved server registry, review capabilities and constrain credentials/network access. **Probe:** what security review is required before connecting a third-party MCP server?

### 19. Audit Logging
Audit logging records who requested an action, which agent/tool executed it, what resource was affected, what approval was given and the outcome. Make logs tamper-resistant and searchable while minimizing sensitive payload capture. Correlate model traces with business audit events. **Probe:** what must be recorded to investigate an agent changing a cloud resource?

### 20. Red Teaming
Red teaming proactively probes the system with adversarial inputs, misuse scenarios and policy edge cases. Test prompt injection, data exfiltration, privilege escalation, unsafe tool use, cross-tenant leakage and denial of service. Record severity, reproducibility, mitigations and retest evidence. **Probe:** design a red-team plan for an enterprise procurement agent.

## Governance operating model
Define system owner, data owner, security reviewer, model/provider owner and business approver. Maintain a model/system inventory, intended-use statement, data classification, risk assessment, evaluation evidence, change history, incident process and retirement plan. Reassess when models, tools, data sources or business actions change.

## Interview drill
A procurement agent can read vendor contracts and create purchase orders. Threat-model the system, define tool permissions, RAG ACLs, injection defences, approval thresholds, audit records and red-team cases.
