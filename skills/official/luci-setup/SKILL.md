---
name: luci-setup
title: Connect to Luci
category: other
description: Connect this agent to the Luci app so it can answer questions about the user's own screen and meeting history. Finds Luci's CLI, installs the luci skill where this agent reads skills, and checks that it answers. Use when the user asks to set up, connect or install Luci in this agent, or pastes Luci's setup prompt.
---

<!-- luci-skill-version: 1.0.0 -->

# Connect this agent to Luci

Luci records the user's screen and meetings on this computer and answers
questions about them through a command-line tool. Connecting means three
things: find that tool, install the `luci` skill where you read skills, and
check that it answers. You can't click inside Luci, so leave every Luci step
to the user and spell out the buttons.

## 1. Find Luci's CLI

Read the discovery file for this platform:

- Windows: `~/.luci/cli.json`
- macOS: `~/.luciMicrosoft/cli.json`

Its `shim` value is the CLI's absolute path; call it `<CLI>` below and quote
it. If the file is missing, try `where luci` (Windows) or `command -v luci`
(macOS).

If neither finds it, Luci isn't installed or hasn't been opened yet. Tell the
user to install Luci from https://luci.memories.ai, open it once, and paste
the setup prompt again. Stop here.

## 2. Install the luci skill

Find your own global skills folder:

| Agent | Skills folder |
| --- | --- |
| Claude Code | `~/.claude/skills` |
| Codex | `~/.codex/skills` |
| Cursor | `~/.cursor/skills` |
| OpenCode | `~/.config/opencode/skills` |
| Grok | `~/.grok/skills` |
| Antigravity | `~/.gemini/config/skills` |

Another agent: use the folder your own documentation names for global
skills.

- If `<skills folder>/luci/SKILL.md` already exists, leave it. Luci keeps
  that copy up to date itself.
- Otherwise download
  https://raw.githubusercontent.com/Memories-ai-labs/Luci-skills/main/skills/official/luci/SKILL.md
  and save it as `<skills folder>/luci/SKILL.md`.

If you don't load skills from a folder at all, skip the install. Tell the
user that, when they ask about their past, you will read
https://github.com/Memories-ai-labs/Luci-skills/tree/main/skills/official/luci
and follow it.

## 3. Check that it answers

Run:

```text
<CLI> usage --tr 30m --limit 5
```

- Exit code 0: it works. An empty result is fine; Luci may have only just
  started recording.
- Any other exit code: tell the user Luci could not be reached, quote the
  CLI's one-line message exactly, and ask them to open Luci and try again.
  Don't retry in a loop.

## 4. Tell the user

Say, in a few lines:

- Luci is connected, and where the skill went (or that you'll read it from
  GitHub).
- If you only load skills when a session starts, they need a new session.
- How to ask: `/luci` followed by a question, or just ask about their past,
  for example "What was I working on before lunch?"
- If something didn't work: email techsupport@memories.ai.

## Rules

- Change nothing inside Luci's own folders (`~/.luci`, `~/.luciMicrosoft`).
- Don't touch any other skill in the skills folder.
- Use only the read-only `usage` command for the check.
- Don't show the user any of the history the check returned.
