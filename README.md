# Task Management

An agent skill for tracking tasks in a plain `TASKS.md` file: adding and triaging work, first-run setup, syncing with approved sources like GitHub and email, and decoding workplace shorthand, nicknames, and project names.

**By [Vibhav Thoota](https://github.com/Shourya-Thoota) / [Pansophy LLC](https://github.com/Shourya-Thoota).**

[X](https://x.com/vibhavgpt) · [Instagram](https://www.instagram.com/vibhavgpt.ai) · [Threads](https://www.threads.com/@vibhavgpt.ai) · [Bluesky](https://bsky.app/profile/vibhavgpt.bsky.social) · [Facebook](https://facebook.com/vibhavgpt) · [YouTube](https://youtube.com/@vibhavthoota) · [Reddit](https://www.reddit.com/u/VibhavGPT/s/jzbdYuNPoV)

## What it does

- **Task operations.** Add, edit, complete, and summarize tasks in a structured `TASKS.md` (Active / Waiting On / Someday / Done) with a stable entry format, known deadlines, overdue items, and waiting durations computed only from recorded dates.
- **First-run setup.** Creates or repairs `TASKS.md`, project context, and the memory layout without restarting setup just because a file exists.
- **Source sync.** Reconciles tasks with approved sources — GitHub issues, email threads, other systems — with stale-item triage, keeping artifacts separate and never inventing owners, deadlines, or completion status.
- **Workplace memory.** Decodes nicknames, acronyms, and codenames into the people, projects, and decisions they refer to, and records updates to that context.

## What it is not

Not a scheduler: "remind me" is handled by a real notification workflow, and a due date is not a notification. No dashboards, no automatic inbox scans, no replacement for platform memory. Inferred action items from meetings or messages are proposed with evidence and confirmed before being added.

## What's inside

```
SKILL.md                              # Mode routing and task-file contract
references/setup.md                   # First-run setup and repair
references/sync.md                    # Source reconciliation and triage
references/workplace-memory.md        # Shorthand decoding and context updates
references/workplace-memory-schema.md # Schema for stored workplace context
```

## Install

This is an [Agent Skill](https://agentskills.io) (a `SKILL.md` package). Clone it into your agent's skills directory:

```bash
git clone https://github.com/Shourya-Thoota/task-management ~/.claude/skills/task-management
```

Works with any agent that supports the Agent Skills format (Claude Code, Perplexity Computer, and others). No dependencies.

## License

[MIT](LICENSE) — Copyright (c) 2026 Pansophy LLC.
