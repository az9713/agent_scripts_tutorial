---
summary: 'The shared helper scripts, the portability rule, and what each one does.'
read_when:
  - Using or changing the helper scripts under scripts/.
---

# Scripts & helpers

`scripts/` holds the shared, dependency-light helpers used across projects. They are distinct from skill-specific helpers (which live under `skills/<name>/scripts/`): the `scripts/` helpers are general-purpose and several are meant to stay byte-identical when copied into sibling repos.

## The portability rule

Every helper here must be **dependency-light and portable**: no repo-specific imports, no path aliases, no assumptions about a particular checkout. This is a hard rule from the README and `AGENTS.MD`, and it exists so the same helper runs unchanged from any repo and can be synced both directions without edits. When you change a helper, keep it self-contained.

## The helpers

### `committer` (bash)
The safe commit helper. Stages exactly the files you name, requires a non-empty message, refuses `.` (which would stage the whole repo), and runs skill validation before committing. It first clears the index (`git restore --staged :/`) so only your listed paths are staged, supports staging deletions, and has a `--force` mode that clears a stale `.git/index.lock` and retries. Full usage in the [committing guide](../guides/committing-with-committer.md) and [scripts reference](../reference/scripts.md).

### `validate-skills` (ruby)
The skill validator. Globs `skills/*/SKILL.md`, parses each file's front matter as YAML, and fails if any file lacks parseable front matter, is missing a non-empty `name` or `description`, or duplicates another skill's `name`. Prints `Validated N skill(s).` on success. It is the engine behind both the pre-commit hook and `committer`'s pre-commit gate.

### `docs-list.ts` (typescript)
The docs inventory walker. Recurses `docs/` (skipping dotfiles and the `archive`/`research` dirs), and for each `*.md` prints its `summary` and any `read_when` hints. Files missing a `summary` are flagged. Repos wire it in as an onboarding summary (e.g. `pnpm run docs:list`) so an agent can scan available docs and their "read when" triggers before coding.

### `browser-tools.ts` (typescript)
A standalone Chrome DevTools helper for driving an existing Chrome session without a full MCP stack. Common commands: `start --profile`, `nav <url>`, `eval '<js>'`, `screenshot`, `console`, `network`, `search --content "<query>"`, `content <url>`, `inspect`, `kill --all --force`. It can enumerate and kill Chrome instances started with either `--remote-debugging-port` or `--remote-debugging-pipe`. Optionally compiled to a binary with `bun build`. The approach is inspired by Mario Zechner's "What if you don't need MCP?".

### `browser-tools.ts` vs. the `browser-use` skill
`browser-tools.ts` is a low-level CLI you invoke directly. The [`browser-use` skill](skills.md) is the *routed workflow* that decides how to attach to Chrome (Chrome plugin first, `mcporter` fallback) and how to recover from attach prompts. Reach for the skill for normal browser tasks; reach for the script when you specifically want the standalone DevTools CLI.

## Skill-specific helpers

Helpers that only make sense for one skill live under that skill: `skills/github-project-triage/scripts/github-activity.sh`, `skills/skill-cleaner/scripts/skill-cleaner.ts`, `skills/release-mac-app/scripts/mac-release`, and others. CI shell-syntax-checks every bash helper found under `skills/*/scripts/`.

## Release helpers

`release/sparkle_lib.sh` provides shared macOS-release functions (clean working-tree check, Sparkle key probe, changelog finalization/notes extraction, appcast monotonicity guard) so release scripts in product repos can reuse them. They are documented for reuse in [RELEASING-MAC.md](../RELEASING-MAC.md).

## See also

- Exact arguments and exit codes → [Scripts reference](../reference/scripts.md)
- Hooks that run these → [AGENTS.MD](agents-md.md) and the [committing guide](../guides/committing-with-committer.md)
