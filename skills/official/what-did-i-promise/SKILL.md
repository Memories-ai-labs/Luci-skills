---
name: what-did-i-promise
title: What did I promise
category: productivity
description: Find commitments the user made to other people in calls, chats and email ("I'll send", "I will check", "let me get back to you") over a time range, grouped by person, with whether each looks done. Use when the user asks "what did I promise", "what do I owe people", "did I forget to follow up on anything", or "open loops this week".
---

<!-- luci-skill-version: 1.0.0 -->

# What did I promise

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it. Never edit it.
- Run history commands the way the `luci` skill says. If a command exits
  non-zero, stop and show the user the CLI's message verbatim.
- Range: the user's words, else `7d`.

## 1. Find candidate promises

Search speech and screen for commitment phrases, in English and in any
other language the user works in (check recent Life notes for it):

- `transcript "I'll" --tr <RANGE>`, `"I will"`, `"let me"`, `"get back to you"`,
  `"send you"`, `"by tomorrow"`, `"next week"`
- `search` with the same phrases, `--app` limited to chat and mail apps you
  see in `usage` (Slack, Teams, WeChat, Outlook, Gmail in a browser…)
- Chinese examples: `我来`, `我会`, `回头发你`, `明天给你`, `我看一下`
- `reflections/meetings/` action items assigned to the user

## 2. Keep only real ones

A promise needs the user as the speaker or sender, a concrete action, and
someone it is owed to. Drop:
- things other people promised (list those separately as "Owed to you")
- vague pleasantries ("let's catch up sometime")
- anything RULES.md leaves out

Use `frame` to check who wrote a chat line when OCR makes it unclear.

## 3. Check if it was done

For each promise, one or two searches after the promise time for the
deliverable (the file name, "sent", the person's name in a sent-mail view).
Mark: **done** (evidence seen), **open** (nothing seen), **unclear**.

## 4. Report

```
Open
- <person>: <what> — promised <day> in <app/call>
Unclear
- ...
Done
- ... (evidence: <day>, <where>)
Owed to you
- <person>: <what>
```

Then offer: "Add the open ones to your to-dos?" If yes, write them under
`## Suggested by Luci` per the `luci-todos` skill, one per promise, with a
source comment when a Life note backs it.

## Rules

- Quote the promise in the user's own words when the text is clean.
- "Open" means no evidence found, not proof it was forgotten. Say so once.
- Never message anyone.
