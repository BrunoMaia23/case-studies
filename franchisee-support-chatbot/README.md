[Leia em português](README.pt-br.md)

# Franchisee support bot

Conversation, handoff and delivery logic for a franchisee support bot, built in PostgreSQL with a low-code tool as a thin adapter. Its main subjects: writes to external systems that can time out after taking effect, bot-versus-human races, and a test environment that cannot reach production by construction.

Jump to: [a write that times out after taking effect](#a-a-write-can-time-out-after-it-has-taken-effect) · [bot versus human race](#b-the-bot-must-never-speak-after-a-human-takes-over) · [a test environment that cannot reach production](#c-proving-the-test-environment-cannot-reach-production-real-people-or-paid-apis)

> **Status: internal homologation build (pre-production), shown in an internal demo.**
> - Channel and ticketing system: simulated inside the stack; no tested adapter for a real channel.
> - Language model: none called; the hook is a stub and AI is off by configuration.
> - Usage: never used by real franchisees; the pilot was never enabled.
> - Authorship and evidence: code, tests and documents were written by an AI pair engineer under my direction ([how I work with AI](https://github.com/BrunoMaia23/BrunoMaia23/tree/main/how-i-work-with-ai)); results are as reported by the project documents, not re-run for this text.
> - Private code of a Brazilian restaurant-franchise company where I work as an independent contractor. This text was written for publication: identifiers, vendors and business figures are omitted.

**Code:** private; this page is the only public artifact. Nothing here can be cloned or run.

## What it does

A franchisee writes to a support number. The bot identifies the person and the store from the phone number, groups consecutive messages, confirms a summary, then opens a ticket or appends to an open one.
It relays the support team's public replies and goes silent once a human takeover is recorded.
The team works from an operator panel: take over, reply, reconcile uncertain writes, resolve and close.

## Architecture

```mermaid
flowchart LR
  CH["Messaging channel<br/>(simulated in this build)"] -->|webhook| AD["Channel adapter<br/>(low-code workflow)"]
  AD -->|versioned canonical event| IN
  subgraph PG["PostgreSQL: the domain"]
    IN["Durable inbox<br/>(dedup by event id)"] --> DOM["State machines:<br/>conversation, control, ticket"]
    DOM --> OB["Transactional outbox"]
  end
  OB --> DI["Dispatcher<br/>(scheduled workflow)"]
  DI -->|effect gate| CH
  DI -->|effect gate| TK["Ticketing API<br/>(simulated in this build)"]
  PO["Poller<br/>(checkpoint + overlap)"] -->|reads through the effect gate| TK
  PO --> DOM
  DOM --> PA["Operator panel"]
  PA -->|take over, reply, reconcile| DOM
```

**Thin adapter, fat database.**

Business rules live in PostgreSQL; the low-code tool only receives webhooks, maps them to a versioned canonical event, calls SQL functions and makes HTTP calls. State change and intent to send commit in one transaction. A new channel should need only a new adapter (untested: no adapter for a real channel has been tested). Workflow definitions are generated from code, never edited by hand.

## My role

The project documents record the split this way: I decided (scope, the safety gates, and the authorisation of a real-write validation on a test record); the AI pair engineer built. I set the acceptance criteria and asked for evidence before accepting a result.

## Three hard problems

### (a) A write can time out after it has taken effect

**Problem.** The bot cannot assume the external write is idempotent, so a blind retry after a timeout can open a duplicate ticket.

**Design.** Transactional outbox with an explicit INDETERMINATE status and a visible reference marker on every ticket and bot comment. A server error on a ticket write triggers a read-back; the item is resent only if the marker is missing. After a timeout or a crash mid-send nothing is retried automatically: an operator asks for a read-back. Channel messages cannot be read back, so a person decides.

```mermaid
stateDiagram-v2
  state "Read-back (a phase of the row)" as ReadBack
  [*] --> Queued : intent committed with the state change
  Queued --> Sending : claimed under the conversation lock
  Queued --> Cancelled : a human took over
  Sending --> Sent : accepted
  Sending --> Queued : throttled or channel server error, retry with backoff and jitter
  Sending --> Rejected : refused (4xx), or attempt limit on throttling / channel errors
  Sending --> ReadBack : server error on a ticket write
  Sending --> Indeterminate : timeout, network error, expired claim lease, or ticket write at the attempt limit after server errors
  ReadBack --> Sent : marker found
  ReadBack --> Queued : automatic check, marker not found
  ReadBack --> Indeterminate : operator check found nothing, or the check keeps failing
  Indeterminate --> ReadBack : operator asks for a check
  Indeterminate --> Queued : operator reprocess (ticket: only after a check found nothing; channel: operator decides)
  Rejected --> Queued : operator reprocess
```

**Tested by.** The simulator injects throttling, server errors, and timeouts that fire either before or after the write takes effect; the cases assert exactly one ticket and no blind retry (simulator only).

### (b) The bot must never speak after a human takes over

**Problem.** A takeover and an automatic reply can be decided at the same instant; restarts and timers must never hand control back.

**Design.** Takeover and dispatch are serialised on one conversation row lock. Each change of control increments a version counter, stored on queued outputs and re-checked at claim time; stale automatic outputs are cancelled. Only an explicit operator action returns control. An output already in flight cannot be recalled; the audit log marks it as sent during the handoff.

**Tested by.** One case holds a takeover transaction open and asserts that nothing is dispatched until it commits. Another runs repeated real two-thread races and asserts, through a global decision sequence, that no dispatch decision follows a takeover. A third restarts the workflow container and asserts that the silence survives.

### (c) Proving the test environment cannot reach production, real people or paid APIs

**Problem.** "We only point it at the simulator" is a convention, not a proof.

**Design.** The workflow engine and the database run on a container network with no route out; the gateway publishes only the panel and a health endpoint, on loopback. Every destination used by the dispatcher and the poller comes from one SQL gate, reads included: it allows a short list of internal destinations and refuses everything when a required setting is missing or a safety flag is off its safe value. No credential for any real external system exists in the stack.

**Tested by.** Cases try to reach public hosts from inside the containers, set unsafe configuration or an external address, scan the exported workflows for secrets, AI nodes and external destinations, and assert at the end that only the simulator received calls.

## More design notes

- **Identity from Brazilian phone numbers.** One shared normaliser tells the country code from an identical area code by length, never invents an area code and returns typed rejection reasons; numbers match when equal or differing only by the mobile ninth digit. Person, store and phone are many-to-many, and ambiguity goes to a validated store choice or to human triage.
- **Registry sync as an atomic snapshot.** Rejected, keeping the previous snapshot, when the load is incomplete, empty or shrinks sharply; a stale registry blocks ticket opening.
- **Replies by checkpointed polling.** An overlap window, stable event keys, a checkpoint that advances only after persistence, and fail-closed handling of private notes: when in doubt, a comment is not relayed.

## Testing low-code

The logic is callable as SQL functions, time comes from a clock table the tests can set, and schedulers can be switched off so that tests fire the dispatcher and the poller themselves. A standard-library Python harness drives the real workflows; one case restarts the workflow container for real.

The harness file defines more than 80 automated cases; many drive the real workflows end to end, others call the SQL functions directly. The project documents record that the first full run did not pass: some failures were product defects, others were wrong test assumptions; both were fixed, and the documents then record all cases passing on a stack rebuilt from scratch. An acceptance matrix marks each requirement as verified or simulated only, and records what was only reported or not tested.

## Guardrails before any model

The constraints were built and tested before any model was connected. Message text is always data. A future model may only propose a subject and a confidence, through a validator that accepts exactly those two fields, with the subject from an allow-list; anything else falls back to deterministic rules. A test swaps the stub for a malicious suggestion with extra fields (another store, a "close" action) and asserts that it is discarded. Identity, routing, writes, closing and transfer are always decided by code.

## Independent AI review

Two reviewer subagents (QA and security) read the code only, with no access to the server and no prior conclusion, and produced about 40 findings. The critical and high ones were fixed, each with a test; the rest were fixed or written down as limits. The review record itself says it does not prove the absence of defects.

## Limits of this build

- No real traffic; real writes to the ticketing system were validated only on test records, and most behaviour of the real API is simulated.
- A reply written directly in the ticketing system is seen only at the next polling cycle; an automatic message accepted in that window cannot be recalled.
- No load test: latency was measured one conversation at a time.
- No CI: the suite is run by hand.
- No prompts, no evaluation set and no measured token cost. The evaluation project in the [roadmap](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/ROADMAP.md) exists to close that gap.

---

More: [franchise data platform case study](../franchise-data-platform/README.md) · [how I work with AI](https://github.com/BrunoMaia23/BrunoMaia23/tree/main/how-i-work-with-ai)
