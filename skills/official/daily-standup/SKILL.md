---
name: daily-standup
title: Daily standup
category: productivity
description: Draft the user's standup (yesterday, today, blockers) from what they actually did, using Luci screen history, Life notes and to-dos. Use when the user says "write my standup", "standup update", "what did I do yesterday for standup", or asks for a daily status update.
---

<!-- luci-skill-version: 1.0.0 -->

# Daily standup

Draft a standup the user can paste with light edits.

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it, especially "Leave out".
- Run history commands the way the `luci` skill says. If a command exits
  non-zero, stop and show the user the CLI's message verbatim.
- Get today's date and weekday from the shell. Never guess it.

## 1. Pick "yesterday"

The last working day before today: on Monday that is Friday, unless the
history shows weekend work. Use `<fromMs>:<toMs>` for that local day.

## 2. Gather

1. `~/.Life/reflections/daily/<that day>.md` if it exists. It is already
   grouped by hour and project; use it as the backbone.
2. If there is no report, rebuild the day: `usage --tr <day>` (page through
   with smaller ranges if results are capped), then `search` for project
   names you see to confirm what was done.
3. Today so far: `usage --tr <since midnight>`.
4. `~/.Life/todos/*.md` open items, for "Today".
5. Blockers: `search "error"`, `"blocked"`, `"waiting"`, `"failed"` across
   yesterday, and anything in a meeting write-up for that day marked as
   waiting on someone.

## 3. Write

```
Yesterday
- <outcome, past tense, one line> (<project>)
Today
- <planned work, starts with a verb>
Blockers
- <what, who or what it waits on>  — or "None"
```

- 3–5 bullets for Yesterday. Outcomes, not apps: "Shipped the onboarding
  copy fix", not "Used VS Code for 3 hours".
- Today comes from open to-dos and from work left half-done yesterday.
  Mark guesses with "(likely)".
- Group by project when there are more than two.
- Match the user's language if they wrote to you in another language.

## Rules

- Every Yesterday bullet must trace to a report line, a capture or a commit.
  If the day has no history, say so and ask the user what to include.
- No meeting chit-chat, private chats, personal browsing or anything RULES.md
  leaves out.
- Do not post it anywhere. Show the draft.
- Read-only: do not change Luci's data or the Life folder.
