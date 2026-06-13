---
summary: 'Big-picture design of agent-scripts: components, data flow, and the why behind it.'
read_when:
  - You need the system-level view and design rationale.
---

# System design

agent-scripts is a **configuration system for AI agents**, not a runtime service. Its "execution" happens inside whatever agent loads it. This doc covers the components, how data (rules and skills) flows into a session, and the design forces that shaped it. Specific decisions are captured as [ADRs](adr/).

## Components

```
                       ┌──────────────────────────────┐
                       │        agent-scripts          │
                       │        (canonical repo)        │
                       ├──────────────────────────────┤
                       │ AGENTS.MD     always-on rules │
                       │ skills/       ~49 playbooks    │
                       │ scripts/      portable helpers │
                       │ hooks/        git guardrails   │
                       │ docs/         long-form docs   │
                       └──────────────┬───────────────┘
                                      │ symlinks
            ┌─────────────────────────┼─────────────────────────┐
            ▼                         ▼                          ▼
   ~/.claude/CLAUDE.md       ~/.claude/skills            ~/.codex/skills
   ~/.claude/AGENTS.md       ~/.codex/AGENTS.md
            │                         │                          │
            ▼                         ▼                          ▼
   ┌──────────────────────────────────────────────────────────────┐
   │                     Agent session (Claude/Codex)              │
   │  loads rules at start ─ routes tasks to skills ─ runs helpers │
   └──────────────────────────────────────────────────────────────┘
```

Downstream repos relate to this differently — they carry a *pointer* `AGENTS.MD` that reads the canonical file live, rather than symlinking it. See [Distribution & symlinks](../concepts/distribution-and-symlinks.md).

## Data flow: from repo to behavior

1. **Load (session start).** The agent reads `AGENTS.MD` via the `CLAUDE.md`/`AGENTS.md` symlink. These hard rules are now always in context.
2. **Discover.** The agent has the set of skill `description` phrases available (via the `skills` symlink).
3. **Route (per task).** An incoming task is matched against skill descriptions. A match opens that `SKILL.md`; no match means the agent works from the hard rules alone (or authors a new skill).
4. **Execute.** The skill body drives the work, invoking skill-local helpers (`skills/<name>/scripts/`) or shared helpers (`scripts/`).
5. **Gate (commit).** `committer` and `hooks/pre-commit` run `validate-skills`; CI re-checks shell syntax and the build-backed skill.
6. **Propagate.** Because everything is referenced, not copied, an update here is live everywhere on the next pull.

## Design forces

The structure is a response to a few specific pressures:

### Prompt budget is scarce
Rules ride in context on every turn, so `AGENTS.MD` is telegraphic and skill `description`s are terse trigger phrases. Long explanation is pushed into `docs/` (loaded only on demand) and `references/` (loaded only when a skill cites them). This separation — *terse always-on vs. verbose on-demand* — is the central tension the whole layout resolves.

### Routing must be cheap and accurate
Skills are "the main routing layer." The `description` is engineered for matching, which is why the README and `AGENTS.MD` repeatedly forbid descriptions that read like documentation. See [ADR 0001](adr/0001-skills-as-routing-layer.md).

### One source of truth, many consumers
Many repos and two agent runtimes (Claude, Codex) must stay consistent. The answer is a canonical repo distributed by symlink (global config) and pointer (downstream repos), never by copy. See [ADR 0002](adr/0002-canonical-repo-with-symlinks.md).

### Helpers must run anywhere
Helpers are copied byte-identical into sibling repos and run from arbitrary checkouts, so they are dependency-light with no repo-specific imports. See [ADR 0003](adr/0003-dependency-light-helpers.md).

### Safety is enforced mechanically where it can be
Behavioral rules (git consent, secret handling) rely on the agent following `AGENTS.MD`. The two places that *can* be mechanized — front-matter validity and precise staging — are, via `validate-skills`, `hooks/pre-commit`, `committer`, and CI.

## Boundaries and non-goals

- **No runtime/server.** Nothing here is deployed or long-running.
- **No downstream rule copies.** Downstream repos point, never copy. Local rules live below the pointer.
- **No heavy dependencies in helpers.** Portability beats convenience.
- **Skills own workflows; `AGENTS.MD` owns rules.** Tool/workflow detail does not go in the rules file, and standing rules do not go in skills.

## Where to read more

| Topic | Doc |
|-------|-----|
| The rules file | [AGENTS.MD](../concepts/agents-md.md) |
| The routing layer | [Skills](../concepts/skills.md) |
| Helpers | [Scripts & helpers](../concepts/scripts-and-helpers.md) |
| Distribution | [Distribution & symlinks](../concepts/distribution-and-symlinks.md) |
| Decisions | [ADRs](adr/) |
