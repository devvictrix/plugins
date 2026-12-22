# Triage, Verification Gate & Auto-Approve Policy

Load this file in **Stage B** alongside Pass 1 (`spec-reviewer.md`) and Pass 2 (`code-reviewer.md`). Executed by the orchestrator after both independent passes finish.

---

## 1. Severity Scale (`P0–P3`)

Merge Pass 1 and Pass 2 findings, deduplicate overlapping items (keeping the stricter severity and richer evidence), and classify strictly into **P0–P3** — never substitute other labels (`Critical`, `Important`, `Nit`, etc.) in final outputs:

| Level | Icon | Definition |
| :--- | :---: | :--- |
| **P0** | 🔴 | Data loss or corruption, exploitable security vulnerability, crash/broken build, or system outage. |
| **P1** | 🟠 | Functional bug a user or tester hits on normal/edge-case execution, missed or broken Acceptance Criterion, or broken API/data contract. |
| **P2** | 🟡 | Should fix, does not block merge — maintainability risk, moderate test gap, non-critical edge case, or performance improvement. |
| **P3** | ⚪ | Minor polish — readability, naming, small cleanup, or style alignment. |

Additional tagging rules:
- Sort all final findings strictly `P0 → P1 → P2 → P3`.
- Tag issues that existed before this PR with `(pre-existing)` at the end of the issue description.
- When `ac_source_type: pr-description` (from `references/trackers/none.md`), downgrade findings caused **solely** by ambiguous/underspecified AC detail by 1 level (real bugs, security flaws, or crashes are **not** downgraded).
- If no findings remain, explicitly record `No issues found` along with the list of areas checked.

---

## 2. Verification Gate (Mandatory for Every `P0` and `P1`)

Before finalizing any `P0` or `P1` finding:

1. The orchestrator **must** independently open and read the exact file and line referenced in the finding:
   - Tier 1 / Tier 2: read directly from the checkout or detached worktree.
   - Tier 3 (API-only): call `read_file_at_sha(repo, path, head_sha)`.
2. Confirm the cited symbol, logic, and line number genuinely exist at `head_sha` and support the claim.
3. **If unverifiable** (e.g., line does not match, context disproves the claim, or file could not be read):
   - If disproved → drop the finding and note why in `Verification Gate` notes.
   - If still plausible but unconfirmed → downgrade display severity to **`P2 (unverified)`** and **still treat it as blocking Auto-Approve** (prevents false approvals).

---

## 3. Auto-Approve Decision Matrix

Only evaluate voting when **`post_to_pr: true`** AND **`approve.enabled: true`**. Otherwise `vote_decision = none` (reason: `auto-approve disabled` or `dry-run`).

### Five Mandatory Conditions

All 5 conditions must hold for any approving vote (`approve` or `approve_with_suggestions`):

1. **PR is Active:** `status == "active"` and `is_draft == false` (already-merged/closed PRs never receive a vote).
2. **Head SHA Unchanged:** Immediately before calling `submit_vote` in Step 5, re-fetch `get_pr` and verify `head_sha` still matches the reviewed SHA. If a new commit was pushed mid-review, abort voting and update the summary comment footer in place.
3. **Within Diff Cap:** `diff_capped == false` (`diff_lines <= review.max_diff_lines`).
4. **Zero Blocking Findings:** No finding has a severity listed in `approve.block_levels` (default `[P0, P1]`), **and** zero findings are tagged `P2 (unverified)`.
5. **Both Review Passes Completed:** Both Pass 1 (`spec-reviewer`) and Pass 2 (`code-reviewer`) completed without error.

### Confirmed Edge-Case Policies

- **`⚠️ Cannot verify from diff` (Pass 1):** Does **not** block Auto-Approve. Include every item in the PR summary comment and local report so humans know what still requires runtime/visual/external checks.
- **Missing Ticket Fallback (`missing_ticket_fallback: true`):** Does **not** block Auto-Approve on its own. Display a clear missing-ticket note in the PR summary comment and local report.

### Vote Outcomes

| Condition | `vote_decision` |
| :--- | :--- |
| All 5 conditions met AND 0 findings | `approve` |
| All 5 conditions met AND ≥1 finding (all outside `approve.block_levels`, none `unverified`) | `approve_with_suggestions` |
| Any condition fails (or blocking finding present), and current user has **not** previously approved | `none` |
| Re-review (`re_review: true`) finds a blocking finding (in `approve.block_levels` or `unverified`), current user holds an existing approval on this PR, and `approve.withdraw_on_regression: true` | `withdraw` |

**Hard prohibition:** Never return or submit a negative/blocking vote (`Request Changes`, `WaitingForAuthor`, `Rejected`).
