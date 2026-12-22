# Output Format: Local Reports & State (`report`)

Load this file **only** when `output.save_reports: true` or `mode: batch`. All files are written under `<output.report_dir>` (default `.pr-auto-review/`, gitignored).

---

## 1. Per-PR Review File (`<report_dir>/reviews/<repo>-pr-<PR>.md`)

Write Pass 1 and Pass 2 raw results to this file as soon as each pass finishes (so state lives on disk, not only in conversation memory), then fill in the Triage and Summary sections.

### YAML Front-Matter

```yaml
---
repo: <repo>
platform: github | ado
pr: <PR>
source: <source_branch>
target: <target_branch>
tickets: [<ticket_ids>]
reviewed_sha: <7-char>
author: "<author_login_or_displayName>"
merged_before_review: true | false
diff_lines: <n>
diff_capped: true | false
posted: true | false
vote: approve | approve_with_suggestions | withdraw | none
updated: <YYYY-MM-DD>
---
```

### Required 5 Sections (Exact Order)

```markdown
# Review PR <PR> · <source> → <target> · verified @ `<sha7>`

*(Optional 1-line note if `ac_source_type: pr-description`)*

## 1. Acceptance Criteria

| AC ID | Area/Surface | Expected Behavior | Source |
| :--- | :--- | :--- | :--- |

## 2. Triage (P0–P3)

| # | AC | Level | Verified `file:line` | Impact | Suggested Fix | Posted In PR |
| :-: | :--- | :--- | :--- | :--- | :--- | :--- |

### Verification Gate Notes
- <1-3 concise lines documenting verified lines, dropped claims, or `P2 (unverified)` downgrades>

### ⚠️ Cannot Verify From Diff
- <List from Pass 1, or `None`>

## 3. Summary & Vote Decision
- **Blocking (`P0`/`P1`/unverified):** <count>
- **Non-blocking (`P2`/`P3`):** <count>
- **Not verifiable statically:** <1-line summary of runtime/UI gaps>
- **Vote:** `<vote>` (<reason if not voted>) — Code reading only, no runtime evidence.

## 4. Raw Reviewer Notes

### Pass 1 — Spec Reviewer
<Verbatim Pass 1 output>

### Pass 2 — Code Reviewer
<Verbatim Pass 2 output including Strengths and Declined to Judge>
```

---

## 2. Batch State File (`<report_dir>/state.json` — Batch Mode Only)

Initialize to `{}` if missing. Update immediately after Step 5 completes for each PR.

```json
{
  "<platform>:<repo>#<PR>": {
    "sha": "<40-char-head-sha>",
    "reviewed_at": "<ISO-8601-UTC>",
    "report_file": "<report_dir>/reviews/<repo>-pr-<PR>.md",
    "posted": true,
    "vote": "approve | approve_with_suggestions | withdraw | none",
    "summary_id": "<comment_or_thread_id_or_null>",
    "pinpoint_ids": {
      "<triage_row_number>": "<thread_or_comment_id>"
    }
  }
}
```

- When a PR's current `head_sha` equals the recorded `sha`, skip that PR in `batch` mode.
- When `head_sha` differs, run `re_review: true` and update `summary_id` in place (falling back to `find_summary_comment` if `summary_id` is null).

---

## 3. Daily Batch Run Report (`<report_dir>/runs/<YYYY-MM-DD>.md` — Batch Mode Only)

Create the file if absent, or append a new `## Run <HH:MM>` section if it already exists, and output the same text as the final response of the batch run:

```markdown
## Run <HH:MM>

TL;DR: matched <n> · newly reviewed <a> · skipped (unchanged SHA) <b> · re-reviewed <c> · P0 <x> · P1 <y> · votes: approve <p> / suggestions <q> / withdrawn <r> · merged before review <j>

| PR | Repo | Source → Target | Tickets | SHA | State | P0 | P1 | P2 | P3 | Vote | Report |
| :--- | :--- | :--- | :--- | :--- | :--- | :-: | :-: | :-: | :-: | :--- | :--- |

### Follow-Up Items (max 3 rows, or `None`)
| Item | Recommendation | Risk If Ignored |
| :--- | :--- | :--- |
```

Use Follow-Up Items only for actionable operational issues (e.g., PRs skipped from auto-approve due to diff cap or mid-review commit race, merged-before-review PRs with P0/P1 findings, or missing tickets). Write `None` on a single line when there are no follow-up items.
