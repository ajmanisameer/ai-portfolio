# EstateEngine: a voice agent that qualifies and books

A voice AI agent for Dubai real-estate agencies.

## The problem

Agencies pay to generate buyer enquiries, then their teams run out of time and most of those enquiries go cold. The still-live ones are buried among dead numbers and window-shoppers. Reaching them quickly, qualifying them against the agency's own bar, and getting the real ones onto an agent's calendar is the whole job. Doing it by phone, compliantly, at volume, is the hard part.

## What I built

A voice agent that calls and WhatsApps an agency's unreached enquiries, from the agency's own number, inside Dubai calling hours. It qualifies each against the agency's written checklist, answers project questions from an approved knowledge base, and books the ones that pass into agents' calendars.

- Real-time voice over telephony (Retell), with WhatsApp as the second channel.
- A per-agency knowledge base: during a call the agent looks up approved, current facts (price, payment plan, handover) and speaks only those. Anything it cannot ground, it hands to a human.
- Qualification against a structured checklist, not vibes: identity, still actively looking, area and budget fit, timeline, and a specific callback time with a named agent.
- Booking straight into the agent's availability, with a calendar invite.

## The decision that defines it: compliance in code, not in the prompt

A prompt can be jailbroken, and it drifts. Rules with legal weight cannot live there. So the obligations that matter are enforced structurally, in the database and the server, with a per-call audit trail:

- Only contactable enquiries are ever dialled. A "remove me" on a call or "stop" on WhatsApp is final across both channels, and it is checked before anything sends.
- Calls run only inside the allowed Dubai window. The calling-window state gates every dial.
- Every call is recorded and says so, and the agent discloses that it is AI when asked.

Every line the agent speaks is editable. The behaviour that carries obligations is not. That separation is the point: the model handles language, the code handles the rules.

## How it is built to be trusted

- Grounded by design: the agent can only state facts the agency approved and that are still current. If nothing matches, it escalates instead of guessing. It is the same instinct as a citation guardrail in RAG, applied to a live phone call.
- Safe by construction: anything that dials or writes is explicit and reviewable. An autonomous system that contacts real people has to be gated, not trusted to behave.

## Stack

Next.js, TypeScript, React, Supabase (PostgreSQL), Vercel. Retell for voice, Anthropic for the language layer, WhatsApp Business. Heavy test coverage with Vitest and Playwright (unit, end-to-end, visual, accessibility) behind a gated CI that blocks merges on failure.

---

*Client and proprietary details are omitted. The architecture and engineering decisions are my own.*
