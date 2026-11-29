# 01 — LLM Engineering

## Outcome
Understand what a language model computes, how inference consumes tokens and memory, how prompts shape behaviour, how models are adapted, and how to choose between model families.

## Architecture: from text to generated response

```mermaid
flowchart LR
 A[User / system input] --> B[Tokenizer]
 B --> C[Token IDs]
 C --> D[Embedding + positional information]
 D --> E[Transformer layers]
 E --> F[Logits]
 F --> G[Sampling / decoding]
 G --> H[Generated token]
 H -->|repeat until stop| D
 H --> I[Detokenizer]
 I --> J[Response]
```

Training creates model parameters; inference uses those parameters to predict the next token repeatedly. Prompting changes the conditioning context. Fine-tuning changes model weights. Retrieval supplies external evidence at inference time.

## The 20 concepts — definition, mechanics and engineering use

### 1. Tokenization
A tokenizer converts text, code or multimodal payloads into model-specific token IDs. Tokens are not necessarily words: a word may be one token or several, and whitespace/punctuation can affect token boundaries. The model processes token IDs, not raw human-readable strings. In production, tokenization determines context-window consumption, truncation risk, latency and billable input/output usage. Inspect token counts before sending large prompts and reserve room for output. **Interview probe:** why can two equally long sentences have different token counts?

### 2. Transformer Architecture
A Transformer is a neural-network architecture built around attention and feed-forward blocks, with residual connections and normalization. In a decoder-only LLM, tokens are processed using causal attention so a position cannot attend to future tokens. Stacked layers repeatedly transform token representations before a vocabulary projection produces next-token scores. Organisations use this architecture through hosted APIs or self-hosted inference engines; application engineers usually configure and serve models rather than train a foundation model from scratch. **Probe:** trace one input token through embedding, attention, MLP and output logits.

### 3. Self-Attention
Self-attention lets each token build a contextual representation by weighting information from other permitted tokens. Queries, keys and values are projected from hidden states; scaled query-key similarity produces attention weights, which combine values. Causal masking prevents a decoder from seeing future tokens. Attention enables context-sensitive interpretation but its compute and memory costs grow with sequence length. **Probe:** explain Q, K and V, causal masking, and why long contexts are expensive.

### 4. Context Windows
The context window is the maximum token budget the model can process in one request, including system instructions, conversation history, retrieved passages, tool results and sometimes reserved output. A large context window does not guarantee that every detail will be used accurately. Applications need token budgeting, relevance filtering, summarization and truncation policies. **Probe:** what happens when the assembled prompt plus output allowance exceeds the context limit?

### 5. KV Cache
The key-value cache stores attention keys and values for previously processed tokens so autoregressive generation does not recompute them at every new token. It reduces repeated computation during decoding but consumes accelerator memory and grows with sequence length, layers, heads and concurrent sequences. It is central to serving throughput, prefix reuse and memory planning. **Probe:** why does KV cache improve decode speed but constrain concurrency?

### 6. Temperature and Top-p
Temperature scales logits before sampling: lower values make selection more concentrated; higher values increase diversity. Top-p (nucleus sampling) restricts candidates to the smallest set whose cumulative probability reaches p. These are decoding controls, not ways to increase model knowledge. Use lower randomness for extraction or constrained answers and tune empirically for creative tasks. **Probe:** why can temperature zero still fail to guarantee factual correctness?

### 7. System Prompts
A system prompt establishes high-priority behavioural instructions, role, constraints and response format for an application. It is combined with user content and tool/context messages according to the model's message protocol. Treat it as configuration, not a security boundary: malicious user or retrieved text may attempt to override it. Version, test and review system prompts like code. **Probe:** why is “ignore all previous instructions” not a reliable security control?

### 8. Few-shot Prompting
Few-shot prompting supplies representative input-output examples in the prompt so the model can infer the desired task pattern without changing weights. Example quality, diversity and ordering matter; examples also consume context tokens. Enterprises use it for classification, extraction, tone and domain-specific formatting when a small number of examples is sufficient. **Probe:** when would you prefer few-shot prompting over fine-tuning?

### 9. Chain of Thought
Chain-of-thought refers to intermediate reasoning steps used by some prompting and reasoning approaches. In application design, request concise justifications, verifiable steps or structured evidence rather than depending on disclosure of hidden internal reasoning. Validate the final answer independently; a plausible explanation can still be wrong. **Probe:** how would you evaluate a multi-step answer without relying on private reasoning traces?

### 10. Reasoning Models
Reasoning-oriented models allocate additional computation or internal deliberation to solve complex tasks, often trading latency and cost for better performance on selected reasoning benchmarks. They may expose different controls and may not support the same prompt patterns as general chat models. Select them for tasks where measured reasoning gains justify the extra cost. **Probe:** how would you route only difficult requests to a reasoning model?

### 11. Structured Outputs
Structured output constrains a response to a schema, commonly JSON with required fields, types and enumerations. Schema-constrained decoding or provider-side validation reduces parsing ambiguity, but semantic validation is still required. In enterprise systems, validate the payload, reject unknown fields where appropriate, and never execute an action merely because valid JSON was returned. **Probe:** distinguish syntactic schema validity from business-rule validity.

### 12. Prompt Caching
Prompt caching reuses computation for repeated prompt prefixes or provider-recognized cached content. It can reduce latency and input cost when stable instructions or shared context recur. Cache eligibility, minimum prefix size, retention and pricing differ by provider. Keep stable content before variable content where the provider's cache semantics reward prefix reuse. **Probe:** why can inserting a timestamp near the beginning defeat prefix cache reuse?

### 13. Token Pricing
Token pricing charges for input, output and sometimes cached tokens, image/audio tokens or other modalities. Output tokens are often priced differently from input tokens. Estimate cost per request from observed token distributions, not only average prompt size; include retries, tool calls and failed requests. **Probe:** calculate monthly spend from requests/day, average input/output tokens and per-million-token rates.

### 14. Hallucinations
A hallucination is generated content that is unsupported, fabricated or factually incorrect. It can arise from missing knowledge, ambiguous prompts, weak retrieval, conflicting context or probabilistic generation. Mitigate with source grounding, calibrated refusal, structured validation, retrieval quality, tool verification and evaluation. Do not assume a confident tone indicates correctness. **Probe:** distinguish a retrieval failure from a generation failure.

### 15. Multimodal Inputs
Multimodal models accept combinations of text, images, audio or video and map them into internal representations. An image may be split into patches/crops; audio may be processed as tokens or through speech encoders; video may be sampled into frames with timestamps. Production systems must account for payload limits, preprocessing, privacy, latency and modality-specific evaluation. **Probe:** how would you process a long video without sending every frame?

### 16. Fine-tuning with LoRA
Fine-tuning updates a pretrained model for a target task or style. LoRA freezes most base weights and learns small low-rank adapter matrices injected into selected layers, reducing trainable parameters and storage. Use it when examples show a persistent behaviour gap that prompting or RAG cannot solve economically. Build a clean train/validation/test split and check for leakage. **Probe:** what does LoRA change, and what remains frozen?

### 17. QLoRA
QLoRA combines a quantized frozen base model with trainable LoRA adapters, reducing GPU memory requirements during fine-tuning. Quantization settings, compute precision and adapter configuration affect memory and quality. It makes adaptation of larger models more accessible but does not eliminate the need for suitable GPU memory, data quality or evaluation. **Probe:** compare LoRA and QLoRA in memory use and training setup.

### 18. Quantization
Quantization represents weights and sometimes activations with lower precision (for example, 8-bit or 4-bit) to reduce memory and often improve inference efficiency. It can introduce accuracy loss, especially on sensitive tasks or poorly supported hardware kernels. Evaluate quality, tokens/sec, memory and batch capacity on the target hardware. **Probe:** why is a 4-bit model not automatically four times faster?

### 19. Distillation
Distillation trains a smaller student model to reproduce useful behaviour from a larger teacher, using teacher outputs, labels or intermediate signals. It can lower serving cost and latency for stable, bounded tasks. The student may lose rare capabilities and must be evaluated on the target distribution and safety cases. **Probe:** when is distillation preferable to routing every request to a large model?

### 20. Open vs Closed Models
Closed models are accessed through a provider-managed API; weights and serving internals are generally not under customer control. Open-weight models allow customers to inspect, adapt and self-host weights subject to the model licence. Compare quality, data residency, governance, latency, customisation, operational burden, hardware cost and exit strategy. “Open-weight” does not necessarily mean unrestricted open-source licensing. **Probe:** choose a deployment approach for sensitive enterprise data and justify the trade-offs.

## Enterprise model-selection decision

- **Managed foundation-model API:** fastest route to production; provider manages model hosting and much of the scaling. Validate data-processing terms, region, retention, quotas, model lifecycle and cost.
- **Cloud model platform/catalogue:** useful when enterprise identity, private networking, governance, billing and model choice should integrate with an existing cloud estate. The platform still calls provider-hosted models; it is not the same as self-hosting.
- **Self-hosted open-weight model:** choose when control, custom weights, predictable high-volume economics or deployment constraints justify owning GPU capacity, serving, patching, scaling and reliability.
- **Hybrid routing:** use different model classes for simple, complex, sensitive and high-volume tasks; add explicit fallbacks and evaluation gates.

## Common failure modes
Token overflow; prompt injection mistaken for instruction hierarchy; poor few-shot examples; unstable sampling; unsupported structured fields; KV-cache memory exhaustion; quantization quality regression; training/test leakage; and choosing a model by benchmark score without testing the organisation's task.

## Interview drill
1. Explain the complete next-token generation path.
2. Compare prompting, RAG, LoRA fine-tuning and distillation.
3. Explain why context length affects both cost and serving capacity.
4. Design a model-routing policy for a high-volume enterprise assistant.
5. Describe how you would benchmark a quantized model before release.
