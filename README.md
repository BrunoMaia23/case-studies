[Português (BR)](README.pt-br.md)

# Case studies

Written case studies of private systems from my job: the problem, the decisions and their trade-offs, with each study's real status stated up front. Text and diagrams only; this repository contains no code.

## How to read
- The company appears as "a Brazilian restaurant-franchise company". The code belongs to it and stays private.
- The texts were written for publication: identifiers and business figures are left out, and counts are rounded.
- Numbers are labelled **measured** (counted from the source when the text was drafted) or **reported** (stated by project documents, not re-run); see [How I work with AI](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/how-i-work-with-ai/README.md).

## Studies
| Study | What it shows | Status |
|---|---|---|
| [Franchise data platform](franchise-data-platform/README.md) | Scheduled multi-source pipelines, idempotent loads, quality checks and a publish gate that blocks on critical failures, a gated deploy | In production |
| [Franchisee support chatbot](franchisee-support-chatbot/README.md) | Transactional outbox, bot-to-human handoff, a test environment that is safe by construction, guardrails built before any model | Internal test build (pre-production) on a simulated messaging channel. No language-model call, never used by real franchisees; shown in an internal demo |

Built with an AI pair engineer (Claude Code) and multi-agent review workflows. How the work was split: [How I work with AI](https://github.com/BrunoMaia23/BrunoMaia23/blob/main/how-i-work-with-ai/README.md).

Back to the [profile](https://github.com/BrunoMaia23).
