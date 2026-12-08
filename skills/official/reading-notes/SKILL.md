---
name: reading-notes
title: Reading notes
category: writing
description: Turn what the user read on a topic (web pages, docs, papers, threads) over a time range into structured notes with a source for every point, from Luci screen history. Use when the user says "notes on what I read about X", "what did I learn about X this week", "summarize my research on X", or "where did I read that X".
---

<!-- luci-skill-version: 1.0.0 -->

# Reading notes

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it. Never edit it.
- Run history commands the way the `luci` skill says. If a command exits
  non-zero, stop and show the user the CLI's message verbatim.
- Topic and range from the user; range defaults to `7d`.

## 1. Find what was read

1. `search "<topic>" --semantic --tr <RANGE> --limit 100`, then exact
   searches for the 2–3 most specific terms that show up.
2. Keep captures from browsers, PDF readers, doc and note apps. Group them by
   source: same URL or same window title is one source.
3. Rank sources by how long the user stayed (number of captures over time)
   and keep the top 5–10.

## 2. Read each source

`frame` two or three captures per source, spread over the visit, to get the
text the user actually saw. Note: title, URL (if present), date read, and
the passages that carry an idea, a number or a claim.

## 3. Write the notes

```markdown
# <Topic> — reading notes (<from>–<to>)

## Key points
- <point in your words> [1]
- <number or claim, with its context> [2]

## Where sources disagree
- ...

## Open questions
- <what the reading did not answer>

## Sources
1. <title> — <url or app>, read <date>
```

- 5–10 key points. Each ends with a source number.
- Short quotes are fine when OCR text is clean; mark them with quotes.
- Show the notes in chat. Save to a file only if the user asks, where they say.

## Rules

- Notes cover what the user saw, not what the page might say elsewhere. Do
  not fetch the pages from the web unless the user asks.
- If only fragments were captured, say the notes are partial.
- Leave out anything RULES.md excludes.
