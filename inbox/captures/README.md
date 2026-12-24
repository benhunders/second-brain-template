---
type: index
created: 2026-01-15
updated: 2026-01-15
author: template
tags: [inbox, captures]
---
# Captures

Quick capture for the human side of the vault: thoughts, web clips, voice captures and meeting notes. One capture per note, made from [[templates/capture-template]]. Don't organise while capturing; triage later.

![[Captures.base]]

## What goes here
- Quick thoughts and half-formed ideas.
- Web clips worth keeping (put the URL in `source`).
- Voice captures and transcripts.
- Meeting notes.

## Triage
Every capture starts with `status: raw`.

1. Read the raw captures in the Raw Captures view.
2. Pull out what is worth keeping and file it where it belongs:
   - a concept, standard or decision becomes a note in [[knowledge/README|knowledge]]
   - an idea worth fleshing out becomes a note in [[ideas/README|ideas]]
   - news about a project updates its note in [[projects/README|projects]]
   - a person or organisation gets a note in [[people-and-orgs/README|people-and-orgs]]
3. Under "Next Action / Links" in the capture, link what you created or updated.
4. Set `status: processed` and `updated` to today. Keep the raw text; it is the source.

Processed captures stay here as the record of where a note came from. Delete only noise.

Example: [[inbox/captures/2026-01-15-retry-backoff-clip]].
