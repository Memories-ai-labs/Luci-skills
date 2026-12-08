---
name: build-in-public-post
title: Build-in-public post
category: writing
description: Draft a short social post (X, LinkedIn, Jike, Xiaohongshu) about what the user built or shipped today, from Luci screen history, and pick a safe screenshot to go with it. Use when the user says "write a post about what I shipped", "build in public update", "tweet about today's progress", or "dev log post".
---

<!-- luci-skill-version: 1.0.0 -->

# Build-in-public post

## Before you start

- Read `~/.Life/RULES.md` if it exists and follow it. Never edit it.
- Run history commands the way the `luci` skill says. If a command exits
  non-zero, stop and show the user the CLI's message verbatim.
- Range: the user's words, else today.

## 1. Find the story

1. Today's `reflections/daily/` report if it exists, else `usage --tr <today>`.
2. Pick one thing worth posting: a feature that works now, a bug finally
   fixed, a number that moved, a before/after. One story per post.
3. Confirm with `search` and `frame`: the moment it worked (green test run,
   the UI showing the result, the deploy).

## 2. Draft

Ask for the platform if not given; default X.

- X: under 260 characters, first line is the hook, no hashtags unless the
  user uses them.
- LinkedIn: 3 short paragraphs, what / why it was hard / what is next.
- Chinese platforms: write in Chinese, casual, title line for Xiaohongshu.

Give two variants with different hooks.

## 3. Pick a screenshot

Choose the capture that shows the result best. Before suggesting it, read its
`frame` text and reject it if it shows any of: names or faces of other
people, private chats, email addresses, API keys or tokens, internal URLs,
customer data, unreleased numbers. If it passes, export it with
`image <ID> -o <path>` into the current folder and tell the user the path.
If none pass, say so and suggest what to screenshot by hand.

## Rules

- Never post. Show the drafts and the image path.
- Claims must match what the screen showed. No invented metrics.
- Match the user's voice: if earlier posts by them are visible in history
  (`search` on the platform), mirror their length and tone.
