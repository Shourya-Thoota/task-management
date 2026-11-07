# Setup mode (formerly start)

Initialize or repair the file-based workflow without overwriting established stores.

1. Inspect the project directory for `TASKS.md`, `CLAUDE.md`, and `memory/`. Read existing files first. Platform memory is separate: do not overwrite it, duplicate its full contents, or claim these files replace it.
2. Create only a missing `TASKS.md` using the hub template. Preserve existing edits and structure. Writing tasks does not schedule reminders.
3. If workplace context is missing, use workplace-memory mode (`workplace-memory.md`). Ask where the user's real task list lives if not provided; inspect only that approved source. Decode nicknames, acronyms, and codenames once, checking existing context before asking.
4. Create only confirmed entries: a compact `CLAUDE.md` hot cache, `memory/glossary.md`, and relevant `memory/people/`, `memory/projects/`, `memory/context/` files. Example names and facts in the schema are examples, not user information.
5. Offer a broader source review only when useful. Before a comprehensive scan, establish services, date range, and purpose, then use sync mode (`sync.md`). Never silently read all messages, email, documents, and calendar.
6. Report actual file paths, task counts, decoded entities, unresolved terms, and skipped sources. If already initialized, summarize readiness instead of rerunning onboarding.

Never claim a dashboard opened because an HTML file exists. Ordinary requests like "show my tasks" use the hub's task mode, not setup.
