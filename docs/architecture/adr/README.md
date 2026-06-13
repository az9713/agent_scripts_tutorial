---
summary: 'Index of Architecture Decision Records for agent-scripts.'
read_when:
  - You want the why behind a structural choice.
---

# Architecture Decision Records

ADRs capture the *why* behind non-obvious structural choices. Each is self-contained: context, the decision, consequences, and alternatives considered.

| ADR | Decision |
|-----|----------|
| [0001](0001-skills-as-routing-layer.md) | Skills are the routing layer; descriptions are trigger phrases, not summaries. |
| [0002](0002-canonical-repo-with-symlinks.md) | One canonical repo, distributed by symlinks and pointer files, never by copy. |
| [0003](0003-dependency-light-helpers.md) | Helper scripts stay dependency-light and portable so they run from any checkout. |

For the synthesis of these decisions, see [System design](../system-design.md).

## Adding an ADR

1. Copy the structure of an existing ADR (Status / Context / Decision / Consequences / Alternatives).
2. Number it sequentially: `NNNN-short-kebab-title.md`.
3. Add `summary` and `read_when` front matter (validated by `scripts/docs-list.ts`).
4. Add a row to the table above.
