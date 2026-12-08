---
name: time-audit
title: Where did my time go
category: memory
description: Break down where the user's time went over a day, week or month — by project and by kind of work (coding, meetings, docs, chat, browsing) — from Luci daily reports and screen history, as a table and an optional chart. Use when the user asks "where did my time go", "how much time did I spend on X", "time breakdown this week", or "am I spending too much time in meetings".
---

<!-- luci-skill-version: 1.0.0 -->

# Where did my time go

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it. Never edit it.
- Run history commands the way the `luci` skill says. If a command exits
  non-zero, stop and show the user the CLI's message verbatim.
- Range: the user's words, else the last 7 days. Get dates from the shell.

## How time is measured

Luci samples the screen; it does not log durations. Two sources, in order:

1. **Daily reports** (`~/.Life/reflections/daily/`): each `## HH:MM–HH:MM`
   block is one hour of observed work and names the project and apps.
   Count blocks. Blocks marked "no samples" count as untracked.
2. **Captures**, for days without a report: `usage --tr <fromMs>:<toMs>` hour
   by hour (results are capped, so query one hour at a time). An hour with
   captures counts for the apps in it, split by share of captures. Gaps
   between captures over 10 minutes are untracked.

Say which days came from which source.

## 1. Classify

- **Project**: from report text and window titles (repo names, doc titles,
  entity names in `~/.Life/entities/projects/`).
- **Kind**: Coding (editors, terminals, code hosts), Meetings (call apps,
  meeting write-ups), Docs (doc editors, note apps), Chat (Slack, Teams,
  WeChat, mail), Browsing (browser not matched to a project), Other.

## 2. Report

```
<range>: ~<tracked hours> h tracked (<n> days, <m> from reports)

By project
| Project | Hours | Share |
By kind
| Kind | Hours | Share |

Notable
- <2–4 plain observations: biggest block, longest focus stretch, day with
  most meetings>
```

If the user asks for a chart, or the environment can show HTML or images,
draw a bar chart of hours by project.

## Rules

- Round to the nearest half hour and always say "approx.".
- Untracked is not idle. Never read a gap as "not working".
- No judgment about the user's habits unless they ask for advice.
- Read-only.
