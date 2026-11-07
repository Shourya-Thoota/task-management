---
name: task-management
description: "Track tasks in TASKS.md, set up the productivity workflow, sync tasks with approved sources, and decode workplace shorthand, nicknames, and project names. Use for task lists, waiting items, triage, setup, or context lookups; not scheduled reminders, automatic inbox scans, or replacing platform memory."
metadata:
  version: "2.0.0"
---

# Productivity

One skill for tasks, first-run setup, source reconciliation, and workplace context. Former start, update, and memory-management guidance is built in; do not load or reinstall them.

## Pick the mode

| Request | Mode |
|---|---|
| Add, edit, complete, or summarize tasks | Tasks, below |
| First-time setup or repair of `TASKS.md`, `CLAUDE.md`, `memory/` | Read `references/setup.md` |
| Sync tasks with GitHub, email, or other approved sources; stale-item triage | Read `references/sync.md` |
| Decode a nickname, acronym, codename, or update workplace context | Read `references/workplace-memory.md` |

Run modes inside one pass. Never restart setup because a task file exists, and never loop between modes.

## Task file contract

Use `TASKS.md` in the intended project directory. Read before editing; do not silently switch stores or overwrite concurrent changes. Create a missing file with this template:

```markdown
# Tasks

## Active

## Waiting On

## Someday

## Done
```

Use `- [ ] **Task title** - context, for whom, due YYYY-MM-DD` with sub-bullets for details and source URL/ID. Use `since YYYY-MM-DD` only when the waiting date is known. Complete with `- [x] ~~Task title~~ (YYYY-MM-DD)` and move to Done.

## Tasks

1. Read the file and identify the operation. Resolve material shorthand with workplace-memory mode before acting.
2. For summaries show Active and Waiting On, known deadlines, and overdue items. Calculate waiting duration only from a recorded since date.
3. For explicit add/edit/complete requests, apply the change and preserve unrelated entries. Clarify ambiguous matches and dates.
4. For action items inferred from meetings or messages, offer candidates with evidence and ask before adding. Never invent owners, deadlines, or completion status.
5. Reread the changed file; verify section placement and checkbox/date/title consistency, then report the actual edit. Keep Done history; archive only on request or an approved retention policy.

"Remind me" can mean a real future notification: use the automation workflow for that, and say separately whether a task was recorded and whether a reminder was actually scheduled. A due date is not a notification.

No dashboard, `${CLAUDE_PLUGIN_ROOT}`, CONNECTORS.md, or slash commands are required. A requested dashboard is separate UI work with explicit persistence; a text file is not an auto-saving app.
