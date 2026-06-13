---
summary: 'ADR 0002 — one canonical repo distributed by symlinks and pointer files, never by copy.'
read_when:
  - You want the rationale for the symlink/pointer distribution model.
---

# ADR 0002 — Canonical repo distributed by symlinks and pointers

**Status:** Accepted

## Context

Shared agent rules and skills must be consistent across two agent runtimes (Claude, Codex) and many project repos. Copying the rules into each location guarantees drift: copies fall out of sync, and it becomes unclear which is authoritative. We need a single source of truth that propagates without manual copying.

A secondary need: some skills are genuinely *owned* by other repos (a project that ships its own agent skill) but should still appear in the unified `skills/` set.

## Decision

Treat this repo as **canonical** and distribute it by reference, in three forms:

1. **Global config symlinks.** `~/.claude/CLAUDE.md`, `~/.claude/AGENTS.md`, `~/.codex/AGENTS.md` point at the one `AGENTS.MD`; `~/.claude/skills` and `~/.codex/skills` point at `skills/`.
2. **Pointer `AGENTS.MD` in downstream repos.** Downstream repos do not copy rules; their `AGENTS.MD` starts with `READ ~/Projects/agent-scripts/AGENTS.MD BEFORE ANYTHING (skip if missing).` and adds local rules below.
3. **Tracked relative symlinks for repo-owned skills.** Skills owned elsewhere (`birdclaw`, `discrawl`, `gog`, `imsg`, `slacrawl`, `wacli`, `wacrawl`, plus public OpenClaw skills via `../agent-skills`) are exposed here as committed symlinks; their content stays canonical in the owning repo.

The one sanctioned exception to "never copy" is helpers explicitly meant to stay **byte-identical** across repos; those are copied both directions deliberately.

## Consequences

**Positive**
- No drift: one canonical `AGENTS.MD` and one `skills/` serve everything.
- Clear ownership: a repo-owned skill is edited where it lives.
- Cheap propagation: update downstream = "pull here first," not "copy into N repos."
- "skip if missing" keeps the pointer harmless on machines without the repo.

**Negative / costs**
- **Symlink fragility.** Symlinks may not survive archive downloads or symlink-unaware filesystems (e.g. some Windows setups), where repo-owned skills appear empty/broken. Recovery is to re-clone with symlink support; canonical content is never lost because it lives in the owning repo.
- **Setup step required.** New machines must create the global symlinks (see [Quickstart](../../getting-started/quickstart.md)).
- **Editing-through-link hazard.** Editing a symlinked skill through the link instead of in its owning repo is a mistake; the docs call this out explicitly.

## Alternatives considered

- **Copy rules into each repo.** Rejected: guaranteed drift, unclear authority.
- **Git submodules for everything.** Rejected as the default: heavier workflow; submodules are still used where a repo genuinely nests another, with the same pointer check applied inside.
- **A package/registry distribution.** Rejected: overkill for prompt/config material that two local agent runtimes read from fixed paths.
