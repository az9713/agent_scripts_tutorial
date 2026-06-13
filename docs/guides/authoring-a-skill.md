---
summary: 'Step-by-step guide to creating or editing a SKILL.md, with validation.'
read_when:
  - Adding or editing a skill.
---

# Author a skill

This guide walks creating a new skill end to end, and the same rules apply when editing an existing one. The goal is a skill that routes well and passes validation.

## Goal

A new `skills/<name>/SKILL.md` with valid, quoted front matter and a terse operational body, validated and committed.

## Prerequisites

- Repo cloned and skills validating (see [Quickstart](../getting-started/quickstart.md)).
- Ruby available for `scripts/validate-skills`.

## Steps

### 1. Pick a name

Lowercase, kebab-case, unique across all skills (the validator rejects duplicate names). The directory and the front-matter `name` must match.

```bash
mkdir -p skills/smart-lights
```

### 2. Write the front matter

```yaml
---
name: smart-lights
description: "Smart light control: rooms, scenes, brightness, color, on/off."
---
```

Rules:

- `name` — required, non-empty, unique, matches the directory.
- `description` — required, non-empty, **quoted**, and a *terse trigger phrase* — keyword-dense, no personal names, no long paths, no narration. Optimize for the agent matching a task to it, not for human reading. See why in [Skills — the routing layer](../concepts/skills.md).
- Front matter must start on line 1 and close with `---`.

Optional `metadata` for required binaries / install hints:

```yaml
metadata: {"clawdbot":{"emoji":"💡","requires":{"bins":["hue"]},"install":[{"id":"brew","kind":"brew","formula":"hue-cli","bins":["hue"],"label":"Install hue CLI (brew)"}]}}
```

### 3. Write the body

Keep it terse and operational. A reliable shape:

```markdown
# Smart Lights

Use for controlling smart lights against the local hub.

## Workflow
1. Discover hub: `hue discover`.
2. List rooms: `hue rooms`.
3. Set state: `hue set --room "Kitchen" --on --brightness 60`.
4. Verify: re-read state, confirm it changed.

## Guardrails
- Never expose hub tokens in output.
- Confirm destructive scene overwrites before applying.
```

If the workflow has repeatable commands, put them in a helper instead of inlining long snippets:

```bash
mkdir -p skills/smart-lights/scripts
# add skills/smart-lights/scripts/lights  (bash; CI will syntax-check it)
```

Longer reference material the body cites goes under `skills/smart-lights/references/`.

### 4. Validate

```bash
scripts/validate-skills
```

Expected: `Validated N skill(s).` On failure you get the exact file and reason — e.g. `missing non-empty string field: description` or a YAML parse error. Fix and re-run until clean.

You can also confirm the YAML parses on its own (matches the `AGENTS.MD` rule "YAML-parse frontmatter before commit"):

```bash
ruby -ryaml -e 'YAML.safe_load(File.read("skills/smart-lights/SKILL.md").split(/^---\s*$/)[1])'
```

### 5. Commit

```bash
scripts/committer "feat: add smart-lights skill" \
  skills/smart-lights/SKILL.md \
  skills/smart-lights/scripts/lights
```

`committer` runs validation again before committing. Expected: `Committed "feat: add smart-lights skill" with 2 files`.

### 6. Changelog (if user-visible)

Add a `CHANGELOG.md` entry matching the existing style — one bullet per entry, on one line:

```markdown
## <date> — Smart Lights Skill
- Added `smart-lights` skill for room/scene/brightness control via the `hue` CLI.
```

## Verification

- `scripts/validate-skills` prints `Validated N skill(s).` with N increased by one.
- The skill directory matches `name`.
- `description` is quoted and reads as triggers, not prose.

## Troubleshooting this task

| Symptom | Cause | Fix |
|---------|-------|-----|
| `front matter must start on the first line` | Blank line or BOM before `---`. | Make `---` the literal first line. |
| `missing non-empty string field: description` | Missing/empty/unquoted-then-mis-parsed `description`. | Add a quoted non-empty `description`. |
| `duplicate skill name` | `name` collides with another skill. | Choose a unique `name`. |
| YAML error on a `description` with `:` or `#` | Unquoted special characters. | Quote the whole value. |

For editing the always-on rules instead of a skill, see [AGENTS.MD](../concepts/agents-md.md).
