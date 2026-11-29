# 07 — Deployment and MLOps

**Companion diagrams:** [Deployment and MLOps diagrams](../diagrams/07-deployment-mlops.md) · [What runs in containers, Kubernetes and on GPUs?](../diagrams/deployment-decision-tree.md)

## Outcome
Package application and model workloads, promote tested versions through environments, select the right runtime, scale safely and operate production services.

## Deployment decision tree

```mermaid
flowchart TD
 A[Choose workload] --> B{Who hosts the model?}
 B -->|Provider managed API| C[Deploy application service]
 B -->|Cloud model platform / catalogue| D[Deploy app + private model endpoint integration]
 B -->|Self-hosted open-weight| E{Runtime requirement}
 E -->|One small service / dev| F[Docker on VM or Container Apps]
 E -->|Multiple services / advanced scheduling / GPU fleet| G[Kubernetes]
 E -->|Intermittent event-driven task| H[Serverless function]
 C --> I[CI/CD + config + identity]
 D --> I
 F --> I
 G --> I
 H --> I
 I --> J[Health, metrics, alerts, rollback]
```

## Model hosting patterns — choose deliberately

1. **Provider-hosted foundation model API:** the model vendor operates inference. Your application container calls an HTTPS API. You deploy your API, RAG and agent code—not the foundation model weights.
2. **Cloud model platform/catalogue (for example, Amazon Bedrock or Azure AI model services):** the cloud/platform provider exposes managed model endpoints and enterprise controls. Your app still calls a managed endpoint; this is not equivalent to running the model inside your own container.
3. **Self-hosted open-weight model:** you download permitted model weights and run an inference server such as vLLM or Ollama on CPU/GPU infrastructure. The model server is packaged in a container; a VM or Kubernetes schedules it depending on scale and operations.
4. **GPU instances:** GPUs are compute hardware, not a deployment platform. They may host a single model server on a VM, a container service with GPU support, or Kubernetes GPU nodes. Choose based on memory, throughput, utilisation and operational control.

## The 20 concepts

### 1. Docker
Docker packages an application and its runtime dependencies into an image, then runs it as an isolated container. Build reproducible images with pinned dependencies, non-root users, minimal base images and health endpoints. A container is a packaging/runtime unit; it does not itself provide orchestration or autoscaling. **Probe:** explain image, container, registry, layer and volume.

### 2. Docker Compose
Compose defines and runs a multi-container application using a YAML configuration—for example, API, worker, Redis and PostgreSQL for local development or a small deployment. It provides service wiring, environment, volumes and dependencies. It is not a replacement for a production orchestrator at large scale. **Probe:** when is Compose enough and when do you need Kubernetes?

### 3. Kubernetes Basics
Kubernetes orchestrates containers across a cluster using declarative resources. Pods run containers; Deployments manage stateless replicas; Services provide stable networking; ConfigMaps/Secrets provide configuration; StatefulSets and persistent volumes support stateful workloads; Jobs/CronJobs run batch tasks. Use it when you need scheduling, service discovery, rollout control, autoscaling or multi-service operations that justify cluster complexity. **Probe:** trace a request through Ingress, Service and Pod.

### 4. CI/CD Pipelines
CI validates code through tests, linting, security scans and builds; CD promotes an immutable artifact through environments with controlled approvals. Keep build and deploy separate, pin dependencies and record artifact provenance. For AI, include prompt, model, dataset and evaluation versions where applicable. **Probe:** design a pipeline that prevents an untested prompt/model change reaching production.

### 5. GitHub Actions
GitHub Actions automates workflows using events, jobs, steps and reusable actions. Use it to run tests, build/push container images, scan dependencies and deploy with scoped credentials. Protect environments and branches; prefer short-lived federated credentials over long-lived cloud keys. **Probe:** how would you authenticate GitHub Actions to a cloud without storing a permanent secret?

### 6. Eval Gates in CI
Evaluation gates run selected quality, safety, regression and cost checks before deployment. Use a fast critical suite on every change and deeper suites on scheduled or release runs. Define thresholds, tolerances and an exception process; do not block on noisy metrics without investigation. **Probe:** which evals belong in pull-request CI versus nightly evaluation?

### 7. Environment Configs
Environment configuration separates code from deployment-specific values such as endpoint URLs, feature settings, limits and credentials. Use typed configuration, validation at startup and secret stores for sensitive values. Keep development, staging and production isolated. **Probe:** why should API keys never be baked into a Docker image?

### 8. Infrastructure as Code
Infrastructure as Code (IaC) defines cloud resources declaratively and versions them in source control. Terraform and cloud-native templates can provision networks, identity, compute, databases and monitoring consistently. Use plan/review, state protection, drift detection and least-privilege deployment identities. **Probe:** how do you manage Terraform state and prevent concurrent destructive changes?

### 9. Serverless Functions
Serverless functions run event-triggered or short-lived code without managing servers directly. They suit webhooks, lightweight orchestration, file-event processing and intermittent tasks. Consider execution duration, cold starts, concurrency, payload limits, networking and GPU limitations; long-running model inference often belongs elsewhere. **Probe:** why might a GPU-hosted LLM not be a good fit for a typical serverless function?

### 10. GPU Instances
GPU instances provide accelerator hardware for model inference or training. Select GPU type and count based on model parameter size, precision/quantization, KV cache, context length, batch concurrency and interconnect needs. Include utilisation, memory headroom, regional availability and hourly cost in capacity planning. **Probe:** estimate whether a quantized model fits in GPU memory, including KV cache.

### 11. Ollama for Local Models
Ollama provides a convenient local runtime and API for running supported open-weight models. It is useful for development, prototyping and controlled local workflows; production use still requires security, capacity, monitoring, availability and upgrade planning. A local runtime is not automatically enterprise-scale. **Probe:** compare Ollama for local development with vLLM for high-throughput serving.

### 12. Autoscaling
Autoscaling changes replica or compute capacity based on metrics such as CPU, memory, queue depth, concurrent requests or GPU utilisation. AI workloads often need queue/token-aware signals because CPU may be low while GPU memory or provider quota is saturated. Define scale-up/down behaviour, cooldowns and minimum capacity. **Probe:** why can CPU-based autoscaling fail for GPU inference?

### 13. Load Balancing
Load balancing distributes traffic across healthy service instances. Algorithms include round-robin, least connections and latency/weight-based routing. For model serving, consider GPU memory, active sequence count, model loaded state and request affinity. Use health checks and draining to avoid sending work to instances being terminated. **Probe:** how do you prevent a load balancer routing requests to a model that has not finished loading?

### 14. Canary Releases
A canary release sends a small share of production traffic to a new version before wider rollout. Compare error rate, quality, latency, cost and safety against the stable version. Increase traffic gradually and roll back automatically or manually if guardrails fail. **Probe:** what metrics would cause an AI canary to be stopped?

### 15. Feature Flags
Feature flags enable or disable functionality without redeploying code. They support gradual rollout, tenant-specific enablement and emergency kill switches. Keep flag evaluation secure and remove stale flags; do not use flags as a substitute for authorization. **Probe:** how would you use a feature flag to release a new RAG pipeline to 5% of users?

### 16. Prompt Versioning
Prompt versioning tracks changes to system instructions, templates, examples and associated metadata. Store versions with tests, owners, rollout status and linked evaluation results. Roll back prompt changes independently where possible. **Probe:** why should prompts be treated as versioned production artefacts?

### 17. Model Versioning
Model versioning records provider/model identifier, snapshot/version where available, weights, tokenizer, quantization, adapter, serving config and evaluation results. Provider aliases may change behind the scenes, so capture the resolved version when possible. **Probe:** how do you reproduce an output six months later if the provider model alias has changed?

### 18. Health Checks
Liveness checks determine whether a process should be restarted; readiness checks determine whether it can receive traffic. Model readiness may require weights loaded, GPU memory allocated and a lightweight inference probe passed. Avoid expensive checks that overload a failing service. **Probe:** distinguish liveness, readiness and startup probes.

### 19. Alerts and Dashboards
Dashboards visualize service health and business/AI metrics; alerts notify owners when SLOs or safety thresholds are breached. Monitor latency percentiles, error rate, queue age, model availability, GPU memory, token use, cost and evaluation signals. Alerts should be actionable and routed to an owner/runbook. **Probe:** design an alert for rising queue age with normal API latency.

### 20. Rollbacks
Rollback restores a known-good application, model, prompt, configuration or infrastructure version. Data/schema changes may not be reversible, so use backward-compatible migrations and forward-fix plans. Maintain artefact provenance and test rollback procedures. **Probe:** how do you roll back a prompt/model version without losing conversations or corrupting persisted agent state?

## Where to deploy what

| Workload | Typical choice | Why |
|---|---|---|
| API calling managed LLM endpoints | Container App / managed app platform / VM | Stateless app service; no model weights to host. |
| Small multi-service development stack | Docker Compose | Simple local orchestration. |
| Scaled microservices, workers and self-hosted model fleet | Kubernetes | Scheduling, service discovery, rollout and autoscaling control. |
| Event-triggered lightweight task | Serverless function | Intermittent execution without managing servers. |
| Self-hosted LLM inference | GPU VM or GPU-enabled Kubernetes nodes | Model weights and inference engine need accelerator memory/compute. |
| Local experimentation | Ollama on developer machine | Fast iteration without cloud deployment. |

**Important:** a cloud model catalogue/API is not a container that you deploy. Your application runs in a container and calls the managed model endpoint. With self-hosting, the inference server and model weights run on your compute.

## Production release checklist
Build immutable image → scan → test → evaluate → deploy to staging → smoke test → canary → observe quality and SLOs → promote or rollback. Keep model/prompt versions and infrastructure changes traceable to the release.
