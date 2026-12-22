# Tracker Adapter: Jira (`jira`)

Load this file **only** when `tracker: jira`. Strictly **read-only** — never comment on, transition, edit, or create Jira issues.

---

## 1. `resolve_ticket_ids`

Extract Jira issue keys from `source_branch`, `title`, `description`, and `linked_refs` (deduplicated):

- Pattern: `tracker_config.key_pattern` if configured; otherwise default regex `[A-Z][A-Z0-9]+-\d+` (e.g., `PROJ-123`).

If no Jira keys are found, load `<skill-root>/references/trackers/none.md` and run fallback extraction with `missing_ticket_fallback: true`.

---

## 2. `extract_acceptance_criteria`

For each resolved Jira key:

- **MCP capability:** Read Jira issue `<KEY>` (summary, description, acceptance criteria custom fields, subtasks, and comments) via an installed Atlassian/Jira MCP server.
- **CLI fallback (`jira`):**
  ```bash
  jira issue view "<KEY>" --comments 20 --raw
  ```

Extract concrete expectations into the standard AC Table:

```markdown
| AC ID | Area/Surface | Expected Behavior | Source |
| :--- | :--- | :--- | :--- |
| <KEY>-AC1 | <module / screen / endpoint> | <concrete expected behavior> | Jira <KEY> |
```

- Set `ac_source_type: ticket`, `missing_ticket_fallback: false`.
- **Empty Ticket Fallback:** If the Jira issue cannot be read or contains no requirements/AC/comments, fall back to `<skill-root>/references/trackers/none.md` (`missing_ticket_fallback: true`).
