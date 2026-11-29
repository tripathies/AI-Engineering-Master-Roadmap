# Enterprise AI Cloud Reference Architecture

This is a capability-first reference architecture. Map each capability to AWS, Azure or GCP only after understanding requirements, constraints and trade-offs.

## Six capability layers

```mermaid
flowchart TB
 D[01 Data foundation: object store, lakehouse, ETL, warehouse]
 ML[02 ML lifecycle: training, experiments, registry, endpoints]
 GEN[03 GenAI: model catalogue, inference, prompt and agent platform]
 RAG[04 Knowledge: parsing, embeddings, vector/keyword search, reranking]
 AG[05 Agentic AI: tools, MCP, memory, orchestration, A2A]
 PROD[06 Production: identity, evaluation, monitoring, security, governance]
 D --> ML --> GEN --> RAG --> AG --> PROD
 PROD -. controls and feedback .-> D
```

## Cloud capability mapping

| Capability | AWS examples | Azure examples | GCP examples |
|---|---|---|---|
| Object/data foundation | S3, Glue, Redshift | ADLS, Fabric | Cloud Storage, Dataflow, BigQuery |
| ML lifecycle | SageMaker AI | Azure Machine Learning | Vertex AI |
| Managed GenAI | Amazon Bedrock | Microsoft Foundry / Azure OpenAI | Vertex AI / Gemini |
| RAG/search | Bedrock Knowledge Bases, OpenSearch | Azure AI Search, Foundry knowledge capabilities | Vertex AI Search, Vector Search |
| Agent development | Bedrock Agents/AgentCore, Strands | Foundry Agent Service/Agent Framework, Semantic Kernel | Vertex AI Agent Builder/Agent Engine, ADK |
| Identity | IAM | Entra ID | Cloud IAM |
| Secrets | Secrets Manager | Key Vault | Secret Manager |
| Monitoring | CloudWatch | Azure Monitor / Application Insights | Cloud Monitoring |
| Containers | ECS/EKS, ECR | Container Apps/AKS, ACR | Cloud Run/GKE, Artifact Registry |
| Eventing | EventBridge, SQS/SNS | Event Grid, Service Bus | Eventarc, Pub/Sub |

Service names, capabilities and product boundaries evolve. Verify current product documentation before making a production design decision.

## Architecture decision order

```mermaid
flowchart LR
 R[Business requirement] --> C[Required capability]
 C --> A[Logical architecture]
 A --> S[Candidate cloud service]
 S --> T[Trade-off: security, cost, latency, skills, lock-in]
 T --> D[Decision record + validation plan]
```

## Example enterprise RAG + agents platform

```mermaid
flowchart TD
 USERS[Employees / applications] --> EDGE[API gateway + identity]
 EDGE --> APP[Containerized backend]
 APP --> AG[Agent orchestration]
 AG --> RAG[RAG retrieval service]
 RAG --> SEARCH[(Vector + lexical search)]
 DATA[Object storage / enterprise data] --> INGEST[Ingestion + parsing + chunking]
 INGEST --> SEARCH
 AG --> MODEL[Managed foundation model endpoint]
 AG --> MCP[Approved MCP / business tools]
 MCP --> SYS[Enterprise systems]
 POLICY[Policy / secrets / ACL / human approval] --- APP
 POLICY --- AG
 OBS[Logs / metrics / traces / evaluation] --- APP
 OBS --- AG
 CICD[CI/CD + IaC + registry] --> APP
 CICD --> INGEST
```

## Non-functional requirements checklist
- Data residency and private network requirements.
- Identity federation and tenant isolation.
- Source-data permissions and deletion propagation.
- Availability, recovery time and recovery point objectives.
- P50/P95/P99 latency, TTFT and throughput.
- Model quality and safety thresholds.
- Token, GPU and storage cost.
- Auditability, retention and incident response.
- Provider portability and exit strategy.
