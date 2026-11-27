# Hot Cache

Last synced: 2026-01-15

## Active Threads
- **Orbit webhook hardening** → [[entities/orbit-project]]. Idempotency keys decided; retry window pending Bruno's data.
- **Distributed systems study** → [[topics/study-plan]]. Logical clocks done; Raft next.

## Recent Decisions
- Write endpoints take an idempotency key, kept 24 h (2026-01-10).
- No consensus protocol for the scheduler while Orbit runs in one region (2026-01-10).

## Key Numbers
- 10 wiki pages (as of 2026-01-15)

## Security Patterns (Consolidated)
- Replay protection on webhooks via idempotency keys.

## Pending Ingestion
- None.

## Useful Links
- [[index]]
