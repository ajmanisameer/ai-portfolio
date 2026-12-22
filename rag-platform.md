# One RAG engine, many domains

## The idea

Most RAG products are built once, for one corpus. I wanted the opposite: a single retrieval engine that generalizes across domains by swapping the corpus, not rewriting the code.

## The shape of it

```mermaid
flowchart TD
    T[Tax copilot] --> ENG
    M[Medicare copilot] --> ENG
    S[Social Security copilot] --> ENG
    A[Finance-education academy] --> ENG

    subgraph ENG[One retrieval engine]
      Q[Query] --> ISO[Isolation filter<br/>track + country] --> RET[Semantic retrieval]
    end

    RET --> STORE[(Shared vector store<br/>Supabase / pgvector<br/>one corpus per domain)]
    EVAL[[Retrieval-eval harness<br/>source, scores, gap per question]] -.-> RET
```

## What I built

One retrieval engine and one vector store behind:

- a finance-education academy with hundreds of lessons, and
- grounded question-answering copilots for separate domains: tax, Medicare, and Social Security.

Each copilot is the same engine pointed at a different corpus, isolated at the retrieval layer by a track and country filter so there is zero cross-domain leakage. Adding a domain means ingesting a corpus and setting a filter, not forking the system.

## Retrieval quality as a first-class concern

- A **retrieval-eval harness** compares approaches per question: which source won, the similarity scores, and the gap between them, so a retrieval change is judged on data, not feel.
- Semantic search over the lesson corpus, with the reference corpus retrievable in parallel.
- A **bilingual content pipeline** so lessons and answers hold up across languages.

## Why it matters

The expensive part of RAG is not wiring a model to a database, that takes an afternoon. The expensive part is making retrieval trustworthy, and making the whole thing reusable so the second and third domain are cheap to add. This platform is the proof the engine holds up when you change the problem underneath it.

## Stack

Next.js, Supabase (pgvector), Gemini, Anthropic SDK. Shared vector store with query-layer isolation.

---

*Client and proprietary details are omitted; the architecture is my own.*
