---
type: project
created: 2026-01-08
updated: 2026-01-15
author: claude
tags: [project]
status: active
repo: <your-github-handle>/atlas-api
owner_stack: TypeScript, Node.js, Postgres
current_milestone: "Webhook delivery with retries in review"
next_milestone: "Replay tool for failed webhook deliveries"
roadmap_source: ROADMAP.md
last_synced: 2026-01-15
---
# Atlas API

*Fictional example note.*

## Summary
A small public API for Northstar Labs customers to receive event notifications. [[people-and-orgs/maya-chen]] leads the integration work at [[people-and-orgs/northstar-labs]].

## Current milestone
Webhook delivery with retries is in review. Deliveries follow [[knowledge/idempotent-webhooks]] so a retried event is never processed twice.

## Next milestones
- Replay tool for failed deliveries, see [[ideas/cli-webhook-replay]].
- Delivery dashboard for customers.

## Open decisions
- Retry schedule and maximum attempts, discussed in [[inbox/agent-board/2026-01-15-atlas-webhook-design]].

## Links
- [[knowledge/idempotent-webhooks]]
- [[people-and-orgs/northstar-labs]]
- [[inbox/captures/2026-01-15-retry-backoff-clip]]

## Change Log
- 2026-01-08 | claude | created
- 2026-01-15 | codex | updated milestone after design thread
