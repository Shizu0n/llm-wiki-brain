---
created: 2026-01-10
updated: 2026-01-10
source-count: 1
tags: [concept, api]
sources: [raw/2026-01-10-orbit-team-sync.md]
---

# Idempotency

An operation is idempotent when doing it twice has the same effect as doing it once. For APIs that receive
retries (webhooks, mobile clients on flaky networks) the usual tool is an idempotency key sent by the caller.

## Key Points
- The server stores key → response and replays the stored response for a repeated key.
- The retention window must outlast the caller's retry window; Orbit picked 24 hours pending data.

## Connections
- Applied in [[entities/orbit-project]]; trade-offs in [[outputs/retry-strategy-analysis]].

## Open Questions
- Should keys be scoped per user or global?
