---
summary: 'How to propagate shared rules and helpers from this canonical repo to other repos.'
read_when:
  - Propagating shared rules/helpers to other repos.
  - Setting up a new downstream repo.
---

# Sync downstream repos

This repo is canonical for shared agent rules and portable helpers. "Syncing" means making downstream repos reference the canonical rules and (for the few helpers meant to stay identical) carry the same helper bytes. The model is described conceptually in [Distribution & symlinks](../concepts/distribution-and-symlinks.md); this guide is the operational checklist.

## Goal

A downstream repo that loads the shared rules via a pointer, keeps its own rules below the pointer, and carries any byte-identical helpers without drift.

## Prerequisites

- This repo checked out at `~/Projects/agent-scripts`.
- Write access to the downstream repo.

## Set up a new downstream repo

### 1. Add the pointer `AGENTS.MD`

The downstream repo's `AGENTS.MD` must **start** with the pointer line:

```text
READ ~/Projects/agent-scripts/AGENTS.MD BEFORE ANYTHING (skip if missing).
```

### 2. Put repo-specific rules below the pointer

Local rules go underneath. **Never copy the shared blocks** from this repo's `AGENTS.MD` into the downstream file — the pointer already pulls them in live.

### 3. (If used) wire in the helpers

If the repo uses the shared helpers, add them and the hook:

```bash
git config core.hooksPath hooks   # if the repo carries hooks/pre-commit
```

## Recurring sync workflow

Run this whenever you propagate changes:

1. **Pull latest here first.**
   ```bash
   cd ~/Projects/agent-scripts && git pull --ff-only
   ```
2. **Confirm each target repo starts with the pointer.** If a target's `AGENTS.MD` is missing the pointer line, add it; preserve the repo-local rules below it.
3. **Preserve repo-local rules.** Edits go *below* the pointer, never into the shared region.
4. **Copy helper changes only when the helper is meant to stay byte-identical.** This is the one sanctioned form of copying. For helpers that are explicitly synced with sibling repos (guardrail helpers, runner-adjacent scripts), copy the change both directions so the bytes match. Helpers that are not meant to be identical are not copied.
5. **Keep helpers portable.** No repo-specific imports or path aliases — a synced helper must run unchanged in every repo that carries it.

## Submodules

For repos that include this (or a sibling) as a submodule:

1. Repeat the pointer check **inside** each subrepo.
2. Push those changes in the subrepo.
3. Bump the submodule SHAs in the parent repo so it points at the updated commit.

## Verification

- Downstream `AGENTS.MD` first line is the pointer; local rules remain below it.
- Byte-identical helpers match across repos:
  ```bash
  diff ~/Projects/agent-scripts/scripts/committer <downstream>/scripts/committer
  ```
  No output means they match.
- Skills still validate in any repo that carries them: `scripts/validate-skills`.

## What not to do

- Do **not** copy the shared rule blocks into a downstream `AGENTS.MD`. Use the pointer.
- Do **not** edit a [symlinked repo-owned skill](../concepts/distribution-and-symlinks.md) through the link — edit it in its owning repo.
- Do **not** add repo-specific imports to a portable helper.
