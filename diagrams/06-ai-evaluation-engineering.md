# 06 — AI Evaluation Engineering Diagrams

## A. Evaluation lifecycle

```mermaid
flowchart TD
 DATA[Golden dataset + synthetic cases] --> RUN[Execute versioned system]
 RUN --> TRACE[Capture request, retrieval, model and tool traces]
 TRACE --> DET[Deterministic checks]
 TRACE --> LLMJ[LLM-as-a-Judge]
 TRACE --> HUMAN[Human sample review]
 DET --> SCORE[Aggregate by slice and metric]
 LLMJ --> SCORE
 HUMAN --> SCORE
 SCORE --> GATE{Quality, safety, latency and cost gates pass?}
 GATE -->|Yes| RELEASE[Eligible for release]
 GATE -->|No| TRIAGE[Error analysis]
 TRIAGE --> FIX[Change prompt / retrieval / model / tool]
 FIX --> DATA
 RELEASE --> PROD[Production telemetry + user feedback]
 PROD --> DATA
```

## B. RAG metrics map

```mermaid
flowchart LR
 RET[Retrieved passages] --> RP[Retrieval precision]
 RET --> RR[Recall@K]
 RET --> MRR[MRR / nDCG]
 CTX[Retrieved context] --> CP[Context precision / recall]
 ANS[Generated answer] --> F[Faithfulness]
 ANS --> AR[Answer relevance]
 ANS --> C[Correctness / citation support]
```

## C. Agent trajectory evaluation

```mermaid
sequenceDiagram
 participant A as Agent
 participant T as Tool
 participant E as Evaluator
 A->>T: Tool call 1
 T-->>A: Observation 1
 A->>T: Tool call 2
 T-->>A: Observation 2
 A->>A: State transition / plan revision
 A->>E: Final result + trace
 E->>E: Check action choice, arguments, order, permissions, stop condition
 E-->>A: Trajectory score / failure labels
```

## D. Experiment and uplift

```mermaid
flowchart TD
 H[Hypothesis: change improves outcome] --> D[Define primary metric + guardrails]
 D --> DS[Pre-register dataset / sample / stop rule]
 DS --> SPLIT[Randomly assign control and treatment]
 SPLIT --> C[Control: current system]
 SPLIT --> T[Treatment: changed system]
 C --> COMP[Compare outcome, confidence interval and segments]
 T --> COMP
 COMP --> GUARD{Quality, safety, cost guardrails pass?}
 GUARD -->|Yes| DEC[Adopt if evidence supports uplift]
 GUARD -->|No| STOP[Reject / iterate]
```

**Terminology:** in this repository, uplift is an evaluation extension. In causal uplift modelling, it estimates treatment effect for units/groups; a simple before/after metric difference is not by itself causal uplift.
