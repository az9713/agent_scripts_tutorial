---
summary: 'ADR 0003 — helper scripts stay dependency-light and portable so they run from any checkout.'
read_when:
  - You want the rationale for the portability constraint on helpers.
  - You are about to add a dependency or import to a helper.
---

# ADR 0003 — Dependency-light, portable helpers

**Status:** Accepted

## Context

The `scripts/` helpers are used across many repos, and a few are kept byte-identical when synced between sibling repos. They are also run from arbitrary checkouts — sometimes a bare copy of the repo with no installed dependencies. If a helper relied on repo-specific imports, path aliases, or a heavy dependency tree, it would break the moment it ran somewhere other than where it was written.

## Decision

Keep every shared helper **dependency-light and portable**:

- No repo-specific imports or path aliases.
- Self-contained: a helper is a single script that shells out to git and the system runtime.
- Use ubiquitous runtimes already present on the target machines: bash, Ruby (stdlib `yaml`), and Node/TS via `tsx` or `bun`.
- Where a TS helper runs from a bare copy, support `NODE_PATH=$(npm root -g)` so global modules resolve.

This is why `committer` and `hooks/pre-commit` are bash, `validate-skills` is Ruby using only the standard library, and the TS helpers (`docs-list.ts`, `browser-tools.ts`) avoid local package assumptions.

## Consequences

**Positive**
- A helper runs unchanged from any checkout, including bare copies.
- Byte-identical sync between repos is possible because there is nothing repo-specific to adjust.
- Low maintenance surface: no dependency upgrades to chase for the core helpers.

**Negative / costs**
- More manual, lower-level code (e.g. hand-rolled front-matter parsing in `docs-list.ts` instead of a YAML library) to avoid pulling in dependencies.
- Multiple languages in `scripts/` (bash, Ruby, TS) — chosen per "what's already on the machine" rather than one stack.
- The one skill that *does* carry dependencies (`video-transcript-downloader`, with its own `package.json`/lockfile) is the exception, and is the only thing CI installs and smoke-tests.

## Alternatives considered

- **One language + a shared package.** Rejected: a shared package is a dependency to install and version, defeating "runs from a bare copy."
- **A YAML library for parsing.** Rejected for `docs-list.ts` to keep it import-free; `validate-skills` uses Ruby's *stdlib* YAML, which is always present, so it is acceptable there.
- **Vendoring dependencies into `scripts/`.** Rejected: bloats the repo and reintroduces sync/version drift.
