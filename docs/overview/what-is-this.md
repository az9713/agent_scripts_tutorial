---
summary: 'What agent-scripts is, the mental model, and how the five components fit together.'
read_when:
  - You are new to the repo and need the big picture.
---

# What is agent-scripts?

**agent-scripts is the single source of truth for how Peter's AI coding agents behave.** It is a configuration repository: it ships rules, reusable workflow "skills", and small portable helper scripts that Codex- and Claude-style agents read at the start of (and during) a session. There is no application to run — the deliverable is *consistent, safe, well-routed agent behavior* across many separate project checkouts.

## The mental model

Think of an AI agent as a new contractor who shows up to every job with no memory of your house rules. agent-scripts is the binder you hand them at the door:

- The **first page** (`AGENTS.MD`) is the non-negotiable house rules: never do destructive git without asking, never print secrets, use Conventional Commits, and so on.
- The **tabbed sections** (`skills/`) are step-by-step playbooks for specific jobs: "how to control Sonos," "how to read a 1Password secret," "how to release a Mac app." The contractor only flips to a tab when the current job matches it.
- The **tools on the truck** (`scripts/`) are small, dependency-free utilities the contractor can run anywhere — they don't assume anything about the specific house.
- The **inspector at the door** (`hooks/`) checks the work before it's committed.

The binder lives in one canonical place and is handed out by reference (symlinks), so every job site sees the same rules without copy-pasting them.

## The five components

| Component | Path | What it is | Loaded how |
|-----------|------|-----------|-----------|
| Hard rules | `AGENTS.MD` | Terse, always-on rules for git, secrets, PR/CI, runtime safety. | Symlinked into `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.claude/AGENTS.md`. |
| Skills | `skills/<name>/SKILL.md` | ~49 task playbooks with YAML front matter for routing. | Discovered via `~/.claude/skills` / `~/.codex/skills` symlinks to `skills/`. |
| Helpers | `scripts/` | Portable, dependency-light utilities. | Run directly; some go on `PATH` (e.g. `committer`). |
| Guardrails | `hooks/` | Local git hooks. | `git config core.hooksPath hooks`. |
| Long docs | `docs/` | Documentation too long for the rules file. | Read on demand. |

## How it all fits together

A typical session flows like this:

1. **Session start.** The agent loads `AGENTS.MD` (via the `CLAUDE.md`/`AGENTS.md` symlink) — the always-on hard rules.
2. **Task arrives.** The agent looks at the available skill descriptions (each `SKILL.md`'s front-matter `description` is a terse trigger phrase). If the task matches one — "play something on the kitchen Sonos," "triage the GitHub queue" — it opens that `SKILL.md` and follows it.
3. **Execution.** The skill body gives operational steps, often invoking a helper under `skills/<name>/scripts/` or a shared helper under `scripts/` (e.g. `committer` to commit, `browser-tools.ts` to drive Chrome).
4. **Commit.** When the agent commits, `hooks/pre-commit` runs `scripts/validate-skills` to ensure every `SKILL.md` still has valid front matter and no duplicate names. CI (`.github/workflows/ci.yml`) re-checks shell-helper syntax and smoke-tests the one skill with a build (`video-transcript-downloader`).
5. **Distribution.** Because the rules and skills are exposed to downstream repos by symlink (and downstream repos use a one-line pointer `AGENTS.MD`), a change here propagates without copy-paste drift.

## What this repo is *not*

- It is **not** a deployable service or library. Nothing here is `npm install`-ed by end users.
- It is **not** where downstream repos keep their own rules. Downstream repos use a *pointer* `AGENTS.MD` (`READ ~/Projects/agent-scripts/AGENTS.MD BEFORE ANYTHING`) and add repo-specific rules below it; they never copy the shared blocks.
- It is **not** a place for verbose prose. `AGENTS.MD` and skill bodies are deliberately terse to conserve the agent's prompt budget. Long-form explanation lives in `docs/` (here).

Continue to **[Key concepts](key-concepts.md)** for the glossary, or **[Skills — the routing layer](../concepts/skills.md)** for how routing actually works.
