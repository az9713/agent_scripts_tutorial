---
summary: 'Canonical-repo model: how rules and skills reach other repos via symlinks and pointers.'
read_when:
  - Understanding the canonical-repo + symlink layout.
  - Setting up or syncing a downstream repo.
---

# Distribution & symlinks

agent-scripts is **canonical**: it is the single source of truth for shared agent rules and portable helpers. Nothing about its distribution involves copying content around — it is all references (symlinks) and pointers. This is what keeps many repos consistent without drift.

There are three distinct symlink/pointer relationships. Keeping them straight is the key to understanding the layout.

## 1. Global config → this repo

The agent tools look for config in fixed locations. Symlinks point those locations at this repo, so every session loads the canonical files:

```
~/.codex/skills    -> ~/Projects/agent-scripts/skills
~/.claude/skills   -> ~/Projects/agent-scripts/skills
~/.codex/AGENTS.md -> ~/Projects/agent-scripts/AGENTS.MD
~/.claude/CLAUDE.md -> ~/Projects/agent-scripts/AGENTS.MD
~/.claude/AGENTS.md -> ~/Projects/agent-scripts/AGENTS.MD
```

One canonical `AGENTS.MD` and one canonical `skills/` directory serve both Codex and Claude.

## 2. Downstream repos → this repo (pointer, not symlink)

Other project repos do **not** symlink or copy the rules. They use a one-line *pointer* `AGENTS.MD`:

```text
READ ~/Projects/agent-scripts/AGENTS.MD BEFORE ANYTHING (skip if missing).
```

Repo-specific rules go **below** that line. The shared blocks are never copied down. This means:

- A change to the shared rules here is instantly in effect everywhere — downstream repos read the live canonical file.
- Each downstream repo still owns its local rules, appended under the pointer.
- "skip if missing" keeps the pointer harmless on machines that don't have this repo checked out.

See the [syncing guide](../guides/syncing-downstream-repos.md) for the full downstream workflow.

## 3. Repo-owned skills → here (tracked symlinks)

Some skills are owned by *other* repos but exposed here so that `skills/` presents the complete set. These are **tracked relative symlinks** committed into this repo:

```text
skills/autoreview -> ../../agent-skills/skills/autoreview
skills/discrawl   -> ../../discrawl/.agents/skills/discrawl
```

Two flavors:

- **Public OpenClaw shared skills** live in `../agent-skills` (which is `https://github.com/openclaw/agent-skills` — *not* `steipete/agent-skills`) and are symlinked in.
- **Repo-owned skills** stay canonical in their own repo and are symlinked in the same way.

The README lists the current repo-owned symlinked skills: `birdclaw`, `discrawl`, `gog`, `imsg`, `slacrawl`, `wacli`, and `wacrawl`.

> **Note for Windows / archive copies:** symlinks may not survive a `git archive` download or a checkout on a filesystem without symlink support. In that case these entries appear as empty or broken directories. The canonical content always lives in the owning repo; re-clone with symlink support to restore them. Edit a symlinked skill in its *owning* repo, never through the link here.

## Why this design

- **No drift.** One canonical copy means rules can't silently diverge across repos.
- **Clear ownership.** A repo-owned skill is edited where it lives; this repo only re-exposes it.
- **Cheap propagation.** Updating downstream is "pull here first," not "copy files into N repos."

The tradeoffs and the reasoning are recorded in [ADR 0002](../architecture/adr/0002-canonical-repo-with-symlinks.md).

## Helper sync (the one exception to "never copy")

A few `scripts/` helpers are deliberately kept **byte-identical** across repos (e.g. guardrail helpers synced with sibling product repos). For those, changes are copied both directions on purpose. This is the only sanctioned copying, and it applies only to helpers explicitly meant to stay identical. See the [syncing guide](../guides/syncing-downstream-repos.md).
