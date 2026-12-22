# Output Format: PR Comments (`pr-comment`)

Load this file **only** when `post_to_pr: true`. Every user-facing string follows `output.language` (`en` or `th`) using the Phrase Table below.

---

## 1. Universal Rules

- **Hidden Metadata Marker (Summary Comment Only):** Normalize `marker_prefix` by stripping any trailing `-->` and whitespace from `output.comment_marker` (e.g., default `"<!-- pr-auto-review -->"` → `marker_prefix = "<!-- pr-auto-review"`), and start every summary comment with:
  ```html
  <!-- pr-auto-review sha:<40-char-head-sha> -->
  ```
  (Using `<marker_prefix> sha:<40-char-reviewed_head_sha> -->` ensures both default and custom markers match reliably during `find_summary_comment` in stateless `single-pr` runs without `state.json`.)
- **Identity Prefix:** Begin the visible text of every summary and pinpoint comment with `**[Auto review]**`. Never hardcode personal names in comment text.
- **Strict P0–P3 Levels:** Display exact Triage levels with icons separated by a non-breaking space (`U+00A0`) to prevent wrapping: `🔴 P0`, `🟠 P1`, `🟡 P2`, `⚪ P3` (and `×<count>`).
  - Unverified findings render as `🟡 P2` with `(unverified)` / `(ยังไม่ยืนยัน)` appended to the Issue cell.
  - Pre-existing issues append `(pre-existing)` / `(มีก่อน PR นี้)` to the Issue cell.
- **Do Not Translate:** `[Auto review]`, `P0`–`P3`, filenames, code identifiers, UI field/button labels as shown in the product.
- **Forbidden Content:**
  - Never include local machine paths (e.g., `.pr-auto-review/...` or workspace paths).
  - Never expose internal API vote enum names (e.g., `ApprovedWithSuggestions`).
  - **Azure DevOps safety:** Never write `#<threadId>` (ADO converts `#<digits>` into Work Item links), never use `<details>` tags, and mention `#<workItemId>` at most once per comment.
- **Single Disclaimer Location:** Place the static-review disclaimer (`Code reading only, no runtime evidence` / `ผลจากการอ่านโค้ด ไม่มีหลักฐาน runtime`) on the footer line of the summary comment only (never repeat it inside pinpoint threads).
- **In-Place Updates Only:** On re-review (new SHA), always update the existing summary comment in place via `upsert_summary_comment` — never post a second summary comment.

---

## 2. Summary Comment Template (`summary` — Always Posted)

### When ≥1 Finding Exists

```markdown
<!-- pr-auto-review sha:<40-char-head-sha> -->
**[Auto review]** <header_counts> · <reviewed_commit_label> `<sha7>`<fixed_count_suffix>

| <col_level> | <col_file_line> | <col_issue> |
| :--- | :--- | :--- |
| 🟠 P1 | [<filename>:<line>](<permalink_or_pinpoint_url>) | <1-sentence concrete impact> |

<legend_line>

<optional_missing_ticket_note>
<optional_cannot_verify_section>
<optional_author_notes>

<runtime_disclaimer><vote_status_suffix>
```

- **Header counts (`<header_counts>`):** List only severity levels with count > 0 in `P0 → P3` order. When there are zero `P0` and zero `P1` findings, prepend `no P0/P1` / `ไม่มี P0/P1` before the first level (e.g., `3 findings · no P0/P1 · 🟡 P2 ×2 · ⚪ P3 ×1`).
- **Fixed count suffix (`<fixed_count_suffix>`):** On re-review when `k > 0` prior findings were marked `ADDRESSED`, append ` · <k> fixed since the last review` / ` · แก้แล้ว <k> ข้อจากรอบก่อน`.
- **Table:** Include every Triage finding sorted `P0 → P3`. Keep the Issue cell to 1 concise sentence describing user/data impact (no file paths, no long code snippets). Use `—` in File:Line when a finding has no specific file. Link `filename:line` to the pinpoint thread URL if pinpointed, otherwise to the platform file permalink from `references/platforms/<platform>.md`.
- **Optional callouts (omit any empty section):**
  - **Missing ticket note** (when `missing_ticket_fallback: true`): 1 short italic line noting AC was derived from the PR description because no linked ticket was found.
  - **`⚠️ Cannot verify from diff`** (when Pass 1 reported non-empty items): compact bullet list (at most 5 bullets) of runtime/visual/external items left for human verification.
  - **Author notes:** at most 3 concise actionable bullets (e.g., follow-up questions for PO/QA, migration note).

### When 0 Findings Exist

```markdown
<!-- pr-auto-review sha:<40-char-head-sha> -->
**[Auto review]** <no_issues_found> · <reviewed_commit_label> `<sha7>`<fixed_count_suffix> · <runtime_disclaimer><vote_status_suffix>
```

*(If `missing_ticket_fallback: true` or `⚠️ Cannot verify from diff` has items, add them as concise lines directly below the 1-line summary.)*

### Footer Vote Status Suffix (`<vote_status_suffix>`)

| Vote Outcome | Suffix |
| :--- | :--- |
| Voted `approve` or `approve_with_suggestions` | *(omit — platform timeline shows the approval natively)* |
| `approve.enabled: false` | ` · <no_approve_or_block>` |
| `vote_decision == none` (when `approve.enabled: true`) | ` · <not_voted> (<short reason: P0/P1 found · unverified finding · diff cap exceeded · merged before review · new commit pushed during review>)` |
| `vote_decision == withdraw` | ` · <vote_withdrawn> (<short reason>)` |
| `vote_decision == withdraw` failed (e.g., token lacks dismiss permission) | ` · <withdraw_failed>` |

---

## 3. Pinpoint Thread Template (`pinpoint` — Optional)

Only created when `output.parts` includes `pinpoint`, **only** for verified `P0` and `P1` findings that have a specific `file:line`, and **never** created as `Active` threads on `merged` or `closed` PRs.

```markdown
**[Auto review]** <icon> <P0|P1> · <1-sentence issue matching the summary table>
- **<label_what_you_see>:** <trigger/input -> concrete visible or data failure>
- **<label_why>:** <1-sentence root cause in code; link related files using platform permalinks>
- **<label_suggested_fix>:** <1-sentence concrete remediation>
```

On re-review: resolve/mark `Fixed` any pinpoint thread whose finding is now `ADDRESSED`, leave `NOT ADDRESSED` threads untouched, and create new threads only for newly discovered `P0`/`P1` findings.

---

## 4. Bilingual Phrase Table (`en` | `th`)

| Key | `en` (Default) | `th` |
| :--- | :--- | :--- |
| `<n> findings` | `<n> findings` | `พบ <n> ข้อ` |
| `no P0/P1` | `no P0/P1` | `ไม่มี P0/P1` |
| `<reviewed_commit_label>` | `reviewed commit` | `ตรวจ commit` |
| `<fixed_count_suffix>` | ` · <k> fixed since the last review` | ` · แก้แล้ว <k> ข้อจากรอบก่อน` |
| `<no_issues_found>` | `No issues found` | `ไม่พบปัญหา` |
| `<col_level>` | `Level` | `ระดับ` |
| `<col_file_line>` | `File:Line` | `ไฟล์:บรรทัด` |
| `<col_issue>` | `Issue` | `ปัญหา` |
| Unverified tag | `(unverified)` | `(ยังไม่ยืนยัน)` |
| Pre-existing tag | `(pre-existing)` | `(มีก่อน PR นี้)` |
| `<legend_line>` | `Levels: 🔴 P0 data loss, exploit, or outage · 🟠 P1 user/tester-visible bug or missed AC · 🟡 P2 should fix, does not block merge · ⚪ P3 minor` | `ระดับ: 🔴 P0 ข้อมูลเสีย ช่องโหว่ หรือระบบพัง · 🟠 P1 บั๊กที่ผู้ใช้/tester เจอ หรือ AC ขาด · 🟡 P2 ควรแก้ ไม่บล็อก merge · ⚪ P3 ปลีกย่อย` |
| Missing ticket note | `*Note: No linked ticket found — AC was derived from the PR description.*` | `*หมายเหตุ: ไม่พบ ticket ผูกกับ PR นี้ — ถอด AC จากคำอธิบาย PR แทน*` |
| Cannot verify heading | `**⚠️ Cannot verify from diff (manual/runtime check needed):**` | `**⚠️ พิสูจน์จาก diff อย่างเดียวไม่ได้ (ฝากตรวจตอนรันจริง):**` |
| `<runtime_disclaimer>` | `Code reading only, no runtime evidence` | `ผลจากการอ่านโค้ด ไม่มีหลักฐาน runtime` |
| `<not_voted>` | `Not voted` | `ไม่โหวต` |
| `<vote_withdrawn>` | `Vote withdrawn` | `ถอนโหวตเดิม` |
| `<withdraw_failed>` | `Unable to auto-dismiss prior approval (insufficient permission — please dismiss manually)` | `ไม่สามารถถอนโหวตเดิมอัตโนมัติได้ (สิทธิ์ token ไม่พอ — ฝากถอนเอง)` |
| `<no_approve_or_block>` | `Does not approve or block this PR` | `ไม่ approve และไม่ block PR นี้` |
| `<label_what_you_see>` | `What you see` | `เห็นอะไร` |
| `<label_why>` | `Why` | `ทำไม` |
| `<label_suggested_fix>` | `Suggested fix` | `เสนอ` |
