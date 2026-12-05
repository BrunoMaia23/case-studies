[Leia em português](README.pt-br.md)

# Franchise data platform

> Private code of a Brazilian restaurant-franchise company where I work as an independent contractor. This text was written for publication: identifiers and business figures are omitted and counts are rounded. The platform and this write-up were built with an AI pair engineer and multi-agent workflows: [how I work with AI](https://github.com/BrunoMaia23/BrunoMaia23/tree/main/how-i-work-with-ai), which also explains the "measured" and "reported" labels used below.

## Summary

A production data platform for a restaurant-franchise network: scheduled Python pipelines collect order, marketing and ticketing data and combine it with CRM and point-of-sale data that third parties land in the same PostgreSQL database. It publishes tables, the critical ones reconciled.
It serves three audiences: business teams that read spreadsheets refreshed on a schedule, analysts who get read-only access to a curated layer (new, one dataset so far), and the data and IT team's own ticket-queue dashboard.
The hard part is trust, not volume: many sources that arrive late or change without notice feed numbers people act on.

**Three design choices and their price** (details below): one orchestrator process on one VM, simple to operate but a single failure domain; idempotent loads, several of which re-read the last days so gaps repair themselves at the cost of repeated work; spreadsheets as the serving layer, strong on adoption and kept alive by a strict writer discipline.

## Architecture

```mermaid
flowchart LR
  subgraph SRC["Sources the platform collects"]
    S1["Two food-delivery marketplaces"]
    S2["Online-ordering SaaS"]
    S4["Ticketing SaaS"]
    S6["Public census address files<br/>and reference spreadsheets"]
  end
  subgraph EXT["Landed by third parties"]
    S3["CRM vendor feed"]
    S5["Point-of-sale data"]
  end
  COL["Per-domain Python<br/>collectors and loaders"]
  subgraph DB["One PostgreSQL database"]
    D1["Schema per source"] --> D2["Derived schemas"]
    D1 --> D3["New datasets:<br/>bronze / silver / gold"]
  end
  subgraph OUT["Serving"]
    O1["Spreadsheet tabs"]
    O2["Ticket dashboard"]
    O3["Read-only gold layer"]
  end
  SRC --> COL --> DB --> OUT
  S3 -->|pushed by the vendor| DB
  S5 -->|external ELT| DB
  subgraph OPS["Operations"]
    P1["One orchestrator process<br/>on a cloud VM"]
    P2["Quality gates"]
    P3["E-mail alerts"]
    P4["Deploy loop: push to main,<br/>the VM updates itself"]
  end
  P1 -.->|runs| COL
  DB -.->|checked by| P2
  P2 -.->|publish gate blocks on critical failure| OUT
  P1 --> P3
  P2 --> P3
  P4 -.->|restarts| P1
```

## My role

I set the scope and the priorities, make the design and release decisions, and keep the privileged and irreversible actions, such as approving each production release. The AI pair writes most of the code and also runs much of the routine operation (opening audit, maintenance checklist, failure diagnosis) under my direction. I set the acceptance criteria and ask for evidence before I accept a result; logins and sends are mine.

## Three design choices and their trade-offs

### (a) One orchestrator process on one VM

One process registers every deployment, which is simple to operate: one thing to deploy, one thing to watch. The usual alternative would be worker pools or a container per flow. The price is a single failure domain. A broken import or a dead host stops every schedule, which is why the deploy is gated ([f](#smaller-decisions)).

### (b) Idempotent loads that repair their own gaps

Loads are upserts on natural keys, delete-and-insert over a window or full refreshes, and several collectors re-read the last days, so for those the next run repairs a failed day. The usual alternative would be append-only loads with manual backfill. The cost: each run repeats work and spends more calls and writes, and a correction older than the window still needs an explicit backfill. Point-in-time snapshots cannot be re-collected; they are restored from the database (see incident 2).

### (c) Spreadsheets as the serving layer

Spreadsheets win on adoption, because the business teams already work in them; the usual alternative would be a BI tool. They also bring hard limits: a cell cap that counts empty allocated grid, writes outside the grid that fail, and a write quota shared by every publisher. A writer discipline applied to every new or revised publisher makes it survivable: grow the grid before writing, resize it after, chunk by cell count, retry only transient errors, fail the flow when a batch keeps failing, and, for the tab that failed, a restore tool that rebuilds it from the database.

## Smaller decisions

- **(d) Explicit timezone on every schedule.** The orchestrator defaults to UTC, so one helper builds every cron with the local timezone and no schedule is written without it.
- **(e) Configuration is loaded right before connecting.** All flows share one process and therefore one global environment. In my area's code, every connection builder reloads its own configuration right before it connects, and the entrypoint resets the shared environment after importing the flows.
- **(f) A gated, self-updating deploy instead of a CI/CD service.** The VM picks up a push to main, refreshes its environment when needed, aborts the restart if the entrypoint does not import cleanly, records the commit actually being served, and compares readiness with a pre-restart baseline. Release rule: a flow counts as delivered only after its first completed run on the VM.
- **(g) A medallion convention with reconciliation.** Adopted recently for new datasets; the delivery-distance dataset is the first. Each load writes a reconciliation table and fails when the layer counts do not close. The curated layers carry no direct customer identifiers, and analysts get read-only access to gold only.

## Scale

- About 50 scheduled deployments in one orchestrator process (Prefect), each on a cron with an explicit timezone (measured, rounded).
- Schedules from every 15 minutes to monthly (measured).
- About six external integrations (reported).

## "The job ran" versus "the data is right"

A completed run only proves the job ran. Four mechanisms check the data itself:

- Expectation suites (Great Expectations) with thresholds calibrated from measured history: unique grain, components that sum to the total, a plausible daily range, a coverage floor.
- Reconciliation of daily sums against the official monthly closing.
- Freshness sentinels that e-mail when the newest day in a table is too old. A late source raises an alert but does not fail the pipeline.
- A publish gate of nine expectations with critical and warning severities. A critical failure blocks publication and fails the flow.

## Applied data science inside the platform

Campaign names arrive as free text and were labelled by hand into campaign and category. New names kept appearing and the labelling conventions drifted, which left unlabelled rows in the reports. A small classifier with no heavy dependencies now labels new names in a cascade:

```mermaid
flowchart LR
  N["New campaign name"] --> A{"Exact normalised<br/>match?"}
  A -->|yes| L["Label + calibrated confidence"]
  A -->|no| B{"Component signature,<br/>with backoff?"}
  B -->|yes| L
  B -->|no| C["Vote: character n-gram<br/>nearest neighbours<br/>and Naive Bayes"]
  C --> L
```

Confidence is calibrated against observed accuracy, and recent labels weigh more than old ones. Evaluation runs forward in time: train on past months, test on names that only appear later. Human-reviewed rows are never overwritten and become training data.

A second dataset estimates delivery distance: postal-code centroids computed from public census address files, and haversine distance from the centroid to the store. Its documentation has a "known limits" section that states where coverage is partial.

## Incidents that shaped the design

1. **Schedules stopped while the host looked healthy.** Symptom: no pipeline ran for days while the scheduled task on the VM still showed as running. Cause: one missing dependency broke the import of the entrypoint, where every deployment is registered. Guard: the gated deploy of ([f](#smaller-decisions)), and a health definition that needs three signals: deployments ready, the orchestrator's last poll time advancing, and a completed run.
2. **A spreadsheet tab fell behind a correct database.** Symptom: one tab missed about a week of rows while the database was complete. Cause: writes fell outside the allocated grid. Guard: the writer discipline of ([c](#c-spreadsheets-as-the-serving-layer)).

Durations are as reported in the project's incident notes. Both fixes were implemented with the AI pair. The import gate later did its job: it refused a restart when a renamed file broke an import.

## Limits today and what I would build next

These are gaps today. SQL-first modelling is also the top item of my [roadmap](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/ROADMAP.md), where I plan to show it on an open project.

- Automated tests and CI around the pipelines, so a regression is caught before the first run on the VM.
- Reproducible environments: a missing dependency caused incident 1.
- A staging path, so a change does not meet production data first.
- SQL-first modelling for the derived layers, so transformations are versioned and testable.

There is nothing to run here: the code is private. The public, runnable work is linked from the profile.

---

More: [franchisee support chatbot case study](../franchisee-support-chatbot/README.md) · [how I work with AI](https://github.com/BrunoMaia23/BrunoMaia23/tree/main/how-i-work-with-ai)
