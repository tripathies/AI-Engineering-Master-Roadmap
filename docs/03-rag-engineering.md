# 03 — RAG Engineering

## Outcome
Build a knowledge system that retrieves relevant, permission-appropriate evidence and gives an LLM enough context to answer with traceable citations.

**Companion diagrams:** [RAG pipeline diagrams](../diagrams/03-rag-engineering.md) · [Seven RAG patterns compared](../diagrams/rag-patterns.md)

## What is RAG?
Retrieval-Augmented Generation (RAG) combines information retrieval with language generation. Instead of relying only on knowledge encoded in model parameters, the application retrieves relevant content from an external corpus at query time and supplies it to the model as context. RAG is useful when knowledge changes frequently, is private, must be cited, or is too large to fit into a prompt.

## RAG vs fine-tuning
- **RAG** changes the evidence available at inference time. It is generally the first choice for private, changing or citable facts.
- **Fine-tuning** changes model behaviour/weights. It is useful for repeatable style, task patterns or specialised behaviour.
- They are complementary: a fine-tuned model can still use RAG for current enterprise knowledge.

## End-to-end architecture

```mermaid
flowchart TB
 subgraph OFFLINE[Offline ingestion]
 D[Files / SharePoint / DB / web] --> P[Parse + extract]
 P --> C[Clean + chunk]
 C --> E[Embedding model]
 E --> V[(Vector index)]
 P --> M[(Metadata / source store)]
 end
 subgraph ONLINE[Online query]
 Q[User query] --> QR[Rewrite / normalize]
 QR --> R[Hybrid retrieval]
 V --> R
 M --> R
 R --> RR[Rerank]
 RR --> A[Context assembly + ACL check]
 A --> L[LLM]
 L --> VAL[Grounding / citation validation]
 VAL --> O[Answer + citations]
 end
```

The ingestion pipeline is asynchronous and repeatable. The query pipeline is latency-sensitive and must enforce permissions before retrieved text reaches the model.

## The 20 concepts

### 1. Embeddings
An embedding model maps text or other supported content into a dense numeric vector where semantic relationships are represented geometrically. Similar meanings often produce nearby vectors, but the model's embedding space is task- and model-dependent. Embed document chunks during ingestion and user queries during retrieval using compatible model/version settings. **Enterprise use:** search policies, product manuals and support cases by meaning rather than exact words. **Probe:** why must query and document embeddings use compatible embedding models?

### 2. Cosine Similarity
Cosine similarity measures the angle between two vectors, commonly used to rank semantic closeness. It is the normalized dot product and is insensitive to vector magnitude. It is a ranking signal, not a probability that a result is correct. Choose distance metric and normalization consistently with the embedding model and vector database. **Probe:** what does a cosine score of 0.8 mean—and what does it not mean?

### 3. Chunking Strategies
Chunking splits long documents into retrieval-sized units. Fixed-size chunks are simple; recursive or structure-aware chunking respects headings, paragraphs, tables and code; semantic chunking uses content boundaries. Chunk size and overlap affect retrieval precision, context completeness, index size and cost. Tune against representative questions, not arbitrary rules. **Probe:** why can chunks that are too small lose meaning while chunks that are too large dilute relevance?

### 4. Vector Databases
A vector database stores embeddings with IDs and metadata and supports nearest-neighbour search. It may provide filtering, hybrid retrieval, namespaces, replication and index management. Select based on scale, latency, filtering semantics, durability, tenancy, operations and integration—not only benchmark speed. **Probe:** how do you keep vector records synchronized with source documents?

### 5. pgvector
pgvector is a PostgreSQL extension for storing and searching vector data alongside relational records. It supports exact and approximate nearest-neighbour search and distance operators. It is attractive when an organisation wants transactional metadata, SQL joins and vector retrieval in one managed database. Validate index behaviour and performance for the actual corpus and filter pattern. **Probe:** when would pgvector be sufficient instead of a dedicated vector service?

### 6. HNSW Indexes
Hierarchical Navigable Small World (HNSW) is a graph-based approximate nearest-neighbour index. Search navigates layered proximity graphs to find close vectors efficiently. Parameters such as graph connectivity and search breadth trade memory/build time against recall and latency. **Probe:** what happens to recall and latency when search breadth is increased?

### 7. Metadata Filtering
Metadata filtering restricts candidate documents by fields such as tenant, department, region, document type, date or access label. Apply authorization filters before or within retrieval so inaccessible chunks are never sent to the model. Filter selectivity can affect approximate-index performance; test combined vector and metadata queries. **Probe:** why is post-generation redaction not an adequate substitute for retrieval-time ACL filtering?

### 8. BM25 Keyword Search
BM25 is a lexical ranking function based on term frequency, inverse document frequency and document length normalization. It excels at exact names, IDs, product codes and rare terms that semantic embeddings may blur. Use it for keyword retrieval and combine with dense search where both exactness and semantic intent matter. **Probe:** give an enterprise query where BM25 beats vector similarity.

### 9. Hybrid Search
Hybrid search combines lexical and semantic retrieval. Candidate lists can be merged using reciprocal rank fusion or score normalization/weighting. It improves robustness when users mix natural-language questions with exact identifiers. Tune using labelled queries and measure recall before reranking. **Probe:** why is reciprocal rank fusion useful when BM25 and vector scores are on different scales?

### 10. Reranking
A reranker scores query-document pairs after a broader retrieval stage, often using a cross-encoder or specialised ranking model. It improves top-result ordering at extra latency and compute cost. Retrieve a candidate pool, rerank it, then pass only the strongest evidence to context assembly. **Probe:** why not rerank the entire corpus for every query?

### 11. Query Rewriting
Query rewriting transforms an underspecified, conversational or poorly phrased query into a retrieval-friendly query. It can resolve references, expand acronyms or generate multiple subqueries. Preserve user intent and do not introduce unsupported assumptions; compare rewritten and original retrieval when needed. **Probe:** how do you prevent query rewriting from changing the meaning of a legal or compliance question?

### 12. HyDE
Hypothetical Document Embeddings (HyDE) generates a hypothetical answer/document from the query and embeds that generated text to retrieve similar real documents. It can bridge vocabulary mismatch but the hypothetical text may contain hallucinations. Treat it only as a retrieval aid; never present the hypothetical document as evidence. **Probe:** why must retrieved source documents, not the HyDE text, ground the final answer?

### 13. Contextual Retrieval
Contextual retrieval enriches a chunk with relevant document-level context before embedding or indexing—for example, its title, section path or a generated concise context prefix. This helps otherwise ambiguous fragments become retrievable. Preserve original source text and provenance; generated context must not alter the authoritative content. **Probe:** how can contextual prefixes improve recall and also introduce risk?

### 14. Parent-Child Chunking
Parent-child chunking indexes small child chunks for precise retrieval but fetches a larger parent section for answer context. This balances fine-grained matching with sufficient surrounding meaning. Maintain stable parent IDs, source offsets and permissions across both levels. **Probe:** what is the risk if a child chunk's ACL differs from its parent?

### 15. Document Parsing
Parsing extracts text, structure, tables, metadata and layout from PDFs, Office files, HTML, scans and other sources. OCR handles image-based text; layout-aware parsers preserve reading order and table relationships. Parsing quality is upstream of retrieval quality: bad extraction cannot be repaired reliably by a better embedding model. **Probe:** how would you ingest scanned invoices containing tables and handwritten notes?

### 16. Citations
Citations link generated claims to source documents and precise page, section or chunk references. Store provenance at ingestion and carry IDs through retrieval and context assembly. Validate that cited evidence actually supports the claim; a citation that merely exists is not proof of faithfulness. **Probe:** how do you stop the model inventing page numbers or citing a retrieved but irrelevant chunk?

### 17. GraphRAG
GraphRAG builds or uses entities and relationships extracted from a corpus, enabling retrieval across connected facts and multi-hop relationships. A graph may support entity-centric lookup, neighbourhood expansion and community-level summaries, often combined with vector/keyword search. Graph construction is expensive and extraction errors can propagate. **Probe:** when is a knowledge graph more useful than ordinary chunk retrieval?

### 18. Agentic RAG
Agentic RAG allows an agent to decide whether to retrieve, reformulate queries, call multiple data sources, inspect evidence or retrieve again. It can handle complex questions but adds latency, cost and non-determinism. Bound tool access, set iteration limits and evaluate the complete retrieval trajectory. **Probe:** when is agentic retrieval justified over a deterministic retrieve-rerank-generate pipeline?

### 19. Recall@k
Recall@k measures the fraction of all known relevant items that appear in the top k retrieved results. It answers whether retrieval finds relevant evidence, not whether it ranks it first or generates a correct answer. Use labelled query-document relevance sets to tune chunking, embedding and candidate count. **Probe:** why can high Recall@k coexist with poor answer quality?

### 20. MRR and nDCG
Mean Reciprocal Rank rewards the position of the first relevant result; normalized Discounted Cumulative Gain (nDCG) evaluates ranked results with graded relevance and position discounts. They complement recall by measuring ranking quality. Use consistent relevance labels and compare retrieval changes on a fixed evaluation set. **Probe:** when would nDCG tell you more than MRR?

## Organisation implementation sequence
1. Identify approved source systems, owners and data classification.
2. Extract documents with source IDs, timestamps, versions and ACLs.
3. Parse and normalize; quarantine failures and unsupported formats.
4. Chunk using document-aware rules; preserve offsets and parent relationships.
5. Embed and index; record embedding model/version and ingestion run.
6. At query time authenticate user, apply tenant/ACL filters, retrieve and rerank.
7. Assemble a token-budgeted context with source IDs.
8. Generate an answer with abstention rules and citations.
9. Validate citations and evaluate retrieval and answer quality separately.
10. Re-index changed/deleted documents and audit access.

## RAG troubleshooting matrix
- Relevant document absent: ingestion, parsing, chunking or index freshness issue.
- Relevant document exists but is not retrieved: embedding mismatch, query formulation, filters or candidate depth.
- Good evidence retrieved but answer is wrong: context assembly, prompt, model or generation issue.
- Answer correct but citation wrong: provenance mapping or citation validation issue.
- Unauthorized evidence appears: critical ACL design failure; block release and investigate.

## Interview drill
Design a secure RAG assistant for HR policies. Explain ingestion, chunk size, hybrid retrieval, reranking, employee-level ACLs, citations, deletion, evaluation metrics and how you would diagnose a wrong answer.
