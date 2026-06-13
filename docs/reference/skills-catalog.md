---
summary: 'Complete catalog of every skill with its routing description, grouped by domain.'
read_when:
  - You need the full list of skills and what each does.
  - Checking whether a workflow already has a skill.
---

# Skills catalog

Every skill in `skills/`, with the exact `description` (the routing trigger phrase) from its `SKILL.md`. Skills are grouped by domain for browsing; routing itself does not use these groups. The canonical source is each `skills/<name>/SKILL.md` — if a description here ever disagrees with the file, the file wins.

The repo also exposes **symlinked repo-owned skills** whose content lives elsewhere — see the [Repo-owned skills](#repo-owned-symlinked-skills) section at the end.

## macOS / native development

| Skill | Description |
|-------|-------------|
| `swift-concurrency-expert` | Swift concurrency review/fix: compiler errors, Sendable, isolation, remediation. |
| `swiftui-liquid-glass` | SwiftUI Liquid Glass: implement, adopt, refactor, review correctness/perf/design. |
| `swiftui-view-refactor` | SwiftUI view refactor/review: layout, DI, Observation, view models. |
| `swiftui-performance-audit` | SwiftUI performance: render, scroll, CPU/memory, updates, layout, Instruments. |
| `native-app-performance` | Native app performance: xctrace, Time Profiler, traces, hotspots. |
| `instruments-profiling` | Instruments/xctrace profiling: macOS/iOS traces, binaries, args, exports. |
| `hopper-debugger` | Hopper debugging: macOS/iOS binaries, ObjC/Swift symbols, dyld, LLDB. |
| `release-mac-app` | macOS app release: Sparkle, notarization, GitHub Release, Homebrew, closeout. |
| `mac-maintenance` | Mac upkeep: brew update/upgrade, pull clean repos, empty Trash. |
| `peekaboo` | macOS screenshots, UI inspect, clicks, typing, app/window automation. |
| `vm-lab` | Parallels macOS VM lab: GUI automation, Peekaboo, TCC, Ghostty. |
| `remote-mac` | Remote Macs: MacBook, Mac Studio, clawmac, Tailscale, SSH, OpenClaw. |
| `ssh-doctor` | SSH triage: Remote Login, launchd sshd, pre-auth closes, stale sessions. |

## GitHub / development workflow

| Skill | Description |
|-------|-------------|
| `github-deep-review` | GitHub deep review: bugs, PRs, best fix, stale-or-real, read code first. |
| `github-project-triage` | Use whenever the user types triage or asks to triage GitHub issues, PRs, queues, CI, blockers, risk, proof, or next actions. |
| `github-author-context` | GitHub contributor context: identity, activity, trust, company/team signal. |
| `github-cache-hygiene` | GitHub quota/cache hygiene: gh, ghx, xcache, gitcrawl, mirrors, limits. |
| `maintainer-orchestrator` | Orchestrate delegated maintainer work across Peter-majority repositories: prepare decision-ready PRs, monitor workers, clear queues, and release. |
| `agent-transcript` | Add a redacted agent transcript section to GitHub PR or issue bodies during OpenClaw agent-created PR/issue workflows. |
| `oracle` | Oracle second-model review: bundle prompts/files, debug, refactor, design. |
| `codex-debugging` | Codex debugging: codex-rs core/tui/exec/cli/app-server/config. |
| `create-cli` | CLI UX/spec: args, flags, help, output, errors, config, dry-run. |
| `frontend-design` | Frontend UI: pages, apps, components, polished non-generic design. |
| `release-tweets` | Release tweets: draft/copy/post from changelog, tags, npm/appcast, artifacts. |

## Secrets, packages & infrastructure

| Skill | Description |
|-------|-------------|
| `one-password` | 1Password/op: service-account first, targeted secret read/store/inject, tmux. |
| `npm` | npm registry ops: login, whoami, names, publish; 1Password tmux. |
| `wrangler` | Wrangler CLI: Workers, KV, tail, deploy, account routing. |
| `cloudflare-registrar` | Cloudflare Registrar: domain availability, prices, registration via mcporter. |
| `domain-dns-ops` | DNS/domain ops: registrars, zones, redirects, DNS/HTTP verify, manager truth. |
| `clickclack` | ClickClack ops: chat app, Hetzner deploy, DNS/docs/app, Docker rollout. |
| `clawsweeper-status` | ClawSweeper status: URLs, workflow health, active workers, ops snapshot. |
| `skill-cleaner` | Audit Codex/OpenClaw skills: loaded roots, duplicate skills, unused skills, prompt-budget costs, compact descriptions. |

## Browser & web

| Skill | Description |
|-------|-------------|
| `browser-use` | Existing Chrome automation: Chrome plugin first, mcporter fallback. |
| `notcrawl` | Notion archive: desktop/API sync, Markdown export, page search, read-only SQL. |
| `obsidian` | Obsidian vault: search/read/write notes, backlinks, Bases, Canvas. |
| `markdown-converter` | Markdown conversion: PDF, Office, HTML, data, OCR, audio, ZIP, YouTube. |
| `video-transcript-downloader` | yt-dlp downloads: video, audio, subtitles, transcripts, clips, playlists. |

## Messaging & communication

| Skill | Description |
|-------|-------------|
| `whatsapp` | WhatsApp router: history/search/read/send; wacrawl read, wacli live. |
| `discord-clawd` | Discord-backed OpenClaw agent/session relay; not archive search. |
| `openclaw-relay` | OpenClaw session relay: prompts/posts via local/remote acpx over SSH. |
| `twilio-sms` | Twilio SMS CLI: buy/list/keep numbers, send/check messages, credential routing. |
| `xurl` | xurl X API CLI: install, auth, app choice, shortcuts, raw endpoints. |
| `beeper` | Beeper cache: contact hints, room lookup, WhatsApp/iMessage traces, FTS. |
| `speaking` | Speaking ops: invites, keynotes, panels, Gmail/calendar, conferences. |

## Media generation

| Skill | Description |
|-------|-------------|
| `nano-banana-pro` | Nano Banana/Gemini image gen/edit: text/image input, 512-4K workflows. |
| `openai-image-gen` | OpenAI Images API: batches, prompt sampler, gallery. |

## Home & personal automation

| Skill | Description |
|-------|-------------|
| `sonos` | Sonos control: search, queue, playlists, rooms/groups, volume, YouTube. |
| `reminders` | Apple Reminders via rem CLI: add, list, search, update, complete, delete. |
| `things-todo` | Things 3 via things CLI: add, list, search, update, delete, verify. |

## Repo-owned (symlinked) skills

These appear in `skills/` as tracked relative symlinks; their canonical content lives in the owning repo (or in the public OpenClaw `agent-skills` repo). Edit them where they live, not through the link. Per the README, the current set is:

| Skill | Owner |
|-------|-------|
| `birdclaw` | repo-owned (symlinked) |
| `discrawl` | repo-owned (symlinked, e.g. `../../discrawl/.agents/skills/discrawl`) |
| `gog` | repo-owned (symlinked) |
| `imsg` | repo-owned (symlinked) |
| `slacrawl` | repo-owned (symlinked) |
| `wacli` | repo-owned (symlinked) |
| `wacrawl` | repo-owned (symlinked) |
| `autoreview` | public OpenClaw shared skill (`../../agent-skills/skills/autoreview`) |
| `handoff` | local routing skill (see CHANGELOG) |

> On filesystems without symlink support (or in archive downloads), these entries may appear empty or broken. Re-clone with symlinks to restore them. See [Distribution & symlinks](../concepts/distribution-and-symlinks.md).

## Keeping this catalog current

When you add, rename, or remove a skill, update this table and run `scripts/validate-skills`. To regenerate the description list from source:

```bash
for f in skills/*/SKILL.md; do
  name=$(grep -m1 '^name:' "$f" | sed 's/^name:[[:space:]]*//')
  desc=$(grep -m1 '^description:' "$f" | sed 's/^description:[[:space:]]*//')
  printf '%s :: %s\n' "$name" "$desc"
done | sort
```
