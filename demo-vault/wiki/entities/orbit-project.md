---
created: 2026-01-10
updated: 2026-01-10
source-count: 1
tags: [entity, project]
sources: [raw/2026-01-10-orbit-team-sync.md]
---

# Orbit

Fictional order-tracking service that Ana, Bruno and Carla build as a course project. It receives payment
webhooks, stores orders and runs background jobs. Status as of 2026-01-10: webhook handling being hardened.

## Key Points
- Duplicate webhook deliveries led to the idempotency-key decision ([[concepts/idempotency]]).
- Job scheduler: single leader with a lease, no consensus protocol yet ([[concepts/consensus]]).

## Connections
- Architecture: [[topics/orbit-architecture]]
- Source: [[sources/orbit-team-sync-2026-01-10-summary]]

## Open Questions
- How long does the payment provider keep retrying? (Bruno measuring, as of 2026-01-10)
