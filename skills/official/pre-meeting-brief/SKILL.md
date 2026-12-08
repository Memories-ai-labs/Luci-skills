---
name: pre-meeting-brief
title: Pre-meeting brief
category: productivity
description: Before a call, put everything the user's history knows about a person, company or topic on one page — past meetings, recent messages, open promises on both sides, and what to ask. Use when the user says "brief me before my call with X", "what do I know about X", "prep me for the meeting with X", or "last time we talked to X".
---

<!-- luci-skill-version: 1.0.0 -->

# Pre-meeting brief

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it, especially "Who is who"
  and "Leave out". Never edit it.
- Run history commands the way the `luci` skill says. If a command exits
  non-zero, stop and show the user the CLI's message verbatim.

## 1. Pin down who

Take the name the user gave. Look in `~/.Life/entities/people/` and
`entities/orgs/` for a matching file; RULES.md may map nicknames. If the name
matches nobody and nothing in `search "<name>" --tr 2w`, say so and ask for
another spelling.

## 2. Gather

1. The entity file: its dated bullets are the relationship timeline.
2. Every `reflections/meetings/` file that mentions the name.
3. `search "<name>" --tr 30d` across screen text: chats, mail, docs. Open the
   most recent and the most relevant with `frame`.
4. `transcript "<name>" --tr 30d` for calls where they came up.
5. The company or project they belong to, the same way, if it is named.

## 3. Write the brief

Show it in chat; save only if the user asks.

```
<Name> — <role / company, if known>

Last contact: <date, where>
History: 3–5 dated bullets, newest first
What they care about: 1–3 lines, from what they said or wrote
Open on your side: promises the user made, not yet done
Open on their side: what they owe the user
Worth asking: 2–3 questions that follow from the above
```

## Rules

- Every line cites a date or a source. If history is thin, the brief is short
  and says "first recorded contact" where true.
- No guessing about personality or motives. Report what was said and done.
- Never send it anywhere.
- Read-only: do not change Luci's data or the Life folder.
