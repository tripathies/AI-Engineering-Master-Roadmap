# 03 — RAG Engineering Diagrams

## A. Offline ingestion pipeline

```mermaid
flowchart TD
 SRC[Source systems: PDFs, DOCX, web, DB, tickets] --> LOAD[Load / connector]
 LOAD --> PARSE[Parse text, tables, layout, images]
 PARSE --> CLEAN[Normalize, deduplicate, classify]
 CLEAN --> CHUNK[Structure-aware chunking]
 CHUNK --> META[Attach source, version, page, ACL metadata]
 META --> EMBED[Embedding model]
 EMBED --> INDEX[(Vector index)]
 META --> STORE[(Source / metadata store)]
 INDEX --> READY[Corpus ready for retrieval]
```

## B. Online query pipeline

```mermaid
flowchart TD
 Q[Question] --> AUTH[Authenticate user + resolve tenant / ACL]
 AUTH --> PRE[Normalize / rewrite query]
 PRE --> RET[Dense + lexical retrieval]
 IDX[(Vector and keyword indexes)] --> RET
 RET --> FILTER[Permission and metadata filtering]
 FILTER --> RR[Rerank candidates]
 RR --> CTX[Assemble token-budgeted context]
 CTX --> GEN[LLM generation]
 GEN --> CITE[Validate claims and citations]
 CITE --> OUT[Answer / abstain + citations]
```

## C. Retrieval and generation evaluation split

```mermaid
flowchart LR
 Q[Question + labelled relevant docs] --> RET[Retriever]
 RET --> DOC[Retrieved passages]
 DOC --> RM[Recall@K / Precision@K / MRR / nDCG]
 DOC --> GEN[Generator + context]
 GEN --> ANS[Generated answer + citations]
 ANS --> GM[Faithfulness / relevance / correctness]
 RM --> REPORT[Combined diagnosis]
 GM --> REPORT
```

## D. RAG failure localization

```mermaid
flowchart TD
 A[Wrong answer] --> B{Was the correct source ingested and indexed?}
 B -->|No| I[Fix source connector / parsing / index freshness]
 B -->|Yes| C{Was it retrieved?}
 C -->|No| R[Fix query, embeddings, filters, hybrid search, top-K]
 C -->|Yes| D{Was relevant evidence ranked / assembled correctly?}
 D -->|No| RR[Fix reranking, context assembly, token budget]
 D -->|Yes| E{Did generation faithfully use evidence?}
 E -->|No| G[Fix prompt, model, validation, abstention]
 E -->|Yes| CIT[Check citation mapping and UI rendering]
```
