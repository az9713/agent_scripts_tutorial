

https://x.com/VaibhavSisinty/status/2065081837773627747
https://github.com/steipete/agent-scripts


The founder of OpenClaw just open-sourced how he maintains all his repos automatically. 🤯

He built a loop on Codex. It wakes up every 5 minutes, scans his repos, and handles everything it can on its own.

→ Finds open issues and PRs
→ Writes the fix, creates a PR, adds tests
→ A separate AI reviews the code
→ Runs CI until green
→ Merges automatically

When it can't decide product choices, security, missing access it prepares the PR anyway and asks one specific question.

Nothing vague. Just: land this, delete this, or give me this one thing.

He wakes up. Most work already shipped. The rest needs one decision each.