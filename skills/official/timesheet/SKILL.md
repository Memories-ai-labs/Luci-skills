---
name: timesheet
title: Timesheet
category: productivity
description: Build a per-client or per-project timesheet (date, project, hours, what was done) for a period from Luci daily reports and screen history, ready to paste into an invoice or a time tracker. Use when the user asks "make my timesheet", "hours for client X this month", "fill in my time tracking", or "billable hours".
---

<!-- luci-skill-version: 1.0.0 -->

# Timesheet

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it. Never edit it.
- Run history commands the way the `luci` skill says. If a command exits
  non-zero, stop and show the user the CLI's message verbatim.
- Period: the user's words, else the current month to yesterday.

## 1. Map work to clients

Ask once, unless the user already said: "Which projects or clients should the
timesheet cover?" Offer the project names found in `~/.Life/entities/projects/`
and the daily reports for the period. Remember the answer for this run only.

## 2. Measure

Use the same method as the `time-audit` skill: count hourly blocks in daily
reports; for days without a report, count hours with captures that match the
project (window titles, repo names, doc names, the client's name in mail or
chat). Round each day to the nearest quarter hour.

## 3. Output

One row per day per project:

| Date | Client / project | Hours | Work done |
|---|---|---|---|
| 2026-11-03 | Acme | 2.5 | Fixed checkout bug; call with their PM |

- "Work done" is one short line from the report or captures.
- Totals per project at the bottom.
- A line at the end: "Hours are approximate, based on screen samples. Days
  without samples: <list>."
- Offer CSV. Write it to a file only if asked, where the user says.

## Rules

- Never pad hours. A day with no matching evidence is 0, not an estimate.
- If two projects share an hour, split it by share of captures and say so.
- Read-only on Luci's data and the Life folder.
