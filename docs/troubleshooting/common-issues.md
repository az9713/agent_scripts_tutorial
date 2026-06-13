---
summary: 'Top issues working in agent-scripts: symptom, cause, fix.'
read_when:
  - Something broke and you want a fast resolution.
---

# Common issues

Each entry is symptom → cause → fix, with exact commands. Ordered roughly by how often they bite.

## Skill validation fails: "front matter must start on the first line"

**Symptom**
```
Skill validation failed:
- skills/foo/SKILL.md: front matter must start on the first line and close with ---
```
**Cause** A blank line, a byte-order mark (BOM), or stray characters appear before the opening `---`. The validator requires `---` as the literal first line.
**Fix** Make `---` line 1. If a BOM is suspected:
```bash
sed -n '1p' skills/foo/SKILL.md | xxd | head -1   # look for ef bb bf at the start
```
Remove the BOM / leading blank line, then re-run `scripts/validate-skills`.

## Skill validation fails: "missing non-empty string field: description"

**Symptom** Validator reports a missing `name` or `description`.
**Cause** The field is absent, empty, or an unquoted value with a special character (`:`, `#`) that YAML parsed as something other than a string.
**Fix** Ensure both fields exist and `description` is **quoted**:
```yaml
description: "Foo control: do, list, verify."
```
Re-run `scripts/validate-skills`.

## Skill validation fails: "duplicate skill name"

**Symptom**
```
- skills/bar/SKILL.md: duplicate skill name "foo" also used by skills/foo/SKILL.md
```
**Cause** Two `SKILL.md` files declare the same `name`.
**Fix** Rename one skill's `name` (and ideally its directory) to be unique.

## `committer` refuses to commit

**Symptom** One of: `first argument looks like a file path`, `"." is not allowed`, `commit message must not be empty`, `no staged changes detected`.
**Cause** Usage mistake — message not first, `.` passed, empty message, or the named files have no changes.
**Fix** Run as `committer "<message>" <explicit files…>`. Confirm the files actually changed with `git status -sb`. See [the committing guide](../guides/committing-with-committer.md).

## `committer` fails on a stale index lock

**Symptom**
```
Unable to create '.../.git/index.lock': File exists.
```
**Cause** A previous git process exited without removing the lock.
**Fix** Re-run with `--force`, which removes the detected stale lock and retries once:
```bash
scripts/committer --force "<message>" <files…>
```
If that still fails, no git process should be running — remove it manually after confirming: `rm -f .git/index.lock`.

## A repo-owned skill directory is empty or broken

**Symptom** `skills/discrawl` (or `birdclaw`, `gog`, `imsg`, `slacrawl`, `wacli`, `wacrawl`) is empty, or `SKILL.md` is missing there.
**Cause** These are tracked symlinks to other repos. Symlinks don't survive archive downloads or symlink-unaware filesystems (common on Windows). The canonical content lives in the owning repo.
**Fix** Re-clone with symlink support, ensure the owning repo (and `../agent-skills` for OpenClaw skills) is checked out alongside this one, and never edit these through the link — edit them in their owning repo. See [Distribution & symlinks](../concepts/distribution-and-symlinks.md).

## Agent doesn't pick up the rules or skills

**Symptom** An agent ignores `AGENTS.MD` rules or can't find skills.
**Cause** The global symlinks are missing or point to the wrong place.
**Fix** Recreate them (see [Quickstart](../getting-started/quickstart.md)) and verify:
```bash
ls -l ~/.claude/CLAUDE.md ~/.claude/skills ~/.codex/AGENTS.md ~/.codex/skills
```
Each must resolve into `~/Projects/agent-scripts`.

## TS helper fails with "cannot find module"

**Symptom** `docs-list.ts` or `browser-tools.ts` throws a module-resolution error.
**Cause** Run from a bare copy of the repo with no local `package.json`, so global modules aren't on the resolution path.
**Fix** Point Node at global modules:
```bash
NODE_PATH=$(npm root -g) pnpm tsx scripts/browser-tools.ts --help
```
Or run with `bun scripts/browser-tools.ts --help`. See [Prerequisites](../getting-started/prerequisites.md).

## CI fails on shell helper syntax

**Symptom** The `smoke` job fails at "Check shell helper syntax."
**Cause** A bash helper under `skills/*/scripts/` has a syntax error; CI runs `bash -n` on every such file whose first line mentions `bash`.
**Fix** Reproduce locally and fix:
```bash
bash -n skills/<name>/scripts/<helper>
```

## CI fails on the video-transcript smoke test

**Symptom** The `smoke` job fails after `npm ci` in `skills/video-transcript-downloader`.
**Cause** A dependency or API change broke the import check (`YoutubeTranscript.fetchTranscript`) or `./scripts/vtd.js transcript --help`.
**Fix** Reproduce in that directory:
```bash
cd skills/video-transcript-downloader && npm ci
node -e "import('youtube-transcript-plus').then(m => console.log(typeof m.YoutubeTranscript?.fetchTranscript))"
./scripts/vtd.js transcript --help
```
Update the dependency or helper, add a `CHANGELOG.md` entry, and re-run CI.

## `op` (1Password) commands hang or fail to stay signed in

**Symptom** `op` prompts repeatedly or reports "account is not signed in."
**Cause** Each shell call gets a fresh TTY; `op` must run inside one persistent tmux session, and service-account reads require an explicit `--vault`.
**Fix** Follow the `one-password` skill: one named tmux session for the whole task, prefer the service-account token with an explicit vault, never start a second session to retry. Use `sag` to call Peter if an interactive unlock times out.
