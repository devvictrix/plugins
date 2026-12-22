# Tracker Adapter: Linear (`linear`)

Load this file **only** when `tracker: linear`. Strictly **read-only** — never comment on, change status of, or create Linear issues.

---

## 1. `resolve_ticket_ids`

Extract Linear issue identifiers from `source_branch`, `title`, `description`, and `linked_refs` (deduplicated):

- Pattern: `tracker_config.key_pattern` if configured; otherwise default regex `[A-Z]{2,10}-\d+` (e.g., `ENG-456`).

If no Linear identifiers are found, load `<skill-root>/references/trackers/none.md` and run fallback extraction with `missing_ticket_fallback: true`.

---

## 2. `extract_acceptance_criteria`

For each resolved Linear identifier:

- **MCP capability:** Read Linear issue `<KEY>` (title, description, sub-issues/checklists, and comments) via an installed Linear MCP server.
- **CLI fallback (`linear`):**
  ```bash
  linear issue view "<KEY>"
  ```

Extract concrete expectations into the standard AC Table:

```markdown
| AC ID | Area/Surface | Expected Behavior | Source |
| :--- | :--- | :--- | :--- |
| <KEY>-AC1 | <module / screen / endpoint> | <concrete expected behavior> | Linear <KEY> |
```

- Set `ac_source_type: ticket`, `missing_ticket_fallback: false`.
- **Empty Ticket Fallback:** If the Linear issue cannot be read or contains no requirements/AC/comments, fall back to `<skill-root>/references/trackers/none.md` (`missing_ticket_fallback: true`).
