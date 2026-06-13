---
summary: 'Clone, wire up, validate, and make a first skill edit in under 15 minutes.'
read_when:
  - You want the repo working and validated quickly.
---

# Quickstart

Goal: clone the repo, wire it into the agent config, validate skills, and make a first edit — end to end, without reading anything else. Every command is shown with expected output.

## 1. Clone into the canonical location

```bash
mkdir -p ~/Projects
git clone https://github.com/steipete/agent-scripts.git ~/Projects/agent-scripts
cd ~/Projects/agent-scripts
```

## 2. Wire up the global symlinks

These make every agent session load the shared rules and skills.

```bash
mkdir -p ~/.claude ~/.codex

ln -sfn ~/Projects/agent-scripts/skills   ~/.claude/skills
ln -sfn ~/Projects/agent-scripts/skills   ~/.codex/skills
ln -sfn ~/Projects/agent-scripts/AGENTS.MD ~/.claude/CLAUDE.md
ln -sfn ~/Projects/agent-scripts/AGENTS.MD ~/.claude/AGENTS.md
ln -sfn ~/Projects/agent-scripts/AGENTS.MD ~/.codex/AGENTS.md
```

Verify the links resolve:

```bash
ls -l ~/.claude/skills ~/.claude/CLAUDE.md
```

Expected (paths abbreviated):

```
~/.claude/skills -> ~/Projects/agent-scripts/skills
~/.claude/CLAUDE.md -> ~/Projects/agent-scripts/AGENTS.MD
```

## 3. Validate every skill

```bash
scripts/validate-skills
```

Expected output:

```
Validated 49 skill(s).
```

(The exact count tracks the number of `skills/*/SKILL.md` files.) A failure prints `Skill validation failed:` followed by `- <path>: <reason>` lines and exits non-zero.

## 4. Enable the pre-commit hook (recommended)

This runs skill validation automatically before each commit, so a malformed `SKILL.md` can never land.

```bash
git config core.hooksPath hooks
```

Verify:

```bash
git config core.hooksPath
```

Expected:

```
hooks
```

## 5. List the docs (optional sanity check)

```bash
pnpm tsx scripts/docs-list.ts
# or: bun scripts/docs-list.ts
```

Expected: a list of `docs/**/*.md` files, each followed by its `summary`, and `Read when:` hints where present. Files missing a `summary` are flagged `[summary key missing]`.

## 6. Make your first edit — a trivial skill tweak

Edit any skill's description, then re-validate to see the loop:

```bash
# Make a change to a SKILL.md, then:
scripts/validate-skills
```

If you introduced a YAML error or removed `description`, validation fails and tells you exactly which file and why. Fix it, re-run until you see `Validated N skill(s).`

## 7. Commit with the safe helper

```bash
scripts/committer "docs: tweak sonos skill description" skills/sonos/SKILL.md
```

Expected output:

```
Committed "docs: tweak sonos skill description" with 1 files
```

`committer` stages *only* the files you list, refuses an empty message, refuses `.`, and runs skill validation before committing. Push only when you intend to: `git push`.

## You're set

- Add or edit skills → [Author a skill](../guides/authoring-a-skill.md)
- Understand the rules file → [AGENTS.MD](../concepts/agents-md.md)
- Full newcomer walkthrough → [Onboarding](onboarding.md)
