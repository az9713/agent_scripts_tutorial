---
summary: 'Exact dependencies needed to work in agent-scripts, with verify commands.'
read_when:
  - Setting the repo up on a new machine.
  - A helper script fails with "command not found".
---

# Prerequisites

agent-scripts is intentionally dependency-light. The repo itself needs almost nothing to validate and commit; individual skills pull in their own tools only when used.

## Core (needed to validate and commit)

| Dependency | Why | Verify |
|-----------|-----|--------|
| `git` | Everything is version-controlled; helpers shell out to git. | `git --version` |
| Ruby | `scripts/validate-skills` is a Ruby script (uses the `yaml` stdlib). | `ruby --version` |
| Bash | `scripts/committer` and most skill helpers are bash. | `bash --version` |

macOS ships Ruby and Bash by default, so a stock Mac satisfies the core set. On a fresh machine, run the [Quickstart](quickstart.md) validation step to confirm.

## For the TypeScript helpers

`scripts/docs-list.ts` and `scripts/browser-tools.ts` are TypeScript run via a TS runner.

| Dependency | Why | Verify |
|-----------|-----|--------|
| Node.js 22+ | Runtime for the `.ts` helpers (CI pins Node 22). | `node --version` |
| `tsx` **or** `bun` | `docs-list.ts` has a `#!/usr/bin/env tsx` shebang; both run it. | `tsx --version` / `bun --version` |

Run them with either runner:

```bash
pnpm tsx scripts/browser-tools.ts --help
# or
bun scripts/browser-tools.ts --help
```

`browser-tools.ts` can be compiled to a standalone binary if you prefer:

```bash
bun build scripts/browser-tools.ts --compile --target bun --outfile bin/browser-tools
```

If you run a TS helper from a bare copy of the repo (no local `package.json`), set `NODE_PATH` so global modules resolve:

```bash
NODE_PATH=$(npm root -g) pnpm tsx scripts/browser-tools.ts --help
```

## For specific skills (installed on demand)

Most skills require a CLI of their own. You do **not** need these to work on the repo — only to *use* that skill. A few examples (full list in the [skills catalog](../reference/skills-catalog.md)):

| Skill | Needs | Verify |
|-------|-------|--------|
| `one-password` | `op`, `tmux` | `op --version`, `tmux -V` |
| `browser-use` | `mcporter` + a running Chrome | `npx mcporter --help` |
| `video-transcript-downloader` | `yt-dlp`, Node deps | `yt-dlp --version` |
| `peekaboo` | `peekaboo` + macOS Screen Recording & Accessibility permissions | `peekaboo permissions status` |

Skills that declare a `metadata.clawdbot.requires.bins` block (see [front-matter schemas](../reference/frontmatter-schemas.md)) name their required binaries explicitly, and may include `install` entries (e.g. a Homebrew formula).

## The canonical workspace layout

Several skills and `AGENTS.MD` assume this layout. It is not required to validate the repo, but downstream behavior depends on it:

```
~/Projects/
├── agent-scripts/        # this repo (canonical)
├── agent-skills/         # = github.com/openclaw/agent-skills (public OpenClaw shared skills)
└── oss/                  # third-party / OSS checkouts
```

The global config symlinks expect this:

```
~/.codex/skills   -> ~/Projects/agent-scripts/skills
~/.claude/skills  -> ~/Projects/agent-scripts/skills
~/.codex/AGENTS.md -> ~/Projects/agent-scripts/AGENTS.MD
~/.claude/CLAUDE.md -> ~/Projects/agent-scripts/AGENTS.MD
~/.claude/AGENTS.md -> ~/Projects/agent-scripts/AGENTS.MD
```

The [Quickstart](quickstart.md) creates these.
