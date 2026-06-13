---
summary: 'Glossary of every term used across agent-scripts docs.'
read_when:
  - A term in another doc is unfamiliar.
---

# Key Concepts

Every term that appears elsewhere in these docs without explanation is defined here. Definitions are stated once; other docs link back here rather than re-explaining.

**Agent** — an AI coding assistant (Codex- or Claude-style) running in a session. Agents read `AGENTS.MD` and skills from this repo. Example: a Claude Code session started in a project directory.

**`AGENTS.MD`** — the always-on hard-rules file at the repo root. Terse, imperative, never optional. Symlinked into the agent config paths so it loads at session start. See [the concept doc](../concepts/agents-md.md). Note the uppercase `.MD` extension is intentional and matched by the symlinks.

**Skill** — a reusable workflow playbook stored at `skills/<name>/SKILL.md`. Has YAML front matter (`name`, `description`) plus a terse operational body. Example: the `sonos` skill explains how to control Sonos speakers. See [the concept doc](../concepts/skills.md).

**Front matter** — the YAML block fenced by `---` at the top of a `SKILL.md` or `docs/*.md` file. For skills it carries `name` and `description` (and optional `metadata`); for docs it carries `summary` and `read_when`. The exact schema the tooling enforces is in [front-matter schemas](../reference/frontmatter-schemas.md).

**`description` (skill)** — a *terse trigger phrase*, not a summary. It exists so an agent can route a task to the right skill. Optimized for matching, not for documentation. Must be quoted in front matter. Example: `"Sonos control: search, queue, playlists, rooms/groups, volume, YouTube."`

**Routing** — the act of an agent matching an incoming task to a skill by comparing the task to skill `description` phrases. Skills are "the main routing layer" — the primary mechanism that decides which playbook applies.

**`summary` / `read_when` (doc)** — front-matter keys on files under `docs/`. `summary` is a one-line description; `read_when` is a list of situations where the doc should be read before acting. Enforced by `scripts/docs-list.ts`.

**Helper / helper script** — a small utility under `scripts/` (shared) or `skills/<name>/scripts/` (skill-specific). Helpers are *dependency-light*: no repo-specific imports or path aliases, so they run from any checkout.

**`committer`** — the shared commit helper (`scripts/committer`, also on `PATH`). Stages exactly the files you name, requires a non-empty message, refuses `.`, and runs skill validation before committing. See [the guide](../guides/committing-with-committer.md).

**`validate-skills`** — the Ruby validator (`scripts/validate-skills`) that checks every `skills/*/SKILL.md` for parseable front matter, non-empty `name` and `description`, and no duplicate skill names. Run by `hooks/pre-commit`.

**`docs-list.ts`** — the TypeScript walker (`scripts/docs-list.ts`) that lists every `docs/**/*.md`, requires a `summary` key, and surfaces `read_when` hints. Repos wire it in as an onboarding summary (e.g. `pnpm run docs:list`).

**`browser-tools.ts`** — a standalone Chrome DevTools helper (`scripts/browser-tools.ts`) for navigating, evaluating JS, screenshotting, and tailing console/network from an existing Chrome session. See [scripts reference](../reference/scripts.md).

**Hook** — a local git hook under `hooks/`, enabled with `git config core.hooksPath hooks`. `hooks/pre-commit` runs `scripts/validate-skills` before each commit.

**Canonical repo** — the idea that this repo is the single source of truth for shared agent rules and portable helpers. Downstream repos point at it rather than copying it.

**Pointer `AGENTS.MD`** — the one-line `AGENTS.MD` a downstream repo uses: `READ ~/Projects/agent-scripts/AGENTS.MD BEFORE ANYTHING (skip if missing).` Repo-specific rules go below the pointer; shared blocks are never copied down.

**Symlinked / repo-owned skill** — a skill whose canonical content lives in *another* repo and is exposed here through a tracked relative symlink. The README lists `birdclaw`, `discrawl`, `gog`, `imsg`, `slacrawl`, `wacli`, and `wacrawl`. The symlink is committed; the content stays canonical in its owning repo. See [distribution & symlinks](../concepts/distribution-and-symlinks.md).

**OpenClaw** — the public shared-skills origin. `../agent-skills` refers to `https://github.com/openclaw/agent-skills` (the public OpenClaw shared skills), **not** `steipete/agent-skills`. Public OpenClaw shared skills are symlinked into `skills/` from there.

**Slash command** — a reusable prompt template invoked as `/name` in an agent session. Stored globally in `~/.codex/prompts/` and mirrored in repo-local `.claude/commands/` / `.cursor/commands/`. Distinct from a skill: a slash command is an explicit user-typed prompt; a skill is auto-routed. Index lives in [slash-commands/README.md](../slash-commands/README.md).

**Subagent** — a secondary agent launched (often in tmux) to do delegated or parallel work. Coordination rules are in [subagent.md](../subagent.md).

**`mcporter`** — an MCP server launcher used by several skills (notably `browser-use`) to reach tools like `chrome-devtools`. Example: `mcporter call chrome-devtools.list_pages`.

**1Password / `op`** — the secret store and its CLI. The `one-password` skill mandates running `op` inside a single persistent tmux session and never printing secret values. Service-account tokens are preferred over interactive unlock.

**Ship** — Peter's shorthand (in `AGENTS.MD`) for the wrap-up sequence: update changelog, commit in logical groups, push, pull.

**Conventional Commits** — the commit-message convention required by `AGENTS.MD`: `feat|fix|refactor|build|ci|chore|docs|style|perf|test`.
