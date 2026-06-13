---
summary: 'Exact front-matter schemas the tooling validates for skills and docs.'
read_when:
  - Writing or editing front matter.
  - A validator rejected your front matter.
---

# Front-matter schemas

This is the authoritative reference for the YAML front matter the repo's tooling enforces. Two schemas exist: one for skills (checked by `scripts/validate-skills`) and one for docs (checked by `scripts/docs-list.ts`). Each schema below reflects what the validator *actually* requires, not just convention.

## Skill front matter (`skills/*/SKILL.md`)

Validated by `scripts/validate-skills`.

### Required structure

```yaml
---
name: skill-name
description: "Terse trigger phrase."
---
```

### Fields

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `name` | string | yes | Non-empty after trimming. Must be unique across all skills. Should match the directory name. |
| `description` | string | yes | Non-empty after trimming. **Quote it.** A terse trigger phrase, not a summary — keyword-dense, no personal names, no long paths, no narration unless needed for routing. |
| `metadata` | mapping | no | Free-form. A `clawdbot` block is the common pattern (below). |

### Hard validator rules

- Front matter must **start on line 1** and close with a `---` line (`\A---\r?\n(.*?)\r?\n---`). A blank line or BOM before `---` fails.
- The block must parse as a **YAML mapping** under safe-load (no aliases, no custom classes/symbols).
- `name` and `description` must each be a non-empty string.
- No two skills may share a `name`.

### Optional `metadata.clawdbot` block

Seen on skills that need specific binaries. Example from `one-password`:

```yaml
metadata: {"clawdbot":{"emoji":"🔐","requires":{"bins":["op","tmux"]},"install":[{"id":"brew","kind":"brew","formula":"1password-cli","bins":["op"],"label":"Install 1Password CLI (brew)"}]}}
```

| Key | Meaning |
|-----|---------|
| `emoji` | Display glyph for the skill. |
| `requires.bins` | List of binaries the skill needs on `PATH`. |
| `install[]` | How to obtain them: `id`, `kind` (e.g. `brew`), `formula`, `bins`, `label`. |

`metadata` is not required and is not checked beyond "front matter is a valid mapping." Keep it on one line (as above) so it stays easy to YAML-parse.

### Why quote `description`

`AGENTS.MD` requires quoting, and it prevents YAML mis-parsing. Descriptions frequently contain `:`, `/`, `#`, or commas — all of which change meaning in unquoted YAML. Quoting makes the value a plain string every time.

```yaml
# Fails or mis-parses unquoted (the colon starts a mapping):
description: Sonos control: search, queue, volume.

# Correct:
description: "Sonos control: search, queue, volume."
```

### Validate one file by hand

```bash
ruby -ryaml -e 'YAML.safe_load(File.read("skills/<name>/SKILL.md").split(/^---\s*$/)[1])'
```

Or validate all skills: `scripts/validate-skills`.

## Doc front matter (`docs/**/*.md`)

Validated/surfaced by `scripts/docs-list.ts`.

### Required structure

```yaml
---
summary: 'One-line description of the doc.'
read_when:
  - Situation where this doc should be read before acting.
  - Another such situation.
---
```

### Fields

| Field | Type | Required | Rules |
|-------|------|----------|-------|
| `summary` | string | yes | Non-empty. Surrounding quotes are stripped; whitespace is collapsed. Missing/empty ⇒ the file is flagged in `docs-list` output. |
| `read_when` | list of strings | no | Situations that should trigger reading this doc. Accepts a YAML block list (`- item`) or an inline array (`[a, b]`). |

### Notes

- `docs-list.ts` skips dotfile entries and the `archive` and `research` directories entirely.
- A doc missing `summary` still appears in the listing, annotated with the reason (`[summary key missing]`, `[missing front matter]`, `[unterminated front matter]`).
- `read_when` hints are how an agent decides to read a doc before coding — write them as concrete situations ("Editing or adding slash commands."), not vague topics.

### Example (this repo's own `slash-commands/README.md`)

```yaml
---
summary: 'Index of slash commands (prompts) and where they live.'
read_when:
  - Auditing or updating slash command docs.
---
```
