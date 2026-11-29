# AI Engineering Master Roadmap (2027)

A structured, engineering-first curriculum for designing, building, evaluating, deploying, and governing production AI systems.

> **Learning standard:** every concept is taught beyond its definition. Each study note covers the problem it solves, internal mechanics, architecture and data flow, enterprise usage, implementation choices, failure modes, trade-offs, related concepts, and interview follow-ups.

## The eight core engineering domains

| # | Domain | Outcome |
|---|---|---|
| 01 | [LLM Engineering](docs/01-llm-engineering.md) | Understand model behaviour, inference, prompting, adaptation and model selection. |
| 02 | [Backend Engineering](docs/02-backend-engineering.md) | Build reliable APIs, data services and asynchronous application backends. |
| 03 | [RAG Engineering](docs/03-rag-engineering.md) | Build grounded knowledge systems with ingestion, retrieval and advanced RAG. |
| 04 | [AI Agents Engineering](docs/04-ai-agents-engineering.md) | Build tool-using, stateful, multi-step and multi-agent workflows. |
| 05 | [AI System Design](docs/05-ai-system-design.md) | Design scalable inference systems with controlled latency, throughput and cost. |
| 06 | [AI Evaluation Engineering](docs/06-ai-evaluation-engineering.md) | Measure quality, safety and operational behaviour; improve with evidence. |
| 07 | [Deployment and MLOps](docs/07-deployment-and-mlops.md) | Package, release, scale, monitor and roll back production AI workloads. |
| 08 | [AI Security and Governance](docs/08-ai-security-and-governance.md) | Protect data, models, tools, users and enterprise operations. |

## Architecture diagrams

GitHub renders the editable Mermaid diagrams in the [`diagrams/`](diagrams/README.md) index. The set includes one diagram page for every domain, all seven RAG patterns, a deployment decision tree, an AI gateway, evaluation lifecycle, security boundaries and a cross-cloud reference architecture.

## Engineering synthesis

- [09 — How all eight domains connect](docs/09-how-domains-connect.md)
- [10 — Practical projects](docs/10-practical-projects.md)
- [Exact 160-concept register and coverage rules](docs/00-master-syllabus.md)
- [Comprehensive study checklist, mastery gates and project sign-offs](docs/11-study-checklist.md)

## How to study each concept

For every numbered concept, prepare to explain:

1. **Definition:** what it is, in precise technical language.
2. **Problem and purpose:** what breaks or becomes expensive without it.
3. **Mechanism:** step-by-step internal working, inputs, outputs and state.
4. **Architecture:** where it sits in the system and what it talks to.
5. **Enterprise use:** a realistic organisation workflow, ownership and constraints.
6. **Implementation:** common libraries, cloud services, APIs, configuration and code patterns.
7. **Decision criteria:** when to choose it, alternatives, trade-offs and anti-patterns.
8. **Failure and operations:** edge cases, observability, recovery and security.
9. **Relationships:** upstream/downstream concepts and dependencies.
10. **Interview readiness:** direct questions, follow-up questions and scenario answers.

## Important scope notes

- The original seven visible roadmap screenshots provide the exact 20-item lists for LLM, Backend, RAG, Agents, System Design, Evaluation and Deployment. The Security list is preserved from the previously supplied Security screenshot extraction.
- **Uplift analysis** is included as an important evaluation/experimentation extension. It is not one of the 20 visible Evals screenshot entries; it must not be misrepresented as an original screenshot item.
- LIME and SHAP, drift analysis, and related explainability/monitoring extensions are supplemental topics, not replacements for the original 160 concepts.
- The curriculum is a learning roadmap, not a claim that one vendor, framework or deployment target is always best.

## Suggested learning sequence

Backend foundations → LLM Engineering → RAG Engineering → Agent Engineering → AI System Design → Evaluation Engineering → Deployment/MLOps → Security/Governance → integrated projects.

The eight domains are the syllabus structure; the learning sequence follows engineering dependencies.

## Repository status

The repository is being built in layers: source-faithful concept register first, then deep study notes, diagrams, implementation labs, interview questions and project acceptance criteria. Contributions should preserve original topic names and mark any additions as extensions.
