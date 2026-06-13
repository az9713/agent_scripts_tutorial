---
summary: 'How skills work: structure, routing via description, helpers, and validation.'
read_when:
  - Working with skills/ or wondering how routing happens.
---

# Skills — the routing layer

Skills are the main routing layer of agent-scripts. Each skill is a self-contained workflow playbook the agent opens *only when a task matches it*. With ~49 skills, the catalog covers most of the recurring jobs across Peter's machines.

## Anatomy of a skill

A skill is a directory under `skills/`:

```
skills/<name>/
├── SKILL.md            # required: front matter + operational body
├── scripts/            # optional: repeatable helper commands
├── references/         # optional: longer reference material the skill cites
├── agents/             # optional: agent config (e.g. openai.yaml)
└── config/             # optional: skill-specific config/data
```

Only `SKILL.md` is required. The optional subdirectories appear when a skill has repeatable commands (`scripts/`), supporting docs too long for the body (`references/`), or bundled agent/config files.

### The SKILL.md front matter

```yaml
---
name: one-password
description: "1Password/op: service-account first, targeted secret read/store/inject, tmux."
metadata: {"clawdbot":{"emoji":"🔐","requires":{"bins":["op","tmux"]},"install":[{"id":"brew","kind":"brew","formula":"1password-cli","bins":["op"],"label":"Install 1Password CLI (brew)"}]}}
---
```

- `name` — required, non-empty, unique across all skills.
- `description` — required, non-empty, **quoted**. A terse trigger phrase (see below).
- `metadata` — optional. A `clawdbot` block can carry an `emoji`, a `requires.bins` list of needed binaries, and `install` entries describing how to obtain them.

The exact rules the validator enforces are in [front-matter schemas](../reference/frontmatter-schemas.md).

### The body

Below the front matter is the operational playbook — terse, imperative, command-first. Good skill bodies share a shape: a one-line statement of when to use it, a numbered workflow, and explicit guardrails. The `one-password` and `browser-use` skills are strong examples to model.

## Routing: how a task reaches a skill

The `description` is the routing key. It is deliberately **not** a human summary — it is a keyword-dense trigger phrase optimized for the agent to match a task against. When a task arrives:

1. The agent compares the task to the `description` phrases of available skills.
2. The best match wins; the agent opens that `SKILL.md`.
3. The agent follows the body, invoking helpers as directed.

This is why `AGENTS.MD` and the README insist: descriptions are short, generic trigger phrases — no personal names, long paths, or workflow narration unless needed for routing. A description that reads like documentation routes worse than one that reads like a bag of trigger keywords.

Compare:

```yaml
# Routes well — keyword-dense trigger phrase
description: "Sonos control: search, queue, playlists, rooms/groups, volume, YouTube."

# Routes poorly — narrative, not triggers
description: "This skill helps you control your Sonos speakers in various ways."
```

A few skills intentionally name an explicit trigger word when that *is* the routing signal — e.g. `github-project-triage` says "Use whenever the user types triage…". That is still trigger-optimized.

## Helpers inside a skill

When a skill has repeatable commands, they live in `skills/<name>/scripts/` rather than being inlined in the body. Examples: `skills/github-project-triage/scripts/github-activity.sh`, `skills/skill-cleaner/scripts/skill-cleaner.ts`, `skills/nano-banana-pro/scripts/generate_image.py`. CI shell-syntax-checks every bash helper under `skills/*/scripts/`.

## Validation

Every `skills/*/SKILL.md` is checked by `scripts/validate-skills`, which verifies:

- Front matter starts on line 1 and closes with `---`.
- It parses as a YAML mapping.
- `name` and `description` are present and non-empty strings.
- No two skills share a `name`.

Run it manually with `scripts/validate-skills`; it prints `Validated N skill(s).` on success or `Skill validation failed:` with per-file reasons on failure. The `hooks/pre-commit` hook runs it before every commit, and `committer` runs it before staging.

## Repo-owned (symlinked) skills

Some entries under `skills/` are not real folders but tracked relative symlinks to skills owned by *other* repos — currently `birdclaw`, `discrawl`, `gog`, `imsg`, `slacrawl`, `wacli`, and `wacrawl`. Their canonical content stays in the owning repo; this repo just exposes them so a single `skills/` directory presents the full set. See [Distribution & symlinks](distribution-and-symlinks.md).

## Skills vs. slash commands

Both are reusable, but they differ in *who triggers them*:

- A **skill** is auto-routed — the agent picks it based on the task and the `description`.
- A **slash command** is explicitly typed by the user (`/landpr`, `/triage`) and is a prompt template, not a skill. See [slash-commands/README.md](../slash-commands/README.md).

## Next

- Add or edit one → [Author a skill](../guides/authoring-a-skill.md)
- See them all → [Skills catalog](../reference/skills-catalog.md)
- The YAML rules → [Front-matter schemas](../reference/frontmatter-schemas.md)
