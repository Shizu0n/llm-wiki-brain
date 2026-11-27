# Orbit team sync, 2026-01-10 (fictional notes)

Present: Ana, Bruno, Carla.

- The payment webhook fired twice for the same order last week because the provider retried after a timeout.
- Decision: every write endpoint takes an idempotency key, and the server stores the key with the response for 24 hours.
- Bruno will measure how often the provider retries before we pick the retry window.
- Carla asked whether we need Raft for the job scheduler. Ana: not yet, a single leader with a lease is enough for one region.
- Next sync on 2026-01-24.
