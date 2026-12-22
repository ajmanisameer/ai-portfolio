# Sameer Ajmani, AI engineering work

I build and ship production AI systems: LLM agents, RAG, and the evals that keep them honest. Below are sanitized write-ups of real systems I built, the architecture and the decisions behind them, with client and proprietary details left out. Each one has an architecture diagram and the reasoning, not just a list of tools.

## Case studies

- [EstateEngine: a voice agent that qualifies and books](estateengine.md): a voice and WhatsApp AI agent for Dubai real-estate agencies. It works unreached enquiries across a dual voice-and-messaging layer, detects intent and qualifies each caller against the agency's own checklist, answers only from a grounded knowledge base, keeps per-contact memory across channels, and books vetted buyers into agents' calendars. Consent, calling hours, recording and AI disclosure are enforced in code with a per-call audit trail, not left to the prompt.
- [Grounded RAG with evals](grounded-rag-evals.md): a retrieval system over US tax publications with a citation guardrail that refuses rather than hallucinate a figure, a held-out eval with live-sourced ground truth, and a model A/B scored on accuracy, latency, and cost.
- [One RAG engine, many domains](rag-platform.md): a single retrieval engine and vector store powering an education academy and domain copilots across tax, Medicare, and Social Security, isolated at the query layer so adding a domain is a corpus and a filter, not a fork.

## Open source

- [rag-grounding-mcp](https://github.com/ajmanisameer/rag-grounding-mcp): an MCP server for retrieval with a deterministic grounding gate that refuses to ship a number no source backs.
- [rag-eval-kit](https://github.com/ajmanisameer/rag-eval-kit): a grounding checker and an eval harness. The generic, runnable version of the guardrail and measurement ideas in the case studies.

[linkedin.com/in/sameerajmani](https://www.linkedin.com/in/sameerajmani)
