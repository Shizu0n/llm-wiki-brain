---
created: 2026-01-10
updated: 2026-01-15
source-count: 0
tags: [concept, distributed-systems]
---

# Consensus

Getting several machines to agree on one value or one ordered log despite failures. Protocols such as Raft and
Paxos do this with a majority quorum; simpler designs use a single leader holding a time-limited lease.

## Key Points
- Orbit runs in one region, so a leased single leader is enough for now (decision of 2026-01-10).
- Consensus becomes worth its cost when losing the leader must not stop writes.

## Connections
- [[entities/orbit-project]], [[concepts/logical-clocks]], [[topics/study-plan]]

## Open Questions
- What lease length keeps failover under a minute?
