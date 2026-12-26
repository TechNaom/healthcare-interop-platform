# Notes for Claude

<!-- handoff-rule:start -->
## Session handoff

Work here can stop without warning (usage limit, account switch, closed window). Keep `HANDOFF.md` in the repo root current so a new session on any account can continue.

**At the start of a session:** if `HANDOFF.md` exists, read it first, check it against `git status`, recent commits and the files themselves, then say in a few lines what is done, what is pending and what comes next. If they disagree, trust the files.

**During work:** update `HANDOFF.md` after every meaningful step, and before any long or risky one. Do not wait for the context or usage limit to get close. Create it when multi-step work begins; skip it for quick questions and one-line fixes.

**What it holds** (rewrite it each time, under about 60 lines):
- Goal: what is being built and why
- Done: finished steps, with file paths
- In progress: what is half finished, and its exact state
- Next: the next steps, in order
- Decisions: choices made and the reason
- Inputs: designs, HTML files or other uploads in use, and where they are saved. If an upload exists only in the chat, save it into the project first
- Checks: commands to run or test, and the last result

Never put passwords, API keys, tokens or personal data in it.

This repo is public, so keep `HANDOFF.md` out of git: before creating it, add `HANDOFF.md` to `.git/info/exclude`. Never commit it.
<!-- handoff-rule:end -->
