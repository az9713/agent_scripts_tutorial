---
summary: 'What AGENTS.MD is, how it loads, and the rule categories it contains.'
read_when:
  - You need to understand or edit the shared hard rules.
---

# AGENTS.MD — the rules file

`AGENTS.MD` is the always-on hard-rules file at the repo root. It is the single most important file here: it is loaded into **every** agent session and governs how agents behave across all of Peter's workspaces.

## What it is

A terse, imperative rulebook. The first line sets the tone for the whole file:

> Work style: telegraph; noun-phrases ok; drop grammar; min tokens.

Everything is written to minimize tokens because the file rides in the agent's context on every turn. It is rules only — workflows and tool details belong in [skills](skills.md), and long explanations belong in `docs/` (here).

## How it loads

`AGENTS.MD` is exposed to agents through symlinks created during setup:

```
~/.codex/AGENTS.md   -> ~/Projects/agent-scripts/AGENTS.MD
~/.claude/CLAUDE.md  -> ~/Projects/agent-scripts/AGENTS.MD
~/.claude/AGENTS.md  -> ~/Projects/agent-scripts/AGENTS.MD
```

Claude reads `CLAUDE.md`; Codex reads `AGENTS.md`. Pointing all three at the one canonical `AGENTS.MD` means there is a single file to keep correct. (The uppercase `.MD` on the canonical file is intentional; the symlinks present the lowercase names each tool expects.)

Downstream repos do **not** get this file copied in. They use a *pointer* `AGENTS.MD` instead — see [Distribution & symlinks](distribution-and-symlinks.md).

## The rule categories

The file is organized into sections. Knowing the section tells you where a new rule belongs.

### Core
Workspace conventions and global guardrails: where repos live (`~/Projects`, OSS under `~/Projects/oss`), what `../agent-skills` means (the OpenClaw public repo), the meaning of "make a note" (a terse edit here), what `ship` means (changelog → grouped commits → push → pull), release discipline (version bumps only on explicit request; a release is a GitHub Release), changelog style, and a strong **confidentiality** rule (never expose non-public organizational information).

### Routing
Which tool/skill to reach for in ambiguous situations: screenshots from `~/Desktop`/`~/Downloads`, live-UI bugs verified through the existing-Chrome `browser-use` path (no silent Playwright fallback), secrets via `one-password`, test Google account, OpenClaw deployment accounts.

### Project Defaults
How to make changes inside a project: stage upstream files in `/tmp/` then cherry-pick (never overwrite tracked files), add a regression test when it fits, **delete old paths by default** (keep compat only with an explicit contract), use the repo's own package manager, read repo docs before coding, comment tricky logic, health-check new dependencies.

### PR / CI
GitHub etiquette: prefer shimmed `gh`/`gitcrawl gh` for broad reads, use `gh pr view/diff` over web search, prefer fixing a PR over closing-and-recommitting, run `autoreview` before landing, thank contributors in `CHANGELOG.md`, preserve contributor credit with `Co-authored-by`, and the closeout recap rules.

### Runtime Safety
Shell and secret-handling hard limits: zsh array/`status` pitfalls, never inline shell/backticks into public GitHub bodies (use a temp file + `--body-file`), fetch PR/issue bodies via REST + `jq -r`, never dump secrets with `env`/`set`/`export -p`, unset token env vars for public `gh` writes after touching secrets.

### Git
The git contract: work in the cwd repo, no worktrees from CLI unless asked, push only when asked, no destructive ops (`reset --hard`, `clean`, `restore`, `rm`) without explicit consent, Conventional Commits, prefer the `committer` helper, no amend unless asked, leave the user on the branch they expect.

## How agents use it

These rules are *enforced by the agent following them*, with two mechanical backstops:

- **`committer` + `hooks/pre-commit`** enforce the skill-validation and safe-staging parts at commit time.
- **CI** re-checks shell-helper syntax and the one build-backed skill on every push/PR.

Everything else (git consent, secret handling, PR etiquette) is behavioral: the agent reads the rule and complies. That is precisely why the file must stay terse and unambiguous.

## Editing AGENTS.MD

- Keep it to **hard rules only**. If you are describing a workflow or a tool, it belongs in a skill.
- Match the telegraphic style: noun phrases, dropped grammar, minimum tokens.
- Put the rule in the section that matches its category (above).
- There is intentionally **no separate `CLAUDE.md` in this repo** — `AGENTS.MD` is the one file. "Make a note" means a terse edit here.
- For user-visible behavior changes, add a `CHANGELOG.md` entry.

See the [authoring guide](../guides/authoring-a-skill.md) for the parallel rules on editing skills, and [front-matter schemas](../reference/frontmatter-schemas.md) for the YAML the tooling validates.
