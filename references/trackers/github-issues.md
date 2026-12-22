# Tracker Adapter: GitHub Issues (`github-issues`)

Load this file **only** when `tracker: github-issues`. Strictly **read-only** — never comment on, label, or close GitHub issues.

---

## 1. `resolve_ticket_ids`

Collect linked GitHub issue numbers in priority order (deduplicated):

1. `closingIssuesReferences` returned by `get_pr()`.
2. PR body and title matches for closing/reference keywords (`Fixes #123`, `Closes #123`, `Resolves #123`, `Refs #123`, or bare `#123` / `owner/repo#123`).
3. If `tracker_config.key_pattern` is non-empty, also scan `source_branch`, `title`, and `description` with that regex.

If no issue IDs are found, load `<skill-root>/references/trackers/none.md` and run fallback extraction with `missing_ticket_fallback: true`.

---

## 2. `extract_acceptance_criteria`

For each resolved issue number:

- **CLI (`gh`):**
  ```bash
  gh issue view "<issue_number>" --repo "<owner>/<repo>" --json number,title,body,comments,labels
  ```
- **MCP capability:** Read GitHub issue details and comments for `<owner>/<repo>#<issue_number>`.

Parse the issue `title`, `body` (especially Acceptance Criteria sections, task checklists `- [ ]`, reproduction steps), and clarifying `comments` into the standard AC Table:

```markdown
| AC ID | Area/Surface | Expected Behavior | Source |
| :--- | :--- | :--- | :--- |
| #<issue_number>-AC1 | <module / screen / endpoint> | <concrete expected behavior> | Issue #<issue_number> |
```

- Set `ac_source_type: ticket`, `missing_ticket_fallback: false`.
- **Empty Ticket Fallback:** If all resolved issues have empty bodies and no substantive comments, fall back to `<skill-root>/references/trackers/none.md` (`missing_ticket_fallback: true`).
