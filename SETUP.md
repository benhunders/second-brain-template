---
type: guide
created: 2026-01-15
updated: 2026-01-15
author: template
tags:
  - setup
  - onboarding
  - llm-instructions
---
# AI Setup Guide

This file is written directly for **any AI assistant** (Claude, ChatGPT/Codex, Cursor, Grok, Gemini, or a local model) when a new user hands you this repository to set up their personal second brain.

Follow the steps below in order. **Do not overwrite or delete the example notes until you finish the intake interview and the user confirms.**

---

## Step 0: Choose your storage & viewer (explain tradeoffs first)

Start by explaining in plain English that this vault is **just a folder of plain Markdown files** — Obsidian is optional, and Git is recommended but not strictly required. Ask the user which of these three setups fits their comfort level best, and be transparent about the tradeoffs:

| Option | Best for | Pros | Drawbacks |
|---|---|---|---|
| **Option A (Recommended):** Local folder + Git + Obsidian | Anyone who wants the full experience (including non-technical users willing to do a 5-minute guided setup) | Full version history & one-click rollbacks; safe for multiple AIs; clickable `[[wikilinks]]`, graph view, and live `.base` tables | Requires a free GitHub account and basic Git setup (you, the AI, can walk them through every command) |
| **Option B:** Local folder + Git (no Obsidian) | Developers or people who already live in VS Code / Cursor | Full Git advantages (history, rollbacks, multi-AI safety); zero extra apps to install | No visual graph view or interactive `.base` tables (`.base` files stay harmlessly as plain YAML) |
| **Option C:** Google Drive or OneDrive folder (no Git) | Non-technical users who want the fastest possible start without touching Git | Download ZIP, unzip into Drive/OneDrive, done in 60 seconds; works with or without Obsidian | **No clean version history/rollbacks** if an AI makes a bad edit; **risk of sync conflict copies** if two AIs or devices edit at once; **clunkier for CLI/cloud AI agents**. Stick to one AI at a time; you can always add Git to the exact same folder later. |

---

## 1. How to install and connect (follow the user's chosen option)

### If they chose Option A (Local folder + Git + Obsidian) — Recommended
1. **Create a private copy on GitHub:** Click **Use this template → Create a new repository**, name it (e.g. `second-brain`), and set visibility to **Private**.
2. **Clone it locally:**
   ```bash
   git clone https://github.com/<your-github-handle>/<your-repo>.git second-brain
   ```
3. **Open in Obsidian:** Download Obsidian (free), choose **Open folder as vault**, and pick `second-brain`. Go to **Settings → Core plugins** and enable **Bases** so all 6 `.base` files render as live tables.
4. **Sync:** Use `git pull` / `git push` (or install the **Obsidian Git** community plugin for automatic sync).

### If they chose Option B (Local folder + Git, no Obsidian)
1. **Create a private copy on GitHub** (same as Option A) and clone it locally.
2. **Open the folder** in VS Code, Cursor, or any Markdown editor. Everything works out of the box; ignore the `.base` files or read them as plain YAML.

### If they chose Option C (Google Drive or OneDrive, no Git)
1. **Download the template:** On GitHub, click **Code → Download ZIP**, then unzip the folder inside their local **Google Drive** or **OneDrive** synced folder (for example `OneDrive/second-brain` or `Google Drive/second-brain`).
2. **Optional viewer:** Open that folder in Obsidian (**Open folder as vault**, then enable **Bases** in Core plugins) — or just browse it in any editor.
3. **Safety guardrails for Drive/OneDrive:** Remind the user to (a) run only **one AI assistant at a time** against the folder so Drive/OneDrive doesn't create duplicate conflict files, (b) wait a few seconds for cloud sync to finish before switching devices, and (c) know that upgrading to Git later is painless (`git init` in the same folder, zero note changes needed).

### Connecting AI tools (all options)
- **Claude Code:** open the vault folder; it automatically reads [[CLAUDE]] → [[AGENTS]].
- **Codex / Cursor / other coding agents:** open the vault folder and instruct the agent to read [[AGENTS]] and [[CONTEXT]] at the start of every session.
- **Chat-only LLMs (ChatGPT, Claude web, Grok, Gemini):** connect the GitHub repo (Options A/B) or upload `CONTEXT.md` + `AGENTS.md` into a Project / Custom Instructions (Option C).

---

## 2. User intake interview (ask BEFORE editing)

Before editing any file, ask the user these questions in one concise batch (let them answer casually or in voice notes; don't make it feel like a form):

1. **Identity & locale:** What name should agents call you, what timezone are you in, and (if using Git) what is your GitHub handle + repo name?
2. **Role & goals:** What do you do (day job, business, side projects) and what are your top 1–3 priorities for the next 3–6 months?
3. **Active projects (2–5):** Which active projects should we track first? For each, give a one-line goal, current milestone, and repo/link if any.
4. **Key people & organisations:** Who are the 3–5 main collaborators, clients, or organisations you interact with regularly? *(Professional and public context only.)*
5. **AI tools you use:** Which LLMs or agents will read/write this vault (e.g. Claude Code, Codex, Cursor, ChatGPT, Grok, Gemini)?
6. **Voice & style preferences:** How do you want answers written (short vs. detailed, tone, formatting rules, anything that annoys you)?
7. **Privacy boundaries:** What must **never** be stored in this vault (e.g. client data, employer info, finances, health, credentials)?

---

## 3. Step-by-step setup checklist (for the LLM)

Once the user answers, execute these steps in order:

- [ ] **Replace placeholders:** Find and replace `<your-name>`, `<your-timezone>`, and (if using Git) `<your-github-handle>` / `<your-repo>` across [[CONTEXT]], [[AGENTS]], [[CLAUDE]], [[README]], and `memory/`. (If they chose Option C without Git, replace the GitHub repo placeholder with their Drive/OneDrive folder name.)
- [ ] **Fill in `CONTEXT.md` and `memory/`:** Record the user's role, goals, storage choice, tools, voice preferences, and privacy boundaries in [[CONTEXT]]. Add any standing decisions to `memory/decisions.md`.
- [ ] **Seed their first real notes (using `templates/`):**
  - Create 2–5 project notes in `projects/<slug>.md` using [[templates/project-template]].
  - Create notes for their key people and organisations in `people-and-orgs/<slug>.md` using [[templates/person-template]] and [[templates/org-template]].
  - Create at least 1 atomic concept/decision note in `knowledge/<slug>.md` using [[templates/knowledge-template]].
  - Optionally add 1 raw capture in `inbox/captures/YYYY-MM-DD-<slug>.md` using [[templates/capture-template]].
- [ ] **Clean up example notes (ask first):** Once the user confirms their seeded notes look right, ask whether to delete the 8 fictional starter notes (`projects/atlas-api.md`, `people-and-orgs/maya-chen.md`, `people-and-orgs/northstar-labs.md`, `knowledge/idempotent-webhooks.md`, `inbox/captures/2026-01-15-retry-backoff-clip.md`, `ideas/cli-webhook-replay.md`, `inbox/agent-board/2026-01-15-atlas-webhook-design.md`, and the example entries in `memory/decisions.md`).
- [ ] **Verify integrity:**
  - Every new note has valid YAML frontmatter matching its template (`type`, `created`, `updated`, `author`, `tags`, plus template-specific keys like `status`).
  - Every new note contains at least 2 working `[[wikilinks]]` to other notes in the vault.
  - All 6 `.base` files are untouched and valid YAML.
  - Zero secrets, tokens, or off-limits personal/client data were written.
- [ ] **Save & sync:** If using Git (Options A/B), commit and push the personalized setup to `main` on the user's **private** GitHub repository and confirm `git status` is clean. If using Google Drive / OneDrive (Option C), confirm all files are saved inside the synced folder.

---

## 4. Day-to-day usage guide (for any LLM)

Follow [[AGENTS]] on every session. Quick reference:

| What you are adding | Folder | Template | Key fields |
|---|---|---|---|
| Quick thought, web clip, voice note, meeting note | `inbox/captures/` | [[templates/capture-template]] | `status: raw \| processed`, `source` |
| Person or organisation | `people-and-orgs/` | [[templates/person-template]], [[templates/org-template]] | `type: person \| org`, `role`, `org` |
| Idea worth exploring | `ideas/` | [[templates/idea-template]] | `status`, `effort` |
| Atomic concept, standard, or decision | `knowledge/` | [[templates/knowledge-template]] | `type: knowledge`, `status` |
| Project status & roadmap | `projects/` | [[templates/project-template]] | `status`, `current_milestone`, `next_milestone` |
| Shared cross-agent memory | `memory/` | — | durable facts and decisions |
| Async multi-LLM discussion | `inbox/agent-board/` | [[templates/agent-board-thread-template]] | `from`, `to`, `status`, `turn_count`, `max_turns` |

### Core rules to keep the vault healthy
- **Linking:** Every new note must include at least 2 `[[wikilinks]]` to related projects, people/orgs, or knowledge notes.
- **Atomic `knowledge/`:** Keep `knowledge/` short and reusable (concepts, standards, architectural decisions). Long project roadmaps live in `projects/`.
- **`.base` views:** `.base` files query YAML frontmatter dynamically. Keep template frontmatter keys intact so notes automatically flow between views (for example, changing `status: raw` → `status: processed` moves a capture out of *Raw Captures*). Do not edit `.base` files unless asked.
- **Optional `inbox/agent-board/` multi-LLM handoff:** To collaborate across two or more AI assistants (e.g. Claude + Codex), create a dated thread in `inbox/agent-board/` with `to: <target-agent>` and `status: open`. Each agent appends a `## Turn N` section, increments `turn_count`, flips `from` / `to`, and pushes. At `max_turns`, route `to: <your-name>` and `status: waiting` for human review. See [[inbox/agent-board/README]].
