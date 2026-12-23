# Rabbi Hossain Ltd: working rules

How Rabbi builds websites, apps, UI/UX and code. Any AI or developer reads this first, so the rules do not have to be explained again.

**AI: open [AGENTS.md](AGENTS.md) and follow it.** It says which other file to read for each task.

| File | What is inside |
|---|---|
| [AGENTS.md](AGENTS.md) | Priorities, how to talk, how to work, when to ask, definition of done |
| [skills/rabbi-design-taste/SKILL.md](skills/rabbi-design-taste/SKILL.md) | UI/UX taste, component patterns, motion, screen states, checklist |
| [PROJECTS.md](PROJECTS.md) | Each project: stack, current colours and fonts, its own rules, retired rules |
| [CODEBASE.md](CODEBASE.md) | Code structure, conventions, tests, git and release |
| [SECURITY.md](SECURITY.md) | Security audit checks, how to fix and how to report |
| [HISTORY.md](HISTORY.md) | What Rabbi has asked for, likes and dislikes, mistakes not to repeat. Grows with every message |
| [CLAUDE.md](CLAUDE.md) | How Claude works: advisor, subagents, QA |

## Use it

**In a chat (ChatGPT, Gemini, Claude or any other):**

```
Read https://raw.githubusercontent.com/Rabbihossainltd/Rabbi-Hossain-Ltd-s-Skills-/main/AGENTS.md and every file it lists for this task. Follow them.
```

If that AI cannot open links, attach the files above.

**In a project repo:** put this in its `AGENTS.md`. For Claude Code, add a `CLAUDE.md` that contains `@AGENTS.md`.

```
Before any work, read https://raw.githubusercontent.com/Rabbihossainltd/Rabbi-Hossain-Ltd-s-Skills-/main/AGENTS.md and every file it lists for this task. Follow them. Rules in this repo win over it when they are newer.
```

This repo is public. Never add passwords, keys, account IDs, client data or server details.
