---
name: luci-todos
title: Project To-dos
category: memory
description: Read and write the user's per-project to-do lists in ~/.Life/todos/. Use when the user asks to add, tick, edit or list a to-do, asks what is left on a project, or when a distill run suggests to-dos from a daily report.
---

<!-- luci-skill-version: 1.0.0 -->

# Project to-dos

Luci's To-dos page reads these files as data. The line shapes below are the
schema; keep them exactly, or the page drops the line.

Windows: `%USERPROFILE%\.Life\todos\`.

## The files

One file per project: `~/.Life/todos/<slug>.md`. The slug is the project's
entity slug, so `todos/luci-desktop.md` belongs with
`entities/projects/luci-desktop.md`. Reuse that slug when the entity exists.
For a new project, make one the same way distill does: lowercase ASCII,
digits, hyphens.

```markdown
# Luci Desktop

- [ ] Fix Windows sign-in drop-off before 1.0.35
  41% of Windows installs never finish sign-in
- [ ] Remove the login token Luci stored in screen memory <!-- from: reflections/daily/2026-10-05.md -->
- [x] Publish v1.0.33

## Suggested by Luci

- [ ] Commit plans 050 and 051 <!-- from: reflections/daily/2026-10-06.md -->
```

- `# <Project name>` is the first line. The page shows it as the project's
  name.
- **To-do**: `- [ ] <title>` open, `- [x] <title>` done. One line, short,
  starts with a verb.
- **Description** (optional): the next line, indented two spaces. One line.
  It belongs to the to-do above it and moves with it.
- **Source** (optional): `<!-- from: <path relative to ~/.Life> -->` at the
  end of the checkbox line. It means "Luci found this", and the page links it
  to that report. A to-do the user typed carries no source.
- Done to-dos stay in the file. The page hides them under Completed, and the
  next distill reads them to see what got finished.
- `## Suggested by Luci` is always the last section. Everything above it
  belongs to the user.

## Two kinds of write

**The user asked.** Do what they said, in the user's section:

- Add: append `- [ ] <title>` after the last to-do above `## Suggested by Luci`
  (or at the end, when there is no suggestions section). Create the file with
  its `# <Project name>` line if it does not exist. No source comment.
- Tick, untick, rename, reword, delete: change only that line and its
  description.
- Unclear which project: list the projects in `todos/` and ask.

**Luci noticed** (a distill run, or any run the user did not ask for a to-do
in). Write only under `## Suggested by Luci`, adding the heading if it is
missing. Every suggestion carries a source comment pointing at the report it
came from. The user's section stays exactly as you found it: their wording,
their order, their ticks. They accept a suggestion by moving it up; they
dismiss it by deleting it.

A suggestion earns its place when the evidence shows an open loop: something
the user said they would do, promised someone, or started and left
unfinished. Skip it when any to-do in the file, open or done, already covers
it, and skip anything `~/.Life/RULES.md` says to leave out. At most three new
suggestions per project per run.

## Reading

To answer "what's left on X", read `todos/<slug>.md` and list the open
to-dos above `## Suggested by Luci`, then the suggestions separately, marked
as Luci's.
