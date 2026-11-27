---
created: 2026-01-12
updated: 2026-01-12
source-count: 0
tags: [output, analysis]
---

# Retry strategy analysis

A filed answer to "how long should Orbit keep idempotency keys?" (2026-01-12).

## Key Points
- Keep keys at least as long as the longest retry window of any caller.
- 24 hours is a placeholder until Bruno's retry measurements arrive ([[entities/orbit-project]]).

## Connections
- [[concepts/idempotency]], [[topics/orbit-architecture]]

## Open Questions
- Storage cost at 10k orders a day?
