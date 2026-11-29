# 07 — Deployment and MLOps Diagrams

## A. CI/CD release pipeline

```mermaid
flowchart TD
 DEV[Commit / pull request] --> TEST[Unit, integration and contract tests]
 TEST --> SEC[Dependency, code and image scans]
 SEC --> EVAL[AI evaluation gates]
 EVAL --> BUILD[Build immutable container image]
 BUILD --> REG[Push to container registry]
 REG --> STAGE[Deploy staging]
 STAGE --> SMOKE[Smoke test + model connectivity + readiness]
 SMOKE --> CANARY[Canary release]
 CANARY --> OBS[Observe error, quality, latency, safety and cost]
 OBS --> DEC{Release guardrails pass?}
 DEC -->|Yes| PROD[Promote production]
 DEC -->|No| ROLL[Rollback known-good artefacts]
```

## B. Which runtime should host the workload?

```mermaid
flowchart TD
 A[Identify deployable component] --> B{Is it your model weights or an app calling a model API?}
 B -->|App calling managed model API| C[Deploy app in managed app/container service or VM]
 B -->|Self-hosted model weights| D{Local development or production serving?}
 D -->|Local / experiment| E[Ollama on workstation or dev VM]
 D -->|Production| F{Need GPU, concurrency and custom serving?}
 F -->|Yes| G[GPU VM with inference runtime]
 F -->|Yes + multi-service scheduling / fleet| H[Kubernetes with GPU node pool]
 F -->|No| I[CPU container / VM if model fits and meets SLO]
 A --> J{Short event-triggered function?}
 J -->|Yes| K[Serverless function]
```

## C. Runtime responsibility split

```mermaid
flowchart LR
 subgraph MANAGED[Managed model]
 APP[Your app container] --> ENDPOINT[Managed model endpoint]
 ENDPOINT --> PROVIDER[Provider operates model runtime, weights and serving fleet]
 end
 subgraph SELF[Self-hosted model]
 APP2[Your app] --> API[Your inference API]
 API --> RUNTIME[You deploy vLLM / Ollama / other runtime]
 RUNTIME --> GPU[You provision and operate GPU / CPU]
 GPU --> WEIGHTS[You manage model weights, versions and scaling]
 end
```

## D. Kubernetes GPU-serving stack

```mermaid
flowchart TD
 REG[Container registry: app + model server image] --> DEP[Deployment / StatefulSet / Job]
 DEP --> SVC[Service]
 SVC --> POD[Model server Pod]
 POD --> GPU[GPU node pool + device plugin]
 POD --> VOL[Model weights / cache / volume]
 IN[Ingress / gateway] --> SVC
 HPA[Autoscaler / queue-aware scaling] --> DEP
 MON[Metrics + logs + traces] --- POD
```

A GPU is a hardware resource; Docker packages software; Kubernetes schedules containers. They are related layers, not competing choices.
