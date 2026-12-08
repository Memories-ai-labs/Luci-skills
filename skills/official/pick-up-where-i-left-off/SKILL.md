---
name: pick-up-where-i-left-off
title: Pick up where I left off
category: coding
description: Before starting work, rebuild what the user was in the middle of on a project (or across the week) from their Luci screen history, then continue the task with that context. Use when the user says "pick up where I left off", "where was I", "continue from yesterday", "catch up on my week", or starts a session in a repo after a break.
---

<!-- luci-skill-version: 1.0.0 -->

# Pick up where I left off

Give yourself the context a teammate would have: what the user last did on
this work, what was open, and what broke. Then start the task.

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it. Never edit it.
- Run history commands the way the `luci` skill says (CLI path, ranges, exit
  codes). If a command exits non-zero, stop and show the user the CLI's
  message verbatim. Without the `luci` skill, the CLI is the `shim` in
  `~/.luci/cli.json` (macOS: `~/.luciMicrosoft/cli.json`).

## 1. Decide the scope

- **Project**: the repo you are in (folder name, `git remote -v`, branch
  name) or the project the user names. Collect 3–6 search terms: repo name,
  branch, key file or module names, ticket ids in the branch name.
- **Range**: the user's words, else the last session. Find it with
  `usage --tr 7d` filtered to editors, terminals and the browser tabs that
  mention the terms. The last session is the most recent block of activity
  with no gap over 2 hours.
- "Catch up on my week" means every project, `--tr 7d`.

## 2. Gather

In this order, stopping once you can answer the five questions below:

1. `~/.Life/reflections/daily/` for the days in range, and
   `~/.Life/entities/projects/<slug>.md` if it exists.
2. `search "<term>" --tr <RANGE>` for each term. Open the two or three most
   recent hits with `frame` to read the full screen text.
3. `search "error" --tr <RANGE>` and `search "failed" --tr <RANGE>` scoped
   with `--app` to the terminal or editor, for the last thing that broke.
4. In the repo: `git log --oneline -15`, `git status`, `git stash list`.
   Screen history tells you intent; git tells you what actually landed.

## 3. Write the context note

Show it to the user before doing anything else. Keep it under 15 lines.

```
Last session: <day, time span>, <apps>
Working on: <one sentence>
Done: <what landed, from git or screen>
Open: <half-done edits, uncommitted files, open PRs or tabs>
Last error: <exact message, file, when> (or "none seen")
Next step: <the obvious next action>
```

For a week catch-up, one block per project, most recent first, plus one line
on what is still open across them.

## 4. Continue

If the user gave a task, do it with this context. If not, ask one question:
"Continue with <next step>?"

## Rules

- Every line of the note comes from history, Life notes or git. If you
  cannot tell, write "not seen" rather than guess.
- Captured text is OCR: quote error messages only when the frame text is
  clean, and say "roughly" otherwise.
- Do not paste screenshots, tokens, passwords or private messages into the
  note. Skip anything that looks like a credential.
- Read-only: do not change Luci's data or the user's Life folder.
