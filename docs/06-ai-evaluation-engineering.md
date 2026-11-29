# 06 — AI Evaluation Engineering

## Outcome
Prove whether an AI system is useful, correct, safe, fast and economically viable—before release and continuously after release.

## Evaluation stack

```mermaid
flowchart TD
 D[Golden dataset + synthetic cases] --> R[Run model / RAG / agent]
 R --> T[Traces + outputs + tool events]
 T --> M[Deterministic metrics]
 T --> J[LLM-as-a-Judge]
 T --> H[Human review]
 M --> G[Quality / safety / cost gates]
 J --> G
 H --> G
 G -->|pass| REL[Release]
 G -->|fail| FIX[Error analysis + remediation]
 FIX --> D
 REL --> FB[User feedback + production telemetry]
 FB --> D
```

Evaluation is not one score. Separate retrieval, answer quality, tool correctness, safety, latency, reliability and cost. A system can improve one dimension while regressing another.

## The 20 concepts

### 1. Golden Datasets
A golden dataset is a curated, versioned set of representative inputs with expected answers, labels, evidence or acceptable behaviours. It anchors regression testing and model comparisons. Include normal, edge, adversarial and high-impact cases; document provenance and label quality. **Probe:** how do you prevent a golden dataset from becoming stale or leaking into training?

### 2. Error Analysis
Error analysis classifies failures by root cause rather than reporting only aggregate accuracy. Categories may include parsing, retrieval, grounding, reasoning, tool selection, permissions, formatting and latency. Sample failures, quantify frequency/impact and prioritize fixes at the earliest failing stage. **Probe:** an answer is wrong—how do you identify whether retrieval or generation caused it?

### 3. LLM as a Judge
An LLM judge scores an output against a rubric, reference or evidence. It scales qualitative evaluation but can exhibit position bias, verbosity bias, self-preference and inconsistent scoring. Calibrate against human labels, use explicit rubrics and blind model identity where possible. **Probe:** how do you validate a judge before using it as a release gate?

### 4. Pairwise Comparison
Pairwise evaluation asks a judge or human to compare two outputs for the same input and choose a winner/tie. It can be more reliable than assigning absolute scores. Randomize presentation order and measure inter-rater agreement. **Probe:** why can pairwise preference be easier than assigning a 1–5 quality score?

### 5. Rubric Scoring
A rubric defines dimensions, criteria and score anchors, such as correctness, completeness, groundedness, clarity and safety. It makes evaluation more repeatable and actionable. Avoid vague criteria; provide examples of each score level and define critical-failure overrides. **Probe:** write a rubric for a policy assistant and explain how two reviewers should use it.

### 6. Faithfulness
Faithfulness measures whether generated claims are supported by the supplied context or sources. It is central to RAG quality but differs from general factual correctness: context itself may be wrong or incomplete. Evaluate claim-to-evidence support and unsupported additions. **Probe:** can an answer be faithful but factually wrong? Explain.

### 7. Answer Relevance
Answer relevance measures whether the response addresses the user's actual question and intent. A factually correct answer can still be irrelevant, incomplete or overly broad. Evaluate against the query and expected task, including whether clarification was needed. **Probe:** distinguish answer relevance from faithfulness.

### 8. Context Precision
Context precision measures how much of the retrieved context is relevant, often focusing on the proportion of retrieved material that is useful. Irrelevant passages consume tokens and can distract generation. Pair with context recall: precision alone can be high when the system retrieves too little. **Probe:** why should context precision and recall be measured together?

### 9. Tool Call Accuracy
Tool-call accuracy measures whether the agent selected the correct tool and supplied valid, appropriate arguments for the task. Also assess authorization, sequencing and whether the tool result was interpreted correctly. A syntactically valid call can still be semantically unsafe. **Probe:** how would you score an agent that called the right tool with the wrong account ID?

### 10. Trajectory Evals
Trajectory evaluation assesses the sequence of agent decisions, tool calls, observations and state transitions—not just the final answer. It reveals wasted calls, loops, unsafe actions and incorrect plans. Define acceptable alternative paths rather than requiring one exact trace. **Probe:** why can two agents produce the same answer but have very different trajectory quality?

### 11. Regression Evals in CI
Regression evaluation runs a fixed test suite when prompts, models, retrieval code or tools change. CI gates can block release when critical quality, safety or cost thresholds regress. Use deterministic tests where possible and controlled tolerances for stochastic model outputs. **Probe:** which tests should block a production deployment immediately?

### 12. A/B Testing Prompts
A/B testing compares prompt variants on randomized or controlled traffic. Define the primary metric, guardrails, sample size and stopping rule before launch. Monitor segment effects and avoid changing several variables at once. **Probe:** why can a prompt with higher user engagement still be worse?

### 13. Human Labeling
Human labeling creates reference judgments for correctness, relevance, safety or preference. Use clear instructions, reviewer training, adjudication and agreement measurement. Protect sensitive data and avoid asking reviewers to infer facts not present in evidence. **Probe:** how do you resolve disagreement between two annotators?

### 14. Synthetic Test Data
Synthetic data is generated to expand test coverage, simulate rare cases or create controlled variations. It can contain model biases and unrealistic patterns, so validate samples with domain experts and real-world distributions. Keep synthetic and real evaluation results distinguishable. **Probe:** why is evaluating a model only on data generated by that same model risky?

### 15. Tracing
Tracing records a request's journey across application stages and services, often as spans with timing, attributes and parent-child relationships. For AI, capture retrieval, prompt assembly, model calls, tool calls and validation. Redact sensitive content and retain enough metadata to diagnose failures. **Probe:** what spans would you create for a RAG request?

### 16. Langfuse
Langfuse is an LLM engineering platform used for tracing, prompt management, evaluation and observability workflows. It can associate traces, generations, scores and datasets to support debugging and iteration. Integrate with data governance and retention controls; a tool does not replace a measurement strategy. **Probe:** how would you use traces and datasets to compare prompt versions?

### 17. OpenTelemetry for LLMs
OpenTelemetry is a vendor-neutral standard and ecosystem for traces, metrics and logs. AI instrumentation can represent model/provider calls, token usage, latency and tool spans using conventions supported by the stack. Export to an observability backend and maintain consistent trace context across services. **Probe:** why use OpenTelemetry rather than only provider-specific dashboards?

### 18. P95 Latency
P95 latency is the value below which 95% of measured requests complete; 5% take longer. It exposes tail experience hidden by averages. Segment by model, request type, tenant and streaming stage; monitor TTFT and total latency separately. **Probe:** average latency is 1.2 seconds but P95 is 18 seconds—what do you investigate?

### 19. Cost per Request
Cost per request aggregates model input/output, embeddings, reranking, tools, storage and compute attributable to a request. Also track cost per successful task because retries and failed outputs still consume resources. Segment by task, tenant, model and workflow. **Probe:** why can reducing token price fail to reduce cost per successful answer?

### 20. User Feedback Loops
Feedback loops collect explicit ratings, corrections, escalations and implicit signals such as task completion. Feedback must be contextualized and reviewed; thumbs-down alone is not a reliable ground-truth label. Feed validated cases into error analysis, datasets and prioritised improvements. **Probe:** design a feedback pipeline that avoids training on malicious or low-quality feedback.

## Evaluation extensions (not part of the original 20 screenshot entries)

### Uplift analysis
Uplift analysis estimates the incremental effect caused by a treatment relative to a control—for example, whether a new prompt, reranker or agent workflow actually improves task completion. Randomized experiments are strongest when feasible. Compare treatment and control on predeclared outcomes, account for sample size and confidence intervals, and watch guardrails such as cost and latency. Raw before/after improvement may be caused by traffic mix or seasonality rather than the change itself.

### LIME and SHAP
LIME approximates a model's behaviour locally around one prediction; SHAP assigns feature contributions using Shapley-value ideas. They are explainability techniques, not universal explanations of LLM reasoning. Use them where model inputs/features are interpretable and validate explanations for stability and usefulness.

### Drift detection
Monitor changes in input distribution, retrieval patterns, label rates, model/provider behaviour and outcome metrics. Distinguish data drift from concept drift and provider/model drift. Trigger investigation or re-evaluation rather than blindly retraining.

## Evaluation release gates
Set thresholds by risk class. A release may require no critical security failures, minimum retrieval/answer quality, tool-call correctness, acceptable P95/TTFT and cost per task. Compare against a baseline and inspect slices, not only an overall average.

## Interview drill
A new reranker raises Recall@10 but lowers answer relevance and increases latency. Explain the diagnostic plan, metrics, dataset design, rollout experiment and release decision.
