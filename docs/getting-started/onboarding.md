---
summary: 'Zero-to-hero onboarding for someone who has never seen agent-scripts.'
read_when:
  - First time in the repo and you want the full narrative.
---

# Onboarding

This guide assumes you have never seen this repo and may be new to agent configuration entirely. It builds the mental model first, then walks a realistic end-to-end scenario. If you just want commands, use the [Quickstart](quickstart.md).

## Start with the problem this solves

You use AI coding agents (Claude Code, Codex) across many projects. Two problems appear immediately:

1. **The agent forgets your rules.** Each session starts fresh. Without a standing instruction, it might force-push, print a secret into a log, or write a non-conventional commit message.
2. **The agent re-derives the same workflows.** "How do I control Sonos? How do I read a 1Password item safely? How do I cut a Mac app release?" — these are the same every time, but the agent figures them out anew unless you write them down.

agent-scripts is the answer to both. It is one repository, loaded into every agent session, that supplies (1) the standing rules and (2) the written-down workflows.

## The binder analogy

Picture handing every new contractor a binder at the door:

- **Page one — the house rules.** Always-on, non-negotiable. In this repo that is `AGENTS.MD`.
- **Tabbed playbooks.** One tab per job: Sonos, 1Password, GitHub triage, Mac release. The contractor flips to a tab *only when the current job matches it*. In this repo those are the `skills/`.
- **Tools on the truck.** Generic utilities that work at any house — a commit helper, a validator, a browser controller. In this repo those are `scripts/`.
- **The inspector.** Checks the work before it's accepted. In this repo that is `hooks/pre-commit`.

The binder lives in one place and is handed out *by reference*: symlinks point each agent's config directory at this repo, so there is exactly one copy to keep correct.

## The four things to internalize

### 1. Rules are terse and always-on

Open `AGENTS.MD`. Notice the very first line: *"Work style: telegraph; noun-phrases ok; drop grammar; min tokens."* The rules are written this way on purpose — they consume the agent's prompt budget on every turn, so they are compressed to the bone. They cover git discipline, secret handling, PR/CI etiquette, and runtime safety. You will edit this file rarely and tersely. See [the concept doc](../concepts/agents-md.md).

### 2. Skills are routed by their description

Open any `skills/<name>/SKILL.md`. The top is YAML:

```yaml
---
name: sonos
description: "Sonos control: search, queue, playlists, rooms/groups, volume, YouTube."
---
```

That `description` is **not** a summary for humans — it is a trigger phrase. When you say "pause the kitchen speaker," the agent scans these phrases, matches `sonos`, opens the file, and follows the body. This is why descriptions are short, keyword-dense, and quoted. The body below is the operational playbook. See [Skills — the routing layer](../concepts/skills.md).

### 3. Helpers are portable and dependency-free

Open `scripts/committer` or `scripts/validate-skills`. They shell out to git and the system runtime; they import nothing repo-specific. That portability is a hard rule: the same helper is meant to run from any checkout, and (for some) to be copied byte-identical into sibling repos. See [Scripts & helpers](../concepts/scripts-and-helpers.md).

### 4. One canonical copy, distributed by symlink

This repo is canonical. Downstream repos do **not** copy the rules — they use a one-line pointer `AGENTS.MD` (`READ ~/Projects/agent-scripts/AGENTS.MD BEFORE ANYTHING`) and add their own rules below it. Some skills here are themselves symlinks to *other* repos that own them (`birdclaw`, `discrawl`, `gog`, `imsg`, `slacrawl`, `wacli`, `wacrawl`). See [Distribution & symlinks](../concepts/distribution-and-symlinks.md).

## A realistic end-to-end scenario

Here is what actually happens when you ask an agent: *"Add a new skill for controlling my smart lights, then commit it."*

1. **Rules load.** The session already has `AGENTS.MD` in context (via the `CLAUDE.md` symlink). The agent knows: don't push without being asked, use Conventional Commits, quote skill descriptions, validate front matter before committing.

2. **No existing skill matches** "smart lights," so the agent is *creating* one rather than routing to one. It follows the [authoring guide](../guides/authoring-a-skill.md): makes `skills/smart-lights/`, writes `SKILL.md` with quoted `name`/`description` front matter and a terse operational body, and puts any repeatable commands in `skills/smart-lights/scripts/`.

3. **Validate.** The agent runs `scripts/validate-skills`. Suppose it forgot to quote the description and YAML mis-parsed — validation fails with the exact file and reason. The agent fixes it and re-runs until: `Validated 50 skill(s).`

4. **Commit.** The agent runs `scripts/committer "feat: add smart-lights skill" skills/smart-lights/SKILL.md skills/smart-lights/scripts/lights`. The helper stages exactly those files, confirms the message is non-empty, and runs validation again as a final gate before committing. Output: `Committed "feat: add smart-lights skill" with 2 files`.

5. **Pre-commit hook.** Because `core.hooksPath` is `hooks`, `hooks/pre-commit` also ran `validate-skills` — a second guarantee that nothing malformed lands.

6. **Push only on request.** Per `AGENTS.MD`, the agent does **not** push unless you ask. When you say "push it," it does, and CI (`.github/workflows/ci.yml`) re-checks shell-helper syntax and smoke-tests the build-backed skill.

7. **Changelog.** Because this is a user-visible change, the agent adds a `CHANGELOG.md` entry matching the existing one-bullet-per-entry style.

That is the whole loop: **rules in context → route or author a skill → validate → commit safely → (on request) push → changelog**. Every other task in this repo is a variation on it.

## Where to go next

| You want to… | Read |
|--------------|------|
| Understand the rules file in depth | [AGENTS.MD](../concepts/agents-md.md) |
| Author or edit a skill | [Author a skill](../guides/authoring-a-skill.md) |
| See every skill | [Skills catalog](../reference/skills-catalog.md) |
| Understand the design choices | [System design](../architecture/system-design.md) |
| Fix something broken | [Common issues](../troubleshooting/common-issues.md) |
