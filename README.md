# Luci Skills

Official and community-reviewed agent skills for **[LUCI](https://luci.memories.ai)** — a local-first desktop memory app for **Apple Silicon macOS** and **standard Windows 10/11** (no Copilot+ NPU required) that captures your screen history and bot-free meeting transcripts on your machine and exposes that context to your AI coding agents.

- **Works across your agents:** Claude Code, Cursor, Codex, OpenCode, GitHub Copilot CLI, Kiro, and auto-discovered ACP agents (Gemini CLI, Goose, Qwen Code, etc.).
- **Local-first & flexible:** Capture, understanding, and storage run on your machine by default; pair with local models (**Foundry Local**, **Ollama**, **LM Studio**) for on-device Q&A and note-writing, or connect your preferred cloud coding agent with per-agent permission controls.
- **Pricing transparency:** Local recording, transcription, timeline, and personal search are free. Agent access to your history needs LUCI Pro, and new accounts get a 5-day free Pro welcome gift with no card required. LUCI Pro starts at **$8/mo** billed yearly ($10/mo monthly) or **$149 Lifetime** — see [luci.memories.ai](https://luci.memories.ai).

## Installation

Choose **one** method below (avoid installing both the plugin bundle and `npx skills` copies at the same time):

<details open>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugin marketplace add Memories-ai-labs/Luci-skills
claude plugin install luci-skills
```

Or, from inside a session:

```
/plugin marketplace add Memories-ai-labs/Luci-skills
/plugin install luci-skills
/reload-plugins
```

</details>

<details>
<summary><strong>Codex</strong></summary>

```bash
codex plugin marketplace add Memories-ai-labs/Luci-skills
codex plugin add luci-skills@luci
```

Codex lists the skills under `luci-skills:`, for example `luci-skills:distill-my-life`.

</details>

<details>
<summary><strong>Cursor, and other agents</strong></summary>

```bash
npx skills add Memories-ai-labs/Luci-skills
```

Or install globally, for every project:

```bash
npx skills add Memories-ai-labs/Luci-skills -g
```

Pick which coding agents to install it on. Files land in your repo as ordinary files
you own and can edit. Pull later changes with `npx skills update`.

</details>

<details>
<summary><strong>Or ask your agent</strong></summary>

```
Install this agent skill for me: https://github.com/Memories-ai-labs/Luci-skills
```

</details>

## How to use

1. Install the skills into your coding agent (see above).
2. **Ask what you previously saw, read, did, or heard** — `/luci:luci` searches
   live history through the Luci CLI. If the Luci app is not running, it reads
   matching notes under `~/.Life/` instead. If both are empty, it asks you to
   open the Luci app, leave it running for a while, then try again.
3. **Run `/luci:distill-my-life`** whenever you want to catch up. On the first run
   it creates `~/.Life/` (`reflections/daily/` and `entities/`) if they are
   missing, then pulls each missing day from Luci and writes one report per day
   under `~/.Life/reflections/daily/`. New people, organizations, projects, and
   tools are written under `~/.Life/entities/` without asking. If
   `~/.Life/CLAUDE.md` or `~/.Life/AGENTS.md` already has writing rules, those
   are used. Once there are 3 days of reports, it also writes your profile with
   `luci-profile`, and rewrites it when it is more than a week old.
4. **Run `/luci:summarize-meeting`** after a call — or paste the prompt Luci
   shows when a meeting ends. It pulls that window's screen activity and
   transcript, writes one file under `~/.Life/reflections/meetings/`, and
   updates the entity files for whoever was there.
5. **Run `/luci:luci-profile`** to redo your profile now, without waiting for
   distill. It reads your daily reports, meetings and entities and writes
   `~/.Life/profile.md`: what you are working on, how you work, who you work
   with, and a couple of questions it could not settle. The Luci app shows it
   as your profile and type card.

Write `~/.Life/RULES.md` by hand to say who is who and what to leave out.
`distill-my-life`, `summarize-meeting` and `luci-profile` read it before every
run and never write to it.

## Reference

<!-- Descriptions below are the frontmatter `description` of each skill — edit them in
     the SKILL.md, not here. -->

| Skill | Description |
| --- | --- |
| [`/luci:luci`](./skills/official/luci/SKILL.md) | Search and summarize personal activity history with the Luci CLI. Falls back to `~/.Life` notes when the Luci app is not running. |
| [`/luci:distill-my-life`](./skills/official/distill-my-life/SKILL.md) | Distill each day's raw activity into an objective daily report under `~/.Life/reflections/daily/`. Creates `~/.Life` if it is missing, and writes new entities under `~/.Life/entities/`. |
| [`/luci:summarize-meeting`](./skills/official/summarize-meeting/SKILL.md) | Write one meeting into `~/.Life/reflections/meetings/`, with the people, organizations, and projects it touched. |
| [`/luci:luci-profile`](./skills/official/luci-profile/SKILL.md) | Write or rewrite `~/.Life/profile.md`, the user's Luci profile, from their daily reports, meeting write-ups and entities. |
| [`/luci:luci-todos`](./skills/official/luci-todos/SKILL.md) | Read and write the user's per-project to-do lists in `~/.Life/todos/`. Use when the user asks to add, tick, edit or list a to-do, asks what is left on a project, or when a distill run suggests to-dos from a daily report. |
| [`/luci:local-model-selection`](./skills/official/local-model-selection/SKILL.md) | Pick, install and connect a local AI model for the Luci app: Foundry Local (built into Luci), Ollama or LM Studio, with a model sized to this computer's memory. |
| [`/luci:luci-setup`](./skills/official/luci-setup/SKILL.md) | Connect this agent to the Luci app: find Luci's CLI, install the `luci` skill where this agent reads skills, and check that it answers. |
| [`/luci:build-in-public-post`](./skills/official/build-in-public-post/SKILL.md) | Draft a short social post (X, LinkedIn, Jike, Xiaohongshu) about what you built or shipped today from Luci screen history, and pick a safe screenshot to go with it. |
| [`/luci:daily-standup`](./skills/official/daily-standup/SKILL.md) | Draft your standup (yesterday, today, blockers) from what you actually did, using Luci screen history, Life notes and to-dos. |
| [`/luci:meeting-follow-up`](./skills/official/meeting-follow-up/SKILL.md) | After a call, draft the follow-up message (thanks, decisions, owners, dates) from the Luci transcript and what was on screen, and suggest your own action items as to-dos. |
| [`/luci:pick-up-where-i-left-off`](./skills/official/pick-up-where-i-left-off/SKILL.md) | Rebuild what you were in the middle of on a project (or across the week) from Luci screen history, then continue the task with that context. |
| [`/luci:pr-write-up`](./skills/official/pr-write-up/SKILL.md) | Write a pull request title and description from the branch diff plus your Luci screen history of the session that produced it — the why, what was tried, and how it was tested. |
| [`/luci:pre-meeting-brief`](./skills/official/pre-meeting-brief/SKILL.md) | Before a call, put everything your history knows about a person, company or topic on one page — past meetings, recent messages, open promises on both sides, and what to ask. |
| [`/luci:reading-notes`](./skills/official/reading-notes/SKILL.md) | Turn what you read on a topic (web pages, docs, papers, threads) over a time range into structured notes with a source for every point, from Luci screen history. |
| [`/luci:time-audit`](./skills/official/time-audit/SKILL.md) | Break down where your time went over a day, week or month — by project and by kind of work — from Luci daily reports and screen history, as a table and an optional chart. |
| [`/luci:timesheet`](./skills/official/timesheet/SKILL.md) | Build a per-client or per-project timesheet (date, project, hours, what was done) for a period from Luci daily reports and screen history. |
| [`/luci:weekly-review`](./skills/official/weekly-review/SKILL.md) | Fold a week of Luci daily reports and meeting write-ups into one review (what shipped, where time went, what is still open, next week) under `~/.Life/reflections/weekly/`. |
| [`/luci:what-did-i-promise`](./skills/official/what-did-i-promise/SKILL.md) | Find commitments you made to other people in calls, chats and email over a time range, grouped by person, with whether each looks done. |

## License

MIT — see [LICENSE](LICENSE).
