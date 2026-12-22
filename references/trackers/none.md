# Tracker Adapter: PR Description Fallback (`none`)

Load this file when `tracker: none`, **or** as the automatic fallback whenever another tracker finds no linked ticket or the linked ticket has no usable requirements/AC.

---

## 1. `resolve_ticket_ids`

Returns an empty list `[]`.

---

## 2. `extract_acceptance_criteria`

Derive acceptance criteria directly from the PR title and PR description (`Summary`, `Motivation`, `What Changed`, `Test Plan`, checklists, or bullet points):

1. Build the standard AC Table:
   ```markdown
   | AC ID | Area/Surface | Expected Behavior | Source |
   | :--- | :--- | :--- | :--- |
   | <branch-slug>-AC1 | <module / route / UI area> | <concrete expected behavior> | PR description |
   ```
   where `<branch-slug>` is a short sanitized slug from `source_branch` (e.g. `fix-login-timeout`).
2. Set metadata flags:
   - `ac_source_type: pr-description`
   - `missing_ticket_fallback`: `false` when `tracker: none` was intentionally configured; `true` when invoked as a fallback because a configured ticket tracker (`github-issues`, `ado-wi`, `jira`, `linear`) found no linked ticket or an empty ticket.

---

## Fallback & Severity Policy

- **Read-Only:** Never edit the PR description or create a ticket.
- **Transparency Note:** Include an explicit note in the local report (and in the PR summary comment when `missing_ticket_fallback: true`) stating that AC was derived from the PR description rather than a linked ticket.
- **Ambiguity Downgrade:** Findings caused **solely** by ambiguous or underspecified AC in the PR description (not real code bugs, security issues, or crashes) are downgraded by **1 severity level** (do not auto-escalate to `P1`).
- **Auto-Approve Impact:** Falling back to PR description (`missing_ticket_fallback: true`) does **not** block Auto-Approve on its own; normal code/spec findings and all 5 voting conditions still apply.
