---
summary: 'How to commit safely in this repo using the committer helper.'
read_when:
  - Committing changes in agent-scripts.
---

# Commit with `committer`

`scripts/committer` is the safe commit path for this repo (and the repos that share it). It exists to make agent commits precise and hard to get wrong: it stages exactly what you name, refuses footguns, and validates skills before committing.

## Goal

Commit a known set of files with a Conventional-Commits message, with skill validation enforced.

## Usage

```bash
scripts/committer "<commit message>" "<file>" ["<file>" ...]
# or, if it's on PATH:
committer "<commit message>" "<file>" ["<file>" ...]
```

With the stale-lock escape hatch:

```bash
scripts/committer --force "<commit message>" "<file>" ["<file>" ...]
```

`AGENTS.MD` says: prefer the helper; if a repo has its own `./scripts/committer`, use that one.

## What it does, in order

1. **Validates arguments.** Requires a message plus at least one file. Refuses an empty/whitespace message. If the first argument is actually an existing path, it errors (you forgot the message). Refuses `.` as a file (that would stage the whole repo and defeat the guardrail).
2. **Checks each file exists** — or, for deletions, that it still exists in the index or `HEAD`.
3. **Resets the index** with `git restore --staged :/`, then stages *only* your listed paths with `git add -A -- <files>`. This guarantees nothing you didn't name gets committed.
4. **Bails if nothing is staged** (prints a warning and exits non-zero).
5. **Commits** with `git commit -m "<message>" -- <files>`.
6. **`--force` recovery:** if the commit fails because of a stale `.git/index.lock`, it removes that lock and retries once.
7. **Reports** `Committed "<message>" with <N> files`.

> Skill validation: the [`hooks/pre-commit`](../concepts/scripts-and-helpers.md) hook runs `scripts/validate-skills` on every commit when `core.hooksPath` is set to `hooks`. Enable it once with `git config core.hooksPath hooks` so the gate applies to `committer` and to plain `git commit` alike.

## Examples

Commit a single skill edit:

```bash
scripts/committer "docs: tighten sonos description" skills/sonos/SKILL.md
```

Commit a multi-file feature:

```bash
scripts/committer "feat: add smart-lights skill" \
  skills/smart-lights/SKILL.md \
  skills/smart-lights/scripts/lights
```

Stage a deletion:

```bash
rm skills/old-skill/SKILL.md
scripts/committer "chore: remove old-skill" skills/old-skill/SKILL.md
```

Recover from a stale lock:

```bash
scripts/committer --force "fix: re-commit after stale lock" scripts/browser-tools.ts
```

## Commit message style

Use Conventional Commits (`AGENTS.MD` Git rules): `feat|fix|refactor|build|ci|chore|docs|style|perf|test`. Preserve contributor credit with a `Co-authored-by:` trailer when committing someone else's work.

## Verification

```bash
git log -1 --stat
```

Confirm the message and that exactly the files you named are in the commit.

## Troubleshooting this task

| Symptom | Cause | Fix |
|---------|-------|-----|
| `first argument looks like a file path` | You passed a file before the message. | Put the quoted message first. |
| `"." is not allowed` | You tried to stage everything. | List explicit paths. |
| `no staged changes detected` | The named files have no changes. | Check `git status`; name files that actually changed. |
| `Unable to create .git/index.lock` | A previous git process left a lock. | Re-run with `--force`. |
| Commit blocked by validation | A `SKILL.md` is malformed. | Run `scripts/validate-skills`, fix the reported file. |

After landing, push only when you intend to (`git push`) — `AGENTS.MD` forbids pushing unless asked.
