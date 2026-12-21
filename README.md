# Sameer Ajmani, AI engineering work

I build and ship production AI systems: LLM agents, RAG, and the evals that keep them honest. Below are sanitized write-ups of real systems I built, the architecture and the decisions behind them, with client and proprietary details left out.

## Case studies

- [Grounded RAG with evals](grounded-rag-evals.md): a retrieval system over US tax publications with a citation guardrail that refuses rather than hallucinate a figure, a held-out eval with live-sourced ground truth, and a model A/B scored on accuracy, latency, and cost.
- [One RAG engine, many domains](rag-platform.md): a single retrieval engine and vector store powering an education academy and domain copilots across tax, Medicare, and Social Security.

## Open source

- [rag-eval-kit](https://github.com/ajmanisameer/rag-eval-kit): a grounding checker and an eval harness. The generic, runnable version of the guardrail and measurement ideas in the case studies.

## Also in production

- EstateEngine: a voice AI agent for Dubai real-estate agencies. It calls and WhatsApps the buyer enquiries an agency never reached, qualifies each against the agency's checklist, answers project questions from an approved knowledge base, and books qualified buyers into agents' calendars. Compliance is enforced in the database with a per-call audit trail.

[linkedin.com/in/sameerajmani](https://www.linkedin.com/in/sameerajmani)
