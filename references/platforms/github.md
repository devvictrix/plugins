# Platform Adapter: GitHub (`github`)

Load this file **only** when `platform: github`. Implements the 8-operation Platform Adapter Contract using `gh` CLI (preferred when available) or capability-based GitHub MCP tools.

## Tool Selection (`platform_config.github.tool`)

- `auto` (default): Prefer `gh` CLI when authenticated (`gh auth status`); fall back to an installed GitHub MCP server (e.g., `github/github-mcp-server`).
- `gh`: Require `gh` CLI only.
- `mcp`: Require GitHub MCP capabilities only.

Repository identifier is `<owner>/<repo>` from `platform_config.github.owner` + repo name (or passed directly as `owner/repo` in `single-pr` mode).

---

## 1. `list_prs` (Batch Mode)

List PRs per `repo × target`, then filter client-side.

- **CLI (`gh`):**
  ```bash
  gh pr list --repo "<owner>/<repo>" --base "<target>" --state all --limit 100 \
    --json number,title,author,isDraft,state,createdAt,updatedAt,closedAt,headRefOid,headRefName,baseRefName
  ```
- **MCP capability:** List pull requests for `<owner>/<repo>` filtered by base branch `<target>` and state `all` (up to 100).
- **Client-side filtering:**
  - Time window: `createdAt` or `updatedAt` (or `closedAt` if merged) within the last `since_hours`.
  - Exclude: `isDraft == true`, `state == "CLOSED"` (closed without merge), and `state == "MERGED"` when `include_completed: false`.
  - Author filter: if `authors` is non-empty, keep only PRs whose `author.login` matches an entry in `authors` (exact match).

---

## 2. `get_pr`

Return normalized PR metadata: `id`, `title`, `description`, `author`, `source_branch`, `target_branch`, `head_sha`, `status` (`active | merged | closed`), `is_draft`, `linked_refs[]`, `current_user_vote`.

- **CLI (`gh`):**
  ```bash
  gh pr view "<pr>" --repo "<owner>/<repo>" \
    --json number,title,body,author,headRefName,baseRefName,headRefOid,state,isDraft,closingIssuesReferences,reviews
  ```
  Identify the authenticated reviewer login via `gh api user --jq .login`, then inspect `reviews[]` (latest non-pending review by that user) to determine `current_user_vote` (`APPROVED` vs none) and `latest_review_id`.
- **MCP capability:** Read pull request metadata + reviews + current authenticated user identity.
- **Status mapping:** `OPEN` → `active`, `MERGED` → `merged`, `CLOSED` → `closed`.
- **`head_sha`:** Full 40-character `headRefOid`.

---

## 3. `get_diff`

Compute total changed lines (`diff_lines = additions + deletions`) and obtain the unified diff for review.

- **Tier 1 / Tier 2 (Local checkout or detached worktree):**
  ```bash
  BASE=$(git -C "<workdir>" merge-base "origin/<target_branch>" "<head_sha>")
  git -C "<workdir>" diff --stat "$BASE" "<head_sha>"
  git -C "<workdir>" diff "$BASE" "<head_sha>"
  ```
  Note for fork PRs in Tier 2: if `<head_sha>` is not fetched by `git fetch origin`, fetch `refs/pull/<pr>/head`:
  ```bash
  git -C "<workspace_dir>/<repo>" fetch origin "pull/<pr>/head"
  ```
- **Tier 3 (API-Only Fallback):**
  ```bash
  gh pr view "<pr>" --repo "<owner>/<repo>" --json additions,deletions,files
  gh pr diff "<pr>" --repo "<owner>/<repo>"
  ```
- **MCP capability:** Read pull request diff and changed-files list.

---

## 4. `read_file_at_sha`

Read any repository file at exact `<head_sha>` without a local clone (used for `review.convention_files` and the Verification Gate in API-only mode).

- **CLI (`gh`):**
  ```bash
  gh api "repos/<owner>/<repo>/contents/<path>?ref=<head_sha>" --jq '.content' | base64 --decode
  ```
  If the endpoint returns 404 for an optional convention file, treat it as absent without failing the run.
- **MCP capability:** Read file contents from `<owner>/<repo>` at `<path>` and commit ref `<head_sha>`.

---

## 5. `find_summary_comment`

Locate the existing auto-review summary comment (enables stateless dedup in `single-pr` mode without `state.json`).

- **CLI (`gh`):**
  ```bash
  gh api "repos/<owner>/<repo>/issues/<pr>/comments?per_page=100" \
    --jq '.[] | {id, user: .user.login, body}'
  ```
- **MCP capability:** List issue/PR comments on `<owner>/<repo>#<pr>`.
- **Matching rule:** Find the comment whose `body` contains the configured marker prefix (default `<!-- pr-auto-review`). Parse `sha:<40-char>` from `<!-- pr-auto-review sha:<40-char> -->` to obtain `last_reviewed_sha` and `existing_id = id`. Extract any previously listed open findings from the comment table when `last_reviewed_sha != head_sha`.

---

## 6. `upsert_summary_comment`

Create a new summary comment or update the existing one **in place** (never post duplicate summary comments).

- **Create (when `existing_id` is null):**
  - CLI: `gh pr comment "<pr>" --repo "<owner>/<repo>" --body-file "<tmp-body.md>"` (or `gh api -X POST repos/<owner>/<repo>/issues/<pr>/comments -F body=@<tmp-body.md>` to capture the returned `id`).
  - MCP capability: Add issue comment to `<owner>/<repo>#<pr>`.
- **Update (when `existing_id` exists):**
  - CLI: `gh api -X PATCH "repos/<owner>/<repo>/issues/comments/<existing_id>" -F body=@"<tmp-body.md>"`
  - MCP capability: Update issue comment `<existing_id>` on `<owner>/<repo>`.
- Note: GitHub issue comments do not have an `Active`/`Closed` status field; ignore the `status` parameter.

---

## 7. `manage_pinpoint_threads`

Only run when `output.parts` includes `pinpoint`.

- **Merged/Closed PR Guard:** If PR `status != active`, **never** open new pinpoint review threads.
- **Creating new pinpoint comments (`P0` / `P1` with `file:line` on `active` PRs):**
  - Submit a single `COMMENT` review containing all new inline `comments[]` (path relative to repo root without leading `/`, `line`, `side: "RIGHT"`, `body`) via:
    ```bash
    gh api -X POST "repos/<owner>/<repo>/pulls/<pr>/reviews" --input "<review-payload.json>"
    ```
    where `review-payload.json` sets `commit_id: "<head_sha>"`, `event: "COMMENT"`, and `comments: [...]`.
  - MCP capability: Create a pull request review with line comments and event `COMMENT`.
- **Re-review (`re_review: true`):**
  - Do not re-post pinpoint comments for findings that still have an open thread.
  - For previously pinpointed findings marked `ADDRESSED`, resolve the review thread via GraphQL `resolveReviewThread` if supported, or reply to the thread with `"Addressed in <sha7>."`.

---

## 8. `submit_vote`

**Mandatory pre-vote guard:** Immediately before submitting any vote, call `get_pr` again and confirm `headRefOid == reviewed_head_sha`. If it changed mid-review, abort voting and update the summary comment footer in place.

| Normalized Decision | GitHub Action |
| :--- | :--- |
| `approve` | `gh pr review "<pr>" --repo "<owner>/<repo>" --approve --body "**[Auto review]** Approved based on code reading at \`<sha7>\` (no runtime evidence)."` |
| `approve_with_suggestions` | `gh pr review "<pr>" --repo "<owner>/<repo>" --approve --body "**[Auto review]** Approved with non-blocking suggestions at \`<sha7>\` (no runtime evidence)."` |
| `withdraw` | Dismiss prior approval: `gh api -X PUT "repos/<owner>/<repo>/pulls/<pr>/reviews/<latest_review_id>/dismissals" -f message="**[Auto review]** Approval withdrawn after regression found at <sha7>."` — if the token lacks dismiss permission (HTTP 403/422), skip dismissal and note `"Unable to auto-dismiss prior approval (insufficient permission)"` in the summary comment footer. |
| `none` | Do not submit an approving or rejecting review. |

- **Forbidden:** Never use `--request-changes` or `event: "REQUEST_CHANGES"`.

---

## Permalink Formats (Consumed by `pr-comment.md`)

- **File:Line:** `https://github.com/<owner>/<repo>/blob/<head_sha>/<path>#L<line>` (link text: `<filename>:<line>`)
- **Review Comment / Pinpoint:** Use the `html_url` returned when creating the inline review comment (`https://github.com/<owner>/<repo>/pull/<pr>#discussion_r<comment_id>`).
