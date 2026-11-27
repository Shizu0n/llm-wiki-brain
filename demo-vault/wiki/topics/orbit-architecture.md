---
created: 2026-01-10
updated: 2026-01-10
source-count: 0
tags: [topic, architecture]
---

# Orbit architecture

How the fictional Orbit service fits together, as of 2026-01-10.

## Key Points
- HTTP API → order store; payment provider → webhook endpoint (idempotent, see [[concepts/idempotency]]).
- Background jobs run under one leader with a lease ([[concepts/consensus]]).

## Connections
- [[entities/orbit-project]], [[outputs/retry-strategy-analysis]]

## Open Questions
- Move the job queue to the database or keep it in memory?
