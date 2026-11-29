# RAG Architecture Patterns — What Each Type Does and When to Use It

The screenshots include Semantic, Hybrid, GraphRAG, Corrective RAG, Self-RAG, Agentic RAG and Multimodal RAG. The labels describe related but not entirely mutually exclusive design dimensions: some describe retrieval method, some add knowledge representation, and some add control loops or modalities. A production system can combine them.

## 1. Semantic RAG

**Definition:** Semantic RAG uses embedding representations to retrieve passages by meaning rather than requiring exact keyword overlap.

**How it works:** documents are parsed and chunked, chunks are embedded and indexed, the query is embedded, nearest neighbours are retrieved, and the selected passages are placed into the model context.

```mermaid
flowchart LR
 D[Documents] --> C[Chunks] --> E[Embeddings] --> V[(Vector index)]
 Q[User query] --> QE[Query embedding]
 QE --> V
 V --> K[Top-K relevant chunks]
 K --> L[LLM]
 L --> A[Answer]
```

**Use when:** users ask natural-language questions whose wording differs from the source documents.

**Limitations:** exact IDs, codes and rare terms may perform poorly; embedding similarity is not proof of relevance. Evaluate Recall@K and add lexical retrieval where appropriate.

## 2. Hybrid RAG

**Definition:** Hybrid RAG combines semantic vector retrieval with lexical/keyword retrieval (commonly BM25), then merges and often reranks the candidates.

```mermaid
flowchart TD
 Q[Query] --> V[Vector search]
 Q --> B[BM25 keyword search]
 V --> F[Fusion: e.g. RRF]
 B --> F
 F --> RR[Reranker]
 RR --> CTX[Context assembly]
 CTX --> L[LLM]
 L --> A[Grounded answer]
```

**Use when:** enterprise queries contain both natural language and exact terminology, ticket IDs, product codes, policy names or technical identifiers.

**Trade-offs:** more components and tuning, but greater retrieval robustness. Evaluate recall and ranking quality before generation.

## 3. GraphRAG

**Definition:** GraphRAG uses entities and relationships represented in a knowledge graph to retrieve connected context, often alongside vector or lexical search.

```mermaid
flowchart TD
 D[Documents] --> EX[Entity + relation extraction]
 EX --> G[(Knowledge graph)]
 Q[Question] --> QE[Entity / intent resolution]
 QE --> G
 G --> H[Neighbourhood / path / community retrieval]
 H --> CTX[Connected evidence + source links]
 CTX --> L[LLM]
 L --> A[Answer with provenance]
```

**Use when:** the question requires relationships or multi-hop reasoning—for example, which service depends on a subnet that belongs to a specific landing zone.

**Trade-offs:** graph extraction and maintenance add complexity; incorrect entities/edges can propagate errors. Keep links back to authoritative source passages.

## 4. Corrective RAG (CRAG)

**Definition:** Corrective RAG evaluates retrieved evidence and applies a correction strategy when retrieval quality appears insufficient. Depending on implementation, correction may include filtering irrelevant documents, rewriting the query, retrieving from another source or using web search.

```mermaid
flowchart TD
 Q[Query] --> R[Initial retrieval]
 R --> E[Retrieval evaluator]
 E --> D{Evidence sufficient and relevant?}
 D -->|Yes| CTX[Build context]
 D -->|No| CORR[Correct: rewrite / filter / alternate source]
 CORR --> R2[Second retrieval]
 R2 --> E2[Re-evaluate]
 E2 --> DEC{Meets threshold?}
 DEC -->|Yes| CTX
 DEC -->|No| ABSTAIN[Abstain / ask clarification / escalate]
 CTX --> L[LLM]
 L --> A[Answer]
```

**Use when:** source quality varies, retrieval can be noisy, and an application needs an explicit recovery path instead of blindly generating from poor context.

**Trade-offs:** additional latency and evaluator errors. Define a bounded number of correction attempts.

## 5. Self-RAG

**Definition:** Self-RAG is a research approach in which a model learns to decide when retrieval is needed and to critique retrieved evidence and generated responses using special reflection signals/tokens. Practical implementations vary; a generic “LLM checks its own answer” loop is not automatically the Self-RAG method.

```mermaid
flowchart TD
 Q[Question] --> NEED{Retrieval needed?}
 NEED -->|No| GEN[Generate answer]
 NEED -->|Yes| RET[Retrieve passages]
 RET --> REL[Assess passage relevance]
 REL -->|Relevant| GEN
 REL -->|Weak evidence| MORE[Retrieve again / abstain]
 GEN --> SUP[Assess support / critique]
 SUP -->|Supported| FINAL[Final answer]
 SUP -->|Unsupported| MORE
 MORE --> RET
```

**Use when:** the task benefits from adaptive retrieval and explicit evidence/answer critique, and the model/implementation supports this approach.

**Trade-offs:** extra model work, latency and complexity. Do not claim that an ordinary verification prompt reproduces the trained Self-RAG method.

## 6. Agentic RAG

**Definition:** Agentic RAG uses an agent or orchestrator to decide which retrieval tools to call, whether to rewrite a query, search another source, inspect evidence or repeat retrieval before answering.

```mermaid
flowchart TD
 Q[Complex question] --> AG[Retrieval agent]
 AG --> PLAN[Plan search strategy]
 PLAN --> T1[Vector / hybrid search]
 PLAN --> T2[SQL / knowledge graph / approved web tool]
 T1 --> OBS[Collect observations]
 T2 --> OBS
 OBS --> J{Enough evidence?}
 J -->|No| REPLAN[Rewrite / decompose / search again]
 REPLAN --> AG
 J -->|Yes| VERIFY[Verify sources + permissions]
 VERIFY --> GEN[Generate cited answer]
 GEN --> STOP[Stop condition + final validation]
```

**Use when:** the question requires multiple sources, query decomposition, iterative retrieval or tool-based investigation.

**Trade-offs:** higher latency, cost and non-determinism. Bound tool permissions, iterations, token budget and stop conditions.

## 7. Multimodal RAG

**Definition:** Multimodal RAG retrieves evidence from multiple modalities—such as text, images, tables, audio or video—using modality-aware parsing, representations and retrieval.

```mermaid
flowchart TD
 SRC[PDF / DOCX / images / audio / video] --> PARSE[Modality-aware extraction]
 PARSE --> TXT[Text + OCR + table structure]
 PARSE --> VIS[Image / visual representations]
 PARSE --> AUD[Audio transcript / audio features]
 PARSE --> VID[Video frames + timestamps]
 TXT --> IDX[(Linked multimodal index)]
 VIS --> IDX
 AUD --> IDX
 VID --> IDX
 Q[Text or multimodal query] --> RET[Hybrid / multimodal retrieval]
 IDX --> RET
 RET --> EVID[Evidence with page / frame / timestamp]
 EVID --> MM[Multimodal-capable generator]
 MM --> A[Answer + source references]
```

**Use when:** important evidence lives in diagrams, scanned forms, charts, images, voice recordings or video—not just plain text.

**Trade-offs:** parsing/embedding cost, modality compatibility, storage, privacy, timestamp/page provenance and modality-specific evaluation.

## Comparison matrix

| Pattern | Main mechanism | Best-fit problem | Main cost/risk |
|---|---|---|---|
| Semantic | Dense vector similarity | Meaning-based questions | Exact terms / embedding mismatch |
| Hybrid | Dense + lexical + fusion | Meaning plus exact identifiers | More tuning and infrastructure |
| GraphRAG | Entity/relationship graph | Multi-hop relationship questions | Graph quality and maintenance |
| Corrective RAG | Evaluate and repair retrieval | Noisy or insufficient initial evidence | Extra latency and evaluator errors |
| Self-RAG | Adaptive retrieval and model critique | Evidence-aware generation | Specialised implementation and compute |
| Agentic RAG | Agent-directed iterative retrieval | Complex multi-source research | Cost, loops and non-determinism |
| Multimodal RAG | Retrieval across modalities | Documents with visual/audio/video evidence | Extraction and evaluation complexity |

## Enterprise selection rule
Start with a reliable baseline: document parsing → chunking → embeddings → vector search. Add BM25/hybrid search when exact terms matter; add reranking when top results need better ordering; add graph retrieval for relationship-heavy questions; add corrective or agentic loops only when measured retrieval failures justify them; add multimodal processing when business evidence genuinely includes non-text content. Always measure retrieval separately from generation.
