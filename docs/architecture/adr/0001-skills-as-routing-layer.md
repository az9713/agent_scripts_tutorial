---
summary: 'ADR 0001 — skills are the routing layer; descriptions are trigger phrases, not summaries.'
read_when:
  - You want the rationale for how skills route.
  - You are tempted to write a descriptive (prose) skill description.
---

# ADR 0001 — Skills as the routing layer

**Status:** Accepted

## Context

Agents face a wide range of recurring tasks (control Sonos, read a 1Password item, triage GitHub, release a Mac app). Inlining every workflow into the always-on rules file would blow the prompt budget and bury the hard rules. We need a way to keep the agent's standing context small while still having detailed playbooks available *when relevant*.

We also need the agent to reliably pick the right playbook for a given task, cheaply, without reading every playbook first.

## Decision

Make **skills the main routing layer**. Each skill is a `skills/<name>/SKILL.md` with YAML front matter, and the front-matter **`description` is a terse trigger phrase optimized for routing, not a human-readable summary.** Agents match an incoming task against these phrases to decide which single `SKILL.md` to open and follow.

Concretely:
- Descriptions are short, keyword-dense, generic. No personal names, long paths, or workflow narration unless needed for routing.
- Skill bodies are terse and operational; long material goes in `references/`.
- Descriptions are quoted and validated (`scripts/validate-skills`).

## Consequences

**Positive**
- The agent's standing context stays small: only descriptions (not full bodies) inform routing; bodies load on demand.
- Routing is cheap and reasonably accurate because descriptions are engineered for matching.
- Adding a capability is additive — drop in a new `skills/<name>/SKILL.md`; nothing else changes.

**Negative / costs**
- Descriptions read poorly as documentation. (Mitigated by this docs set and the [skills catalog](../../reference/skills-catalog.md).)
- Routing quality depends on description discipline; a prose description routes worse. This is why the rule is enforced repeatedly in `AGENTS.MD` and the README.
- Some skills must encode an explicit trigger word (e.g. `github-project-triage` keys on the literal word "triage") when that is the real routing signal.

## Alternatives considered

- **Everything in `AGENTS.MD`.** Rejected: unbounded prompt-budget growth; hard rules drowned by workflow detail.
- **Human-readable skill descriptions.** Rejected: degrades routing accuracy, which is the description's actual job.
- **A separate routing index/manifest.** Rejected: another file to keep in sync; the per-skill front matter already co-locates the trigger with the playbook.
