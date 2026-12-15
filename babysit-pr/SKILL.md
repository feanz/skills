---
name: babysit-pr
description: Monitor a pull request through review and CI. Use when the user asks to monitor, watch, or babysit a PR.
---

# Babysit PR

## Waiting

Never write your own polling or `sleep` loop. Use one watcher per PR:

- **In T3 Code:** Handle current checks and comments first, then call
  `watch_pull_request` and end your turn. Call `unwatch_pull_request` before
  handing off, blocking, or asking the user a question. It covers both GitHub
  and Azure DevOps; never run a script alongside it.
- **Outside T3 Code (GitHub):** Run `scripts/pr-wait <pr> [--repo owner/name] [--until ready|green|any-change]`
  from this skill's directory (exit 0 = ready/merged, 1 = needs action, 2 = bad
  input). It needs a Unix-like OS; on native Windows, use T3 Code or WSL.
- **Outside T3 Code (Azure DevOps, `dev.azure.com` or `*.visualstudio.com`):**
  Run `scripts/pr-wait-azure-devops <pr> [--org https://dev.azure.com/org] [--until ready|green|any-change]`
  with the same exit codes. It needs the Azure CLI with the `azure-devops`
  extension, signed in with `az login` or `az devops login`. `green` means
  every blocking build and status policy passed on the current head; `ready`
  also needs every other blocking policy, no active threads, and no merge
  conflicts.

If a wake needs no action, end your turn silently (never post "still waiting").
If watching fails on GitHub rate limits, check
`gh api rate_limit --jq .resources.graphql` and use REST endpoints
(`gh api repos/<owner>/<repo>/pulls/<n>` and `.../commits/<sha>/check-runs`)
when GraphQL is low.

## Reviews and CI

- Act only on checks and comments newer than the latest push. Verify every bot
  finding against the code before changing anything, and separate real breaks
  from CI flakes.
- Read `.macroscope/check-run-agents/*.md` if present before replying to
  Macroscope findings.
- CodeRabbit is advisory: fix real bugs it catches, but never wait for it or
  hold a merge on it.
- Dismiss false positives or low-value asks with a written reason and resolve
  the thread (`leaving-pr-comments`).
- Keep the PR small: prove each fix, keep a permanent test only if it clears
  the repo's testing bar, and prefer deleting or narrowing code. If review
  fixes start growing the PR meaningfully, stop immediately and check with the
  user.

## Base branch and merge

- Run `git fetch` and check `main` before calling the PR ready or merging
  (`watch_pull_request` alerts on conflicts, not `BEHIND`). Rebase if `BEHIND`,
  `DIRTY`, or if new base commits touch this PR's files.
- Azure DevOps has no `BEHIND`: a build policy can expire when the target
  branch moves, and completion fails until it reruns. `pr-wait-azure-devops`
  treats expired or older-commit results as pending. Right before completing,
  re-read policies with `az repos pr policy list`.
- If another PR makes this one obsolete, unwatch, report it, and ask before
  closing unless closure was authorized.
- Merge only if explicitly requested; otherwise unwatch and report that the PR
  is ready.
