---
summary: 'Documentation hub for agent-scripts: navigation entry point for every doc.'
read_when:
  - Starting to work in this repo.
  - Looking for any other doc.
---

# agent-scripts Documentation

`agent-scripts` is the canonical store of shared agent configuration — hard rules, reusable skills, and dependency-light helper scripts — that Codex- and Claude-style AI agents load across Peter's workspaces. It is configuration and prompt material, not a runnable application: the "output" is consistent agent behavior.

Start at **[What is this?](overview/what-is-this.md)** if you are new, or jump straight to the **[Quickstart](getting-started/quickstart.md)**.

## Navigation

| Section | Doc | Read it when |
|---------|-----|--------------|
| **Overview** | [What is this?](overview/what-is-this.md) | You need the mental model and how the pieces fit. |
| | [Key concepts](overview/key-concepts.md) | A term in another doc is unfamiliar. |
| **Getting started** | [Prerequisites](getting-started/prerequisites.md) | Setting the repo up on a new machine. |
| | [Quickstart](getting-started/quickstart.md) | You want it wired in and validated in under 15 minutes. |
| | [Onboarding](getting-started/onboarding.md) | First time here; you want the zero-to-hero walkthrough. |
| **Concepts** | [AGENTS.MD — the rules file](concepts/agents-md.md) | You need to understand or edit the shared hard rules. |
| | [Skills — the routing layer](concepts/skills.md) | Working with `skills/` or wondering how routing happens. |
| | [Scripts & helpers](concepts/scripts-and-helpers.md) | Using or changing the helper scripts. |
| | [Distribution & symlinks](concepts/distribution-and-symlinks.md) | Understanding canonical-repo + symlink layout and downstream sync. |
| **Guides** | [Author a skill](guides/authoring-a-skill.md) | Adding or editing a `SKILL.md`. |
| | [Commit with `committer`](guides/committing-with-committer.md) | Committing changes safely in this repo. |
| | [Sync downstream repos](guides/syncing-downstream-repos.md) | Propagating shared rules/helpers to other repos. |
| **Reference** | [Skills catalog](reference/skills-catalog.md) | You need the full list of skills and what each does. |
| | [Scripts reference](reference/scripts.md) | Exact arguments and behavior of every helper. |
| | [Front-matter schemas](reference/frontmatter-schemas.md) | The exact YAML the tooling validates. |
| **Architecture** | [System design](architecture/system-design.md) | You need the big-picture design and data flow. |
| | [Decision records](architecture/adr/) | You want the *why* behind a structural choice. |
| **Troubleshooting** | [Common issues](troubleshooting/common-issues.md) | Something broke; you want symptom → cause → fix. |

## Existing operational docs

These docs predate this set and remain authoritative for their topics. They are linked from the relevant concept pages above and listed here for direct access:

| Doc | Purpose |
|-----|---------|
| [slash-commands/README.md](slash-commands/README.md) | Index of slash commands (reusable prompt templates). |
| [subagent.md](subagent.md) | Multi-agent / tmux coordination rules. |
| [RELEASING.md](RELEASING.md) | npm/package release flow. |
| [RELEASING-MAC.md](RELEASING-MAC.md) | macOS app (Sparkle) release flow. |
| [npm-publish-with-1password.md](npm-publish-with-1password.md) | Publishing to npm via 1Password auth. |
| [mac-app.md](mac-app.md) | macOS app notes. |
| [update-changelog.md](update-changelog.md) | Changelog update workflow. |
| [windows.md](windows.md) | Windows-specific notes. |
| [concurrency.md](concurrency.md) | Swift concurrency reference notes (skill support material). |

## The 30-second summary

- **`AGENTS.MD`** holds the hard rules. It is symlinked to `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, and `~/.claude/AGENTS.md`, so every agent session loads it.
- **`skills/`** holds ~49 skills. Each `skills/<name>/SKILL.md` has YAML front matter whose `description` is a terse trigger phrase. Agents match the phrase to route a task to the right workflow.
- **`scripts/`** holds portable helpers (`committer`, `validate-skills`, `docs-list.ts`, `browser-tools.ts`) with no repo-specific imports.
- **`hooks/`** holds local git guardrails; `hooks/pre-commit` runs skill validation.
- **`docs/`** (this folder) holds longer-form documentation that does not belong in the terse rules file.
