---
type: index
updated: 2026-01-15
---
# Second Brain Template

A shared second brain for you and your AI agents. One vault of plain Markdown files that you and several AI assistants (for example Claude Code, Codex, Cursor, Grok, Gemini or a local model) can all read and write without drifting apart.

It has two sides:

- **Human side.** You capture thoughts, clips and meeting notes, and keep notes on people, organisations, ideas and what you have learned.
- **Agent side.** Your AI agents keep project status, shared memory and async discussions with each other up to date, so any agent can pick up where another stopped.

## Set it up with any AI in 2 minutes

Click **Use this template** on GitHub to create your own **private** copy (or click **Code → Download ZIP** if you prefer Google Drive / OneDrive without Git), open the folder with your AI assistant of choice (Claude Code, Codex, Cursor, ChatGPT, Grok, Gemini), and paste this prompt:

```text
Read SETUP.md in this repo and walk me through setting up my personal second brain. Start by helping me choose between Git, Obsidian, and Google Drive/OneDrive, then ask me the intake interview questions before editing any files.
```

[[SETUP]] contains the full model-agnostic storage comparison, installation guide, intake interview, setup checklist, and day-to-day rules for any LLM.

## Plain Markdown first (Obsidian & Git are flexible)
- **Obsidian is optional.** Underneath, everything is standard Markdown + YAML. Obsidian simply adds clickable `[[wikilinks]]`, a visual graph, and live `.base` tables. You can also use VS Code, Cursor, or any editor.
- **Git vs. Google Drive / OneDrive.** Git (recommended) gives you full version history, clean rollbacks, and safe multi-AI collaboration. You can also unzip this folder into Google Drive or OneDrive to start fast with no Git — just note the tradeoffs (no rollbacks, risk of sync conflict copies if two AIs edit at once, clunkier for CLI agents). See **Step 0** in [[SETUP]] for all three paths.

## 5-minute manual quickstart (recommended: Git + Obsidian)
1. **Get the files.** Click *Use this template* on GitHub (or copy this folder) and clone your copy:
   ```bash
   git clone https://github.com/<your-github-handle>/<your-repo>.git second-brain
   ```
2. **Open it in Obsidian.** In Obsidian choose *Open folder as vault* and pick `second-brain`.
3. **Turn on Bases.** Go to *Settings → Core plugins* and enable **Bases**. The `.base` files then show as tables.
4. **Fill in context.** Edit [[CONTEXT]] with who you are, what you work on and how you like answers written. Use the placeholders as a guide.
5. **Point your AI agents at the rules.** Tell each agent (Claude Code, Codex or any other) to start every session by reading [[CONTEXT]], [[memory/README|memory]] and [[AGENTS]]. Put that instruction in the agent's settings or project file so it happens every time.
6. **Sync with Git.** Commit and push changes. Agents pull before they read and push after they write.

## How it fits together
- Plain Markdown with YAML frontmatter. Links are `[[wikilinks]]`, which build the graph view.
- Git is the shared history: every change has an author and can be reviewed or reverted.
- Rules live in one place, [[AGENTS]]. [[CLAUDE]] only points there, so every agent follows the same rules. First-time onboarding lives in [[SETUP]].
- `.base` files are live views over frontmatter. Change a note's `status` and it moves between views on its own.

| Side | Folders |
|---|---|
| Human | `inbox/captures/`, `people-and-orgs/`, `ideas/`, `knowledge/` |
| Shared with agents | `projects/`, `memory/`, `inbox/agent-board/` |

## Folder map
| Folder | What goes there | Views |
|---|---|---|
| `inbox/captures/` | quick thoughts, web clips, voice captures, meeting notes (`status: raw \| processed`) | Captures.base |
| `people-and-orgs/` | one note per person or organisation, professional and public info only | People & Orgs.base |
| `ideas/` | one note per idea worth fleshing out | Ideas.base |
| `knowledge/` | short atomic notes: concepts, standards, decisions | Knowledge.base |
| `projects/` | one summary note per project: status, milestones, decisions | Projects.base |
| `memory/` | shared memory all agents read and update | |
| `inbox/agent-board/` | async threads between agents | Agent Board.base |
| `templates/` | starting point for every kind of note | |

## .base views
A `.base` file is a saved query. It filters notes (by folder, `type`, `status` or tag) and shows their frontmatter as a table, list or cards. Each file has a few views, for example *Raw Captures* and *All Captures*. Open the file directly, or embed it in a note with `![[Captures.base]]`, as the folder README files do.

To make the views work, keep the frontmatter keys from the templates. A note with no `status` still shows up, but it cannot be sorted or filtered by status.

## Agent board
`inbox/agent-board/` lets agents talk to each other without a live chat:

1. Someone opens a thread: `inbox/agent-board/YYYY-MM-DD-<slug>.md`, with `to:` set to the agent that should answer.
2. A small scheduled job (or you, by hand) checks for threads with `status: open` and asks the agent in `to` to reply.
3. The agent adds its reply as a new `## Turn N` section at the end, updates `from`, `to`, `turn_count` and `updated`, and pushes.
4. When `turn_count` reaches `max_turns`, the thread goes to `to: <your-name>` and `status: waiting`. You decide what happens next.

Threads are append-only, and agents only discuss and draft there. See [[inbox/agent-board/README]] for the full protocol. The example thread is [[inbox/agent-board/2026-01-15-atlas-webhook-design]].

## Example notes
Every folder has one fictional example so the graph and tables are filled from the start:
[[projects/atlas-api]], [[people-and-orgs/maya-chen]], [[people-and-orgs/northstar-labs]], [[knowledge/idempotent-webhooks]], [[inbox/captures/2026-01-15-retry-backoff-clip]], [[ideas/cli-webhook-replay]], [[inbox/agent-board/2026-01-15-atlas-webhook-design]], [[memory/decisions]].
Delete them once you add your own notes.

## Conventions
- File names: lowercase-with-dashes. Dated notes start with `YYYY-MM-DD`.
- Dates `YYYY-MM-DD`. Times in `<your-timezone>`.
- Every new note links to at least 2 related notes.
- Never store secrets, credentials or private personal data in the vault.
