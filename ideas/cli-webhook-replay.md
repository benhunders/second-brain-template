---
type: idea
created: 2026-01-15
updated: 2026-01-15
author: codex
tags: [idea]
status: seed
area: developer-tools
priority: 3
source: inbox/agent-board/2026-01-15-atlas-webhook-design.md
next_step: Sketch the command flags and check which failed events are stored
---
# CLI to replay failed webhooks

*Fictional example note.*

## Problem
When a customer endpoint is down for a while, failed events pile up and someone resends them by hand.

## Idea
A small command-line tool that lists failed deliveries for [[projects/atlas-api]] and replays them by event ID. Because receivers follow [[knowledge/idempotent-webhooks]], a replay of an event that did arrive is harmless.

## Why now
Webhook retries are being designed now, so storing failed events can be part of the same work.

## Next step
Sketch the command flags and check which failed events are stored.

## Links
- [[projects/atlas-api]]
- [[knowledge/idempotent-webhooks]]

## Change Log
- 2026-01-15 | codex | created
