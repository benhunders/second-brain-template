---
type: knowledge
created: 2026-01-12
updated: 2026-01-15
author: claude
tags: [knowledge, webhooks, api-design]
domain: engineering
status: evergreen
source: design thread inbox/agent-board/2026-01-15-atlas-webhook-design.md
---
# Idempotent webhooks

*Fictional example note.*

## Core Idea
Give every webhook event a unique event ID, and have the receiver store the IDs it has already handled. When the same event arrives again, the receiver returns success without doing the work twice.

## Why It Matters
Senders retry when a delivery times out, so duplicates are normal, not errors. Without idempotency, a retry can charge, email or update twice. It lets [[projects/atlas-api]] retry freely with backoff.

## Related Links
- [[projects/atlas-api]]
- [[people-and-orgs/maya-chen]]
- [[inbox/captures/2026-01-15-retry-backoff-clip]]
- [[ideas/cli-webhook-replay]]
