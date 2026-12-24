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

## 1. How to install and connect

Walk the user through whichever parts they have not done yet:

1. **Create their own private copy on GitHub.**
   - Click **Use this template → Create a new repository** on GitHub and set visibility to **Private** (recommended — a second brain holds personal work context).
   - Clone it locally:
     ```bash
     git clone https://github.com/<your-github-handle>/<your-repo>.git second-brain
     ```
2. **Open it in Obsidian.**
   - In Obsidian, choose **Open folder as vault** and select the cloned `second-brain` folder.
   - Go to **Settings → Core plugins** and enable **Bases**. All 6 `.base` files will render as live tables and lists.
3. **Optional: Git sync.**
   - Install the **Obsidian Git** community plugin for automatic commit/pull/push on desktop/mobile, or sync via `git pull` / `git push` from the CLI.
4. **Connect their AI tools.**
   - **Claude Code:** open the repo folder; it automatically reads [[CLAUDE]] → [[AGENTS]].
   - **Codex / Cursor / other coding agents:** point the agent at the repo folder and instruct it to read [[AGENTS]] and [[CONTEXT]] at the start of every session.
   - **Chat-only LLMs (ChatGPT, Claude web, Grok, Gemini):** connect the GitHub repo (or upload `CONTEXT.md` + `AGENTS.md` into a Project / Custom Instructions) so every chat shares the same baseline.

---

## 2. User intake interview (ask BEFORE editing)

Before editing any file, ask the user these questions in one concise batch (let them answer casually or in voice notes; don't make it feel like a form):

1. **Identity & locale:** What name should agents call you, what is your GitHub handle + repo name for this vault, and what timezone are you in?
2. **Role & goals:** What do you do (day job, business, side projects) and what are your top 1–3 priorities for the next 3–6 months?
3. **Active projects (2–5):** Which active projects should we track first? For each, give a one-line goal, current milestone, and repo/link if any.
4. **Key people & organisations:** Who are the 3–5 main collaborators, clients, or organisations you interact with regularly? *(Professional and public context only.)*
5. **AI tools you use:** Which LLMs or agents will read/write this vault (e.g. Claude Code, Codex, Cursor, ChatGPT, Grok, Gemini)?
6. **Voice & style preferences:** How do you want answers written (short vs. detailed, tone, formatting rules, anything that annoys you)?
7. **Privacy boundaries:** What must **never** be stored in this vault (e.g. client data, employer info, finances, health, credentials)?

---

## 3. Step-by-step setup checklist (for the LLM)

Once the user answers, execute these steps in order:

- [ ] **Replace placeholders:** Find and replace `<your-name>`, `<your-github-handle>`, `<your-repo>`, and `<your-timezone>` across [[CONTEXT]], [[AGENTS]], [[CLAUDE]], [[README]], and `memory/`.
- [ ] **Fill in `CONTEXT.md` and `memory/`:** Record the user's role, goals, tools, voice preferences, and privacy boundaries in [[CONTEXT]]. Add any standing decisions to `memory/decisions.md`.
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
- [ ] **Commit and push:** Commit the personalized setup to `main` on the user's **private** GitHub repository and confirm `git status` is clean.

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
