---
name: pr-write-up
title: PR write-up
category: coding
description: Write a pull request title and description from the branch diff plus the user's Luci screen history of the session that produced it — the why, what was tried, and how it was tested. Use when the user says "write the PR description", "draft the PR", "summarize this branch for review", or before running gh pr create.
---

<!-- luci-skill-version: 1.0.0 -->

# PR write-up

The diff says what changed. Screen history says why, what was tried and
dropped, and how it was checked. Use both.

## Before you start

- Run history commands the way the `luci` skill says. If a command exits
  non-zero, continue from the diff alone and tell the user history was not
  available.

## 1. Read the branch

- `git rev-parse --abbrev-ref HEAD`, the base branch (`main` unless told),
  `git log --oneline <base>..HEAD`, `git diff --stat <base>...HEAD`, then the
  diff itself.
- The session window: from the first commit time on the branch minus two
  hours, to now.

## 2. Recover the why

Within that window:
- `search "<branch name>"`, then the main changed file names and the
  ticket id if the branch has one.
- `search "error"` / `"failed"` / `"test"` with `--app` set to the terminal
  and editor: the failure that started the work and the run that showed it
  fixed.
- Browser pages read about the problem (docs, issues, Stack Overflow): take
  titles and URLs from `usage` results.
- If there is a linked issue in the branch name, find it on screen.

## 3. Draft

```
<type>: <what changes for the user or the code, imperative, under 70 chars>

## Why
<the problem in 1–3 sentences, with the error or issue it came from>

## What changed
- <grouped by area, not by file>

## How I tested
- <commands and results actually seen on screen, or "not seen on screen —
  please fill in">

## Notes for reviewers
- <approaches tried and dropped, risky spots, follow-ups>
```

Show the draft. Run `gh pr create` only if the user asks, with this body.

## Rules

- "How I tested" lists only what history shows. Never claim tests passed
  without seeing the run.
- Never include tokens, keys, internal URLs the user did not paste, or
  private messages.
- Do not push, commit or open the PR unless asked.
