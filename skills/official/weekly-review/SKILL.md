---
name: weekly-review
title: Weekly review
category: productivity
description: Fold a week of Luci daily reports and meeting write-ups into one review (what shipped, where time went, what is still open, next week) and save it under ~/.Life/reflections/weekly/. Use when the user says "weekly review", "review my week", "what did I do this week", or "write my week".
---

<!-- luci-skill-version: 1.0.0 -->

# Weekly review

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it. Never edit it.
- Run history commands the way the `luci` skill says. If a command exits
  non-zero, stop and show the user the CLI's message verbatim.
- Get today's date from the shell.

## 1. Pick the week

Default: the last complete Monday–Sunday week. "This week" means Monday to
yesterday. Name it by ISO week: `YYYY-Www`.

## 2. Gather

1. Every `~/.Life/reflections/daily/YYYY-MM-DD.md` in the week, and every
   `reflections/meetings/` file dated in it.
2. For days without a report, a light pass with `usage --tr <that day>` so
   the week has no silent holes. Do not write daily reports here; mention
   that `distill-my-life` can fill them.
3. `~/.Life/todos/*.md`: what was ticked this week, what is still open.
4. `~/.Life/entities/projects/` for project names.

## 3. Write

Path: `~/.Life/reflections/weekly/YYYY-Www.md` (create the folder; reuse the
file if it exists and the user asked to redo it).

```markdown
---
week: YYYY-Www
from: YYYY-MM-DD
to: YYYY-MM-DD
days_with_reports: <n>
projects: [<slug>, ...]
---

# Week <ww>: <one-line headline>

## Shipped
- <outcome> (<project>, <day>)

## Where the time went
| Project | Hours (approx.) | Days |
|---|---|---|

## Meetings
- <date> <title>: <decision or outcome>

## Still open
- <item> (<project>) — from to-dos or unfinished work

## Next week
- <3–5 items, each tied to something open above>
```

Hours: count hourly blocks per project in the daily reports. Say "approx."
and never add hours for days without reports.

Then show the user the headline, the Shipped list and the path.

## Rules

- Objective, like the daily reports: what happened, not praise or advice.
- Every Shipped line cites a day that shows it.
- Never fabricate. A thin week gets a short review.
- Only write the one weekly file. Do not edit daily reports, to-dos or
  entities.
