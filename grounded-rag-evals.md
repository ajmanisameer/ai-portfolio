# Grounded RAG with evals

A retrieval-backed question-answering system over US federal and state tax publications.

## The problem

RAG answers in a regulated domain fail quietly. The answer reads confident and the number is wrong. For a tax question, a wrong figure is not a cosmetic bug, it is the whole product failing. The hard part is not retrieval, it is trust: never state a dollar amount, rate, or date that no current source backs, and know honestly how often the system is right.

## The pipeline

```mermaid
flowchart LR
    Q[Question] --> R[Hybrid retrieval<br/>dense + lexical, RRF]
    R --> J[Jurisdiction filter<br/>at query layer]
    J --> G[Answer generation]
    G --> V{Grounding guard<br/>every number checked<br/>against cited source}
    V -->|all grounded| OUT[Answer + citations]
    V -->|unsupported figure| RG[Regenerate once]
    RG --> V
    V -->|still unsupported| REF[Refuse]

    C[(Corpus: 160k+ chunks<br/>50+ jurisdictions<br/>pgvector + HNSW)] -.-> R
    E[[Held-out eval<br/>live-sourced ground truth<br/>5-axis judge + Wilson CI]] -.-> G
```

## What I built

- **Corpus:** 160k+ chunks across 50+ jurisdictions, ingested in disciplined waves, each wave frozen with a snapshot and an eval before the next.
- **Retrieval:** hybrid dense plus lexical, fused with reciprocal rank fusion, over Supabase pgvector with an HNSW cosine index, filtered by jurisdiction at the query layer.
- **Grounding guard:** a post-generation validator extracts every dollar, percent, and date claim in an answer and checks each against the cited sources. If a figure is not grounded, the system regenerates once, then refuses. It never ships an unsupported number.
- **Reranker:** added only if the data asked for it. Retrieval@5 held at baseline across every ingest wave, so no reranker was integrated. The decision was numeric, not a guess.

## How I measured it

- A **held-out eval set** with numeric ground truth sourced by live fetch against official government sites, never from model training data, locked by content hash, and never used in the development loop. Once an eval set leaks into the dev loop it stops measuring anything.
- **LLM-as-judge grading on five independent axes:** numeric correctness, citation, jurisdiction, tax year, and refusal appropriateness. A question passes only if all five pass.
- **Wilson confidence intervals** on the pass rate, because a small eval set cannot distinguish a 65% system from a 70% one, and pretending it can is how teams fool themselves.
- **Latency and refusal rate** tracked as their own gates, not folded into one number.

## A decision I can defend: model choice

I ran the same 200-question production eval against two models, scored on accuracy, p50 and p95 latency, and cost per query. The whole run cost under a dollar. The accuracy difference was inside the noise band. The cheaper model was about 5x cheaper per query but roughly a third slower at the median, and both failed the same latency and refusal gates, which told me the bottleneck was retrieval and corpus, not the model. So I kept the default model and spent the effort where the numbers pointed.

## What failed, and what I changed

An external audit found that state-tax answers were failing at the query layer regardless of how good the corpus was. A score-scale bug let the wrong passages outrank the right ones. A plumbing gap dropped jurisdiction from citations and forced false refusals. A lexical search arm returned nothing for most real queries. The lesson that stuck: ingest quality is invisible if the query layer is broken, and only an honest eval with correctness grading surfaces it. I rebuilt the measurement first, then fixed the query layer against it.

## Stack

Next.js, Supabase (pgvector), Vercel AI SDK and AI Gateway, Gemini embeddings. TypeScript throughout.

---

*Client and proprietary corpus details are omitted. The source publications are public government documents; the architecture and evaluation methodology are my own.*
