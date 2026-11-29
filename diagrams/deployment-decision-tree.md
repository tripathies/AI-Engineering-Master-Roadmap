# Deployment Decision Tree — Model, Container, Kubernetes and GPU

This page directly addresses the question: **what exactly gets deployed to a container, Kubernetes or GPU infrastructure, and when?**

## First separate the application from the model

A typical production AI solution has multiple independently deployable components:

- Web UI / API backend.
- RAG ingestion worker.
- RAG query/retrieval service.
- Agent orchestrator.
- MCP server / tool adapters.
- Evaluation worker.
- Model inference server (only when self-hosted).
- Databases, caches, queues and object storage.

A managed model API is a remote service your application calls. You do not package the provider's foundation-model weights inside your API container.

## Decision tree

```mermaid
flowchart TD
 START[What component are you deploying?] --> APP{Application code or model inference?}
 APP -->|Application code: API / RAG / agent / MCP| C[Build OCI/Docker container image]
 C --> SCALE{Operational needs}
 SCALE -->|Simple service, managed scaling| CA[Container Apps / managed container service]
 SCALE -->|Local multi-container dev| COMPOSE[Docker Compose]
 SCALE -->|Complex cluster, many services, GPU scheduling| AKS[Kubernetes / AKS]
 SCALE -->|Short event-driven task| FUNC[Serverless Function]
 APP -->|Model inference| HOST{Who hosts the model?}
 HOST -->|Provider API / managed catalogue| API[Call managed endpoint from app container]
 HOST -->|Self-hosted open-weight model| RUNTIME[Package inference runtime + permitted model artefacts]
 RUNTIME --> SIZE{Does workload need GPU?}
 SIZE -->|No, model fits CPU and meets SLO| CPU[CPU VM / container]
 SIZE -->|Yes| GPU[GPU VM or GPU-enabled container]
 GPU --> FLEET{One/few instances or managed fleet?}
 FLEET -->|One/few instances| GVM[GPU VM + vLLM / suitable runtime]
 FLEET -->|Autoscaled node pools / multi-service scheduling| GKS[Kubernetes GPU node pool + inference pods]
```

## Deployment patterns

| Pattern | What you deploy | Who operates model weights/inference? | Typical use |
|---|---|---|---|
| Managed LLM API | Your app/API, agents, RAG and tools | Model provider | Fast path to production; no GPU fleet to operate |
| Managed cloud model endpoint/catalogue | Your app and endpoint integration/config | Cloud/platform provider for managed offerings | Enterprise governance, provider/model choice and cloud integration |
| Container Apps with API calling model API | API, worker, MCP and related app containers | External model provider | Stateless app services, jobs and event-driven scaling |
| Docker Compose | Several app/service containers | Depends on whether model is external or local | Development, demos and integration tests |
| GPU VM + vLLM | Inference runtime container, model weights and supporting agents | Your team | Controlled self-hosted model, one/few GPU instances |
| Kubernetes / AKS GPU node pool | Model-server pods, API, workers, sidecars and configs | Your team | Large/complex fleet, orchestration, scheduling and scaling |
| Serverless Function | Function code and bindings | Usually external managed model for AI calls | Short event handlers, triggers and lightweight orchestration |
| Ollama local | Ollama runtime and local model files | Developer / local operator | Local learning and prototyping |

## Important distinctions

### Container
A packaging and process-isolation unit. It can run an API, worker, MCP server or model inference server. Docker does not itself decide how many machines are available or how workloads are balanced across a cluster.

### Kubernetes
An orchestrator for containers across a cluster. It schedules Pods, handles service discovery, rollout and desired replica state. Kubernetes is useful when the operational requirements justify running a cluster. It is not required for every AI application.

### GPU
A hardware accelerator. GPU capacity can be attached to a VM or exposed to container workloads and Kubernetes nodes. “GPU deployment” is not an alternative to containers: a GPU-serving application is commonly packaged in a container and scheduled onto GPU hardware.

### Managed foundation model
The provider runs the model service. Your app container calls an API endpoint. Bedrock and Azure model services are examples of managed service patterns; exact model availability, deployment options, regions and controls vary by service and model.

### Self-hosted open-weight model
Your team obtains model weights under their licence, selects an inference runtime, provisions CPU/GPU memory, packages and deploys the runtime, monitors it and handles capacity, patching, model updates and availability.

## Example: enterprise RAG application

```mermaid
flowchart TD
 subgraph APP[Application tier: containers]
 UI[Web UI] --> API[FastAPI]
 API --> AG[Agent / RAG orchestrator]
 AG --> WORKER[Ingestion worker]
 end
 WORKER --> OBJ[(Object storage)]
 WORKER --> IDX[(Vector / keyword index)]
 AG --> IDX
 AG --> MODEL[Managed model API]
 subgraph ALT[Alternative: self-hosted inference]
 AG -. instead .-> SERVE[Model-serving API container]
 SERVE --> GPU[GPU VM or Kubernetes GPU node pool]
 end
 ID[Entra ID / IAM] --- API
 KV[Key Vault / Secrets Manager] --- API
 OBS[Monitoring + tracing] --- API
 OBS --- AG
```

The model-serving branch is an alternative to the managed model API, not an extra mandatory layer.

## Interview-ready answer
“I separate the application runtime from model hosting. If I use a provider-managed LLM, I deploy my FastAPI, RAG and agent services as containers and call the model endpoint; I do not deploy the provider's model weights. If I need self-hosted open-weight inference, I package a serving runtime such as vLLM with model artefacts and run it on a GPU VM or GPU-enabled Kubernetes node pool. I choose Kubernetes only when cluster scheduling, multiple services, autoscaling, availability or GPU fleet management justify its operational complexity. For short event-driven work I consider Functions; for local multi-service development I use Compose.”
