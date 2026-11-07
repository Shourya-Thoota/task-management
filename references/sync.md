# Sync mode (formerly update)

Keep `TASKS.md` and workplace context current without turning guesses into commitments.

1. Read `TASKS.md` and relevant memory. If absent, run only the needed part of `setup.md`. Default to known approved sources; a comprehensive review needs an explicit source set and date range.
2. Fetch assignments and statuses from authorized sources. Keep source URL/ID, assignee, source status, and observed date. For GitHub use an explicit verified repository, for example `gh issue list --repo OWNER/REPO --assignee @me`; never assume the workspace is a checkout.
3. Match by stable source ID/URL first, then title plus context. Fuzzy titles alone do not justify merging. An item missing from a query is not automatically done or deleted. Report inaccessible sources and incomplete pagination.
4. Present additions, external completions, changed deadlines, and ambiguous matches for approval unless the user authorized that exact automatic sync. Apply approved edits with the hub's task contract, keeping provenance and avoiding duplicates.
5. Flag overdue tasks, items known active for 30+ days, and missing context. Do not invent creation dates or infer abandonment from inactivity. Ask whether to complete, reschedule, or move ambiguous items.
6. Use workplace-memory mode for unresolved terms and confirmed enrichment: people, projects, links, status, deadlines. Keep inferred explanations provisional until confirmed.
7. Report actual changes, unresolved candidates, skipped sources, and the time window covered. Do not claim full sync if gaps remain.

For an authorized comprehensive review, inspect only the agreed chat/email/document/calendar scope. Quote or link actionable evidence and separate explicit assignments from inferred follow-ups. A recurring meeting alone is not a task. Present candidates for confirmation rather than auto-adding. Sync never schedules notifications; if a step cannot be applied, show the proposed diff without claiming it was applied.
