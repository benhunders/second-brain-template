---
type: index
created: 2026-01-15
updated: 2026-01-15
author: template
tags: [memory]
---
# Memory

Shared memory that every AI agent reads and updates, so no tool keeps its own private copy.

## Rules
1. Refresh the vault before writing.
2. Don't add a fact that is already there.
3. End each fact line with a source tag: `[<agent>, YYYY-MM-DD]`.
4. Never silently overwrite. When <your-name> confirms a change, mark the old line `(superseded YYYY-MM-DD by <agent>)` and add the new line.
5. Keep private details and secrets out.
6. Set `updated:` and add a change log line: `- YYYY-MM-DD | <agent> | <what changed>`.

Related: [[AGENTS]], [[CONTEXT]].

Example: [[memory/decisions]].
