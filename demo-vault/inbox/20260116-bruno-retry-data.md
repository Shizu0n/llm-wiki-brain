---
title: "Provider retries for 6 hours"
proposed-by: claude
proposed: 2026-01-16
---

Bruno measured that the payment provider retries a failed webhook for up to 6 hours with exponential backoff.
Why it matters: the 24 h idempotency-key window in Orbit has a 4x margin. Source: Orbit session, 2026-01-16.
