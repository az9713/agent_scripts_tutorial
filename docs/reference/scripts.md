---
summary: 'Complete reference for every helper script: arguments, behavior, exit codes.'
read_when:
  - You need exact arguments or behavior of a helper.
---

# Scripts reference

Complete reference for the shared helpers in `scripts/`, plus the hook and CI that run them. For the conceptual overview see [Scripts & helpers](../concepts/scripts-and-helpers.md).

## `scripts/committer`

Safe commit helper (bash).

**Usage**

```
committer [--force] "<commit message>" "<file>" ["<file>" ...]
```

**Arguments**

| Arg | Required | Meaning |
|-----|----------|---------|
| `--force` | no | If the commit fails on a stale `.git/index.lock`, remove that lock and retry once. |
| message | yes | Non-empty commit message; must be the first positional arg. |
| file… | yes (≥1) | Explicit paths to stage and commit. `.` is rejected. |

**Behavior**
1. Disables glob expansion (`set -f`) so bracketed paths are safe.
2. Errors if fewer than 2 args, if the message is empty/whitespace, if the first arg is an existing path, or if any file is `.`.
3. For each file, requires it to exist on disk, in the index, or in `HEAD` (so deletions can be staged).
4. `git restore --staged :/` to clear the index, then `git add -A -- <files>`.
5. Exits non-zero with a warning if nothing is staged.
6. `git commit -m "<message>" -- <files>`; with `--force`, clears a detected stale lock and retries once.

**Exit codes**

| Code | Meaning |
|------|---------|
| `0` | Committed; prints `Committed "<msg>" with <N> files`. |
| `1` | Empty message, missing file, `.` rejected, nothing staged, or commit failed. |
| `2` | Usage error (too few arguments). |

## `scripts/validate-skills`

Skill front-matter validator (ruby; uses the `yaml` stdlib).

**Usage**

```
scripts/validate-skills
```

Runs from the repo root (it `cd`s to `git rev-parse --show-toplevel`).

**Checks** every `skills/*/SKILL.md` for:
- Front matter starting on line 1 and closing with `---` (CRLF tolerated).
- Front matter parsing as a YAML mapping.
- `name` and `description` present and non-empty strings.
- No duplicate `name` across skills.

**Exit codes**

| Code | Meaning |
|------|---------|
| `0` | All valid; prints `Validated N skill(s).` Also `0` (with a warning) if no skill files exist. |
| `1` | One or more failures; prints `Skill validation failed:` then `- <path>: <reason>` per error. |

**Failure reasons** include: `front matter must start on the first line and close with ---`, `front matter must be a YAML mapping`, `YAML: <problem> at line L column C`, `missing non-empty string field: name|description`, and `duplicate skill name "<n>" also used by <path>`.

## `scripts/docs-list.ts`

Docs inventory walker (TypeScript; `#!/usr/bin/env tsx`).

**Usage**

```
pnpm tsx scripts/docs-list.ts
# or
bun scripts/docs-list.ts
```

**Behavior**
- Recurses `docs/`, skipping dotfile entries and the `archive` and `research` directories.
- For each `*.md`, parses front matter and prints `path - <summary>`, then `  Read when: <hint; hint>` when `read_when` is present.
- Files without a `summary` are printed with a reason: `[missing front matter]`, `[unterminated front matter]`, or `[summary key missing]` / `[summary is empty]`.
- `read_when` is read both as a YAML block list (`- item`) and as an inline array (`[a, b]`, single quotes tolerated).
- Ends with a reminder to keep docs current and read matching `read_when` docs before coding.

## `scripts/browser-tools.ts`

Standalone Chrome DevTools helper (TypeScript). See [Scripts & helpers](../concepts/scripts-and-helpers.md) for context and the `browser-use` skill for the routed workflow.

**Usage**

```
pnpm tsx scripts/browser-tools.ts <command> [options]
```

**Common commands**

| Command | Purpose |
|---------|---------|
| `start --profile` | Start/attach a DevTools-connected Chrome with a profile. |
| `nav <url>` | Navigate the active tab. |
| `eval '<js>'` | Evaluate JS in the page (`--pretty-print` for indented/colored objects). |
| `screenshot` | Capture the active tab. |
| `console` | Capture/monitor console output (type filters, follow mode, timeouts). |
| `network` | Tail request/response/failure events (resource-type filters, follow/one-shot). |
| `search --content "<query>"` | Google SERP scrape with optional readable markdown. |
| `content <url>` | Single-URL readability extraction. |
| `inspect` | Inspect the current page/session. |
| `kill --all --force` | Enumerate and kill Chrome instances (both `--remote-debugging-port` and `--remote-debugging-pipe`). |

**Optional binary build**

```
bun build scripts/browser-tools.ts --compile --target bun --outfile bin/browser-tools
```

**Bare-copy note:** run with `NODE_PATH=$(npm root -g)` if there is no local `package.json`.

## `hooks/pre-commit`

Bash hook. Resolves the repo root and runs `scripts/validate-skills`. Enable with:

```
git config core.hooksPath hooks
```

A non-zero validation result blocks the commit.

## `.github/workflows/ci.yml`

CI (`CI` workflow) on `push` to `main` and on every `pull_request`. One job, `smoke`, on `ubuntu-latest` with Node 22:

1. **Check shell helper syntax** — `bash -n` every `skills/*/scripts/*` file whose first line mentions `bash`.
2. **Install** `skills/video-transcript-downloader` deps with `npm ci`.
3. **Smoke** that skill: confirm `youtube-transcript-plus` exposes `YoutubeTranscript.fetchTranscript`, and run `./scripts/vtd.js transcript --help`.

CI does **not** run `validate-skills` — front-matter validation is enforced locally by the hook and `committer`.

## `release/sparkle_lib.sh`

Shared bash functions for macOS releases (clean working-tree check, Sparkle key probe, changelog finalization/notes extraction, appcast monotonicity guard). Documented for reuse in [RELEASING-MAC.md](../RELEASING-MAC.md).
