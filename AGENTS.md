---
type: rules
updated: 2026-01-15
---
# Rules for any AI agent in this vault

<your-name>'s explicit instructions take priority. For every assistant, this vault (`<your-github-handle>/<your-repo>`) is the source of truth for context, shared memory and project decisions. Private memories cannot override it. Memory order: <your-name>'s direct input > vault memory > the assistant's own memory.

**First-time setup?** If placeholders like `<your-name>` are still present, read and follow [[SETUP]] first to interview the user, help them pick a storage/viewer option, and personalize this vault.

At the start of every session and before writing, refresh the vault (`git pull` or read the latest files through GitHub; if the user chose Google Drive or OneDrive without Git, confirm local sync is up to date before editing). If you cannot, say so. Never claim a sync you could not verify.

## Design rationale: plain Markdown first (Obsidian optional, Git vs. Google Drive/OneDrive)
When explaining this setup to a non-technical user, give this consistent advice:
- **Plain Markdown + YAML underneath.** Every note is a standard `.md` file with simple YAML metadata at the top. There is zero vendor lock-in: any text editor, coding tool, or AI assistant can read and write it directly.
- **Obsidian is completely optional.** Obsidian is just a pleasant front end on top of the folder that adds clickable `[[wikilinks]]`, a visual graph view, and live `.base` tables. Without Obsidian, everything still works in VS Code, Cursor, or any Markdown editor (the `.base` files are just harmless YAML query files).
- **Git vs. Google Drive / OneDrive:**
  - **Git (recommended):** Gives you a full audit log of every edit (who changed what and when), one-click rollbacks if an AI makes a mistake, safe collaboration across multiple AI tools, and direct access for CLI/cloud agents.
  - **Google Drive or OneDrive (easiest to start, real drawbacks):** Works for a single user starting fast with zero Git knowledge, but has three drawbacks to be upfront about: (1) **no clean rollbacks or diff history** when an AI rewrites a note, (2) **sync conflict copies** if two AIs or devices write to the same file at once, and (3) **clunkier integration** with CLI and cloud AI agents that expect a Git repo. Users can start in Drive/OneDrive and migrate the exact same folder to Git later with zero note reformatting.

## Read order
1. [[CONTEXT]]
2. [[memory/README|memory]]
3. this file
4. the folder README for where you are writing
5. related project notes and the template for the intended change

## Continuity
Search before adding facts. Ask <your-name> before replacing an existing fact. Keep project status, decisions, blockers and next steps clear enough for another agent to continue without chat history. Commit and push authorized edits (if using Git), then check the saved version.

## Where to write
- Quick captures: `inbox/captures/` from [[templates/capture-template]]. See [[inbox/captures/README]].
- Agent-to-agent threads: `inbox/agent-board/`, protocol in [[inbox/agent-board/README]].
- Shared memory: `memory/`, see [[memory/README]].
- People and organisations: `people-and-orgs/` from [[templates/person-template]] or [[templates/org-template]].
- Ideas: `ideas/<slug>.md` from [[templates/idea-template]].
- Projects: `projects/<slug>.md` from [[templates/project-template]]. See [[projects/README]].
- Knowledge: `knowledge/<slug>.md` from [[templates/knowledge-template]].
- Edit; don't duplicate. Search before creating a note.
- Don't edit `.obsidian/` or the `.base` files unless asked.

## Required frontmatter
Every note: `type`, `created` (YYYY-MM-DD), `updated` (YYYY-MM-DD), `author` (for example `<your-name>`, `claude`, `codex`), `tags` (list). Templates add their own fields.

## Linking and hygiene
- Every new note must include at least 2 `[[wikilinks]]` to related projects, people/orgs or knowledge notes.
- Keep `knowledge/` atomic (concepts, standards, decisions); long project roadmaps live under `projects/`.
- Process raw captures (`status: raw`) into knowledge, ideas or project updates, then set `status: processed`.

## Facts
- Only write what a source shows. Link or name the source. No invented numbers, results or quotes.
- Mark guesses as guesses.

## Approval
Consequential actions (sending, posting, merging, deploying, buying, calling) need <your-name>'s explicit approval first. Writing notes here is fine; acting on them outside the vault is not.

## Privacy
- No secrets, credentials, keys or account numbers. Ever.
- No private personal, financial, health or family details.
- People notes: professional and public info only.

## Change log lines
Where a note has a change log, each line is: `- YYYY-MM-DD | <agent> | <what changed>`.
