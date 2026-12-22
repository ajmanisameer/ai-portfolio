# EstateEngine: a voice agent that qualifies and books

A voice and messaging AI agent for Dubai real-estate agencies. It works the enquiries a sales team never got back to, qualifies each against the agency's own bar, answers only from facts the agency approved, and books the real buyers into an agent's calendar. Compliantly, at volume.

## The problem

Agencies pay to generate buyer enquiries, then the team runs out of hours and most of those enquiries go cold. The still-live ones are buried among dead numbers and window shoppers, and they are indistinguishable from the rest until someone actually talks to them. A human cannot call five hundred old enquiries today. The job is to reach them fast, work out which ones are real against the agency's own criteria, and get those onto an agent's calendar. Doing that by phone, inside the rules, across hundreds of leads, is the hard part.

## System at a glance

```mermaid
flowchart TD
    A[Agency enquiry list<br/>unreached leads] --> B{Eligibility gate<br/>consent + Dubai hours}
    B -->|on stop-list or<br/>outside window| X[Held, never contacted]
    B -->|contactable| C{Channel router}

    C --> V[Voice call<br/>Retell telephony]
    C --> W[WhatsApp<br/>Meta Business API]

    V --> D[Intent detection]
    W --> D

    subgraph BRAIN[Conversational layer]
      D --> E[Knowledge base<br/>grounded lookup]
      E --> F[Qualify against<br/>agency checklist]
    end

    F -->|passes| G[Book into<br/>agent calendar]
    F -->|project question| E
    F -->|not now| H[Scheduled<br/>follow-up]
    F -->|remove me or stop| I[Suppress across<br/>both channels]

    STORE[(Memory + state<br/>Supabase / Postgres)]
    D -.-> STORE
    F -.-> STORE
    G -.-> STORE
    H -.-> STORE
    I -.-> STORE

    COMP[[Compliance + audit layer<br/>recording, AI disclosure, per-call trail]]
    COMP -.- B
    COMP -.- V
    COMP -.- W
    COMP -.- I
```

Four layers do the work: a gate that decides who can be contacted and when, a dual channel that reaches them by voice or WhatsApp, a conversational layer that holds the call and decides what happens next, and a store that remembers every contact and records every action. Compliance is not a layer you can skip past. It wraps all of them.

## The dual communication layer

Two channels, one contact. Voice runs over telephony through Retell, which handles the real-time audio loop. Messaging runs through the Meta WhatsApp Business API. The same contact can be called and, if they do not pick up or ask to move to text, continued on WhatsApp without losing the thread, because channel is a property of the conversation, not a separate system bolted on the side.

Voice is the hard channel and it drives most of the design. A phone call is real time with a latency budget: the gap between the caller finishing a sentence and the agent answering has to feel human, which bounds how much work you can do between turns. The caller talks over the agent, so barge-in has to interrupt cleanly instead of plowing through a scripted line. Speech recognition mishears budgets, areas, and names, so the agent confirms the facts that decide the outcome rather than trusting the first transcription. None of that is prompt wording. It is the orchestration around the model, and it is where a voice agent is actually won or lost.

The funnel is not one script. Off-plan, secondary, and a combination of the two are different buyers with different questions and a different bar. An off-plan enquiry turns on payment plan and handover, a secondary buyer turns on a ready unit and price, and the qualification for each reflects that. The agent runs the funnel that matches the enquiry, not a single generic flow pointed at everyone.

## The conversational layer: a bounded brain, not a loose agent

The language model is the part that understands and speaks. It is deliberately not the part that decides what is allowed to happen. The model owns natural language. The server around it owns the control flow, the lookups, and every action with a consequence.

Intent detection runs on top of that. The agent is continuously classifying what the caller is actually doing: still interested, not the right time, asking a project question, wanting a human, or asking to be removed. That classification routes a state machine. A question goes to the knowledge base, a callback request goes to scheduling, a removal request goes to suppression. Behaviour is a function of detected intent, so the call does not hinge on the model choosing to do the right thing from the middle of a long instruction.

The agent holds a consistent persona per agency, so every call sounds like the same brand rather than a different assistant each time, and it answers only from an approved, current knowledge base. During a call it looks up the facts that matter, price, payment plan, handover, and speaks only those. Anything it cannot ground, it does not guess, it hands to a human. That is the same instinct as a citation guardrail in RAG, applied live on a phone call where there is no second chance to retract a wrong number once it has been said out loud.

## Memory and state

A contact is not a single call. The system keeps per-contact memory across channels and across attempts, so a WhatsApp follow-up knows the call happened and where it left off, and a second attempt does not start from zero. Each conversation carries its own state through the funnel, and that state, not the raw transcript, is what the next contact reads.

All of it lives in Postgres through Supabase: the contacts, their consent status, where each one sits in the funnel, the booking, and a per-call record. Structured state in a real database, rather than a pile of conversation history re-read by a model each time, is what makes the behaviour inspectable and the compliance checks enforceable.

## The decision that defines it: compliance in code, not in the prompt

A prompt can be jailbroken and it drifts. Rules that carry legal weight cannot live there. So the obligations that matter are enforced structurally, in the database and the server, with a per-call audit trail.

- Only contactable enquiries are ever dialled. A "remove me" on a call or a "stop" on WhatsApp is final across both channels, and it is checked before anything sends, not promised in an instruction.
- Calls run only inside the allowed Dubai window. The calling-window state gates every dial.
- Every call is recorded and says so, and the agent discloses that it is AI when asked.
- The agency's vetting criteria are structured data the system evaluates against, a checklist, not a paragraph the model is asked to keep in mind.

Every line the agent speaks is editable. The behaviour that carries obligations is not. The model handles language, the code handles the rules. That separation is the whole design, and it is what lets an agency put its own number and its own name behind the thing.

## How it is built to be trusted

Grounded by design: the agent can only state facts the agency approved and that are still current, and it escalates instead of guessing when nothing matches. Safe by construction: anything that dials, writes, or books is explicit and reviewable, because an autonomous system that contacts real people has to be gated, not trusted to behave. Tested like something that talks to real people: scenario and transcript tests over the conversation flow, plus unit, end-to-end, visual, and accessibility coverage behind a CI gate that blocks a merge on failure.

## Stack

Next.js, TypeScript, React, Supabase (PostgreSQL), Vercel. Retell for real-time voice, the Meta WhatsApp Business API for messaging, Anthropic for the language layer. Vitest and Playwright for unit, end-to-end, visual, and accessibility tests behind a gated CI.

---

*Client and proprietary details are omitted: exact prompts, vetting thresholds, and funnel logic stay out. The architecture and engineering decisions are my own.*
