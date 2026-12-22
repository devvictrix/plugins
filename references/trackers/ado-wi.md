# Tracker Adapter: Azure Boards Work Items (`ado-wi`)

Load this file **only** when `tracker: ado-wi`. Strictly **read-only** — never post review findings to Work Items, never edit fields, and never create new Work Items.

---

## 1. `resolve_ticket_ids`

Collect linked Work Item IDs in priority order (deduplicated):

1. `linked_refs` (Work Item links) returned by `get_pr()` (`includeWorkItemRefs: true`).
2. Matches in `source_branch`, `title`, and `description` using `tracker_config.key_pattern` (if set) or standard patterns (`AB#<digits>`, `WI-<digits>`, `#<digits>`).

If no Work Item IDs are found, load `<skill-root>/references/trackers/none.md` and run fallback extraction with `missing_ticket_fallback: true`.

---

## 2. `extract_acceptance_criteria`

For each resolved Work Item ID:

- **MCP capability:** Read Work Item details and comments in `<project>` for `<work_item_id>`.
- **CLI (`az`):**
  ```bash
  az boards work-item show --id "<work_item_id>" --org "https://dev.azure.com/<organization>" --output json
  ```

Inspect `System.Title`, `System.Description`, `Microsoft.VSTS.Common.AcceptanceCriteria`, `Microsoft.VSTS.TCM.ReproSteps`, and discussion comments (strip HTML tags cleanly). Extract concrete expectations into the standard AC Table:

```markdown
| AC ID | Area/Surface | Expected Behavior | Source |
| :--- | :--- | :--- | :--- |
| WI-<id>-AC1 | <module / screen / endpoint> | <concrete expected behavior> | Work Item <id> |
```

- Set `ac_source_type: ticket`, `missing_ticket_fallback: false`.
- **Empty Ticket Fallback:** If linked Work Items have no Description, Acceptance Criteria, Repro Steps, or clarifying comments (e.g., dev-created placeholder Tasks), fall back to `<skill-root>/references/trackers/none.md` (`missing_ticket_fallback: true`).
