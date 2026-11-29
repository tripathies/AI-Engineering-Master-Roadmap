# 01 — LLM Engineering Diagrams

## A. From prompt to generated answer

```mermaid
flowchart TD
 U[User message] --> P[Message assembly: system + history + context]
 P --> T[Tokenizer]
 T --> IDS[Token IDs]
 IDS --> EMB[Token embeddings + position information]
 EMB --> TR[Stacked Transformer layers]
 TR --> LOG[Output logits]
 LOG --> DEC[Decoding: temperature / top-p / constraints]
 DEC --> NEXT[Next token]
 NEXT --> STOP{Stop token or budget reached?}
 STOP -->|No| TR
 STOP -->|Yes| DETOK[Detokenize]
 DETOK --> RESP[Response]
```

## B. Transformer decoder block

```mermaid
flowchart TD
 X[Input hidden states] --> N1[Normalization]
 N1 --> QKV[Project Q / K / V]
 QKV --> ATT[Masked self-attention]
 ATT --> ADD1[Residual connection]
 X --> ADD1
 ADD1 --> N2[Normalization]
 N2 --> MLP[Feed-forward / MLP]
 MLP --> ADD2[Residual connection]
 ADD1 --> ADD2
 ADD2 --> OUT[Output hidden states]
```

## C. Adaptation decision

```mermaid
flowchart TD
 A[Observed model gap] --> B{What is missing?}
 B -->|Current / private facts| RAG[Use RAG and source evidence]
 B -->|Instruction clarity / format| PROMPT[Improve prompt / examples]
 B -->|Stable behaviour / task pattern| FT[Evaluate fine-tuning: LoRA / QLoRA]
 B -->|Serving size / latency / memory| OPT[Quantization / distillation / serving optimisation]
 RAG --> E[Evaluate against held-out dataset]
 PROMPT --> E
 FT --> E
 OPT --> E
 E --> D{Meets quality, safety, cost SLOs?}
 D -->|Yes| REL[Release]
 D -->|No| ROOT[Error analysis and iterate]
```

## D. Model hosting boundary

```mermaid
flowchart LR
 APP[Your AI application] --> API[Managed model API]
 APP --> CLOUD[Cloud model platform endpoint]
 APP --> SELF[Your inference endpoint]
 API --> VENDOR[Provider operates model serving]
 CLOUD --> PLATFORM[Platform operates managed deployment]
 SELF --> RT[You operate runtime + weights]
 RT --> GPU[VM / container / Kubernetes GPU nodes]
```

**Key distinction:** calling a managed API does not mean the model is deployed inside your application's container. In self-hosting, the inference runtime and model artefacts run on infrastructure you operate.
