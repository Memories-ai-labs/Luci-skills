---
name: meeting-follow-up
title: Meeting follow-up
category: productivity
description: After a call, draft the follow-up message (thanks, decisions, owners, dates) from the Luci transcript and what was on screen, and suggest the user's own action items as to-dos. Use when the user says "follow up on that call", "draft the follow-up email", "send a recap to the team", or "what do I owe them after the meeting".
---

<!-- luci-skill-version: 1.0.0 -->

# Meeting follow-up

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it. Never edit it.
- Run history commands the way the `luci` skill says. If a command exits
  non-zero, stop and show the user the CLI's message verbatim.

## 1. Find the meeting

- If the user names it, use that. Otherwise take the most recent meeting:
  the newest `~/.Life/reflections/meetings/` file from today or yesterday,
  else the most recent stretch of transcript in `transcript --tr 24h`.
- Confirm in one line before drafting: "Following up on <title>, <time>,
  with <people>." If two meetings are equally likely, ask which.

## 2. Read it

- If a meeting write-up exists, start from it.
- Read the full transcript for the window: `transcript --tr <fromMs>:<toMs>`
  with no keywords.
- `usage` for the same window to see what was shared on screen (doc titles,
  slides, links). Use `frame` on the one or two moments that matter.

Pull out:
- Decisions (who agreed to what)
- Action items, each with an owner and a date if one was said
- Open questions nobody answered
- Links or documents that were promised

## 3. Draft the message

```
Subject: <meeting> — follow-up

Hi <names>,

Thanks for <one specific thing>.

Decisions
- ...

Next steps
- <owner>: <action> by <date>

Open questions
- ...

<sign-off>
```

- Short. A follow-up is read in 30 seconds.
- Write in the language the meeting was held in.
- Owners and dates only when they were said. Otherwise "owner?" so the user
  fills it in.

## 4. Suggest to-dos

The user's own action items go into `~/.Life/todos/<project-slug>.md` under
`## Suggested by Luci`, following the `luci-todos` skill: one line, starts
with a verb, a `<!-- from: reflections/meetings/<file> -->` source when a
write-up exists, at most three, skip duplicates. Ask before writing if the
project is unclear.

## Rules

- Never send the message. Show the draft; the user sends it.
- Quote people only when the transcript is clear. Speaker labels can be
  wrong; when it matters, say "someone said".
- Leave out side talk, personal remarks and anything RULES.md excludes.
