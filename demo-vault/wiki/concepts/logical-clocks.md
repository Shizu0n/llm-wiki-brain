---
created: 2026-01-15
updated: 2026-01-15
source-count: 1
tags: [concept, distributed-systems]
sources: [raw/2026-01-15-logical-clocks-notes.md]
---

# Logical clocks

Counters that order events across machines without trusting wall clocks. Lamport clocks give an order consistent
with causality; vector clocks also detect concurrency.

## Key Points
- Lamport: increment before each event, send with messages, take max + 1 on receipt.
- A smaller Lamport timestamp does not prove an event happened first; vector clocks fix that at a size cost.

## Connections
- Source: [[sources/logical-clocks-notes-summary]]
- Related: [[concepts/consensus]]

## Open Questions
- Where would Orbit need causal order rather than a single leader's order?
