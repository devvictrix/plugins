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
    --json number,title,body,author,headRefName,baseRefName,headRefOid,state,isDraft,closingIssuesReferences
  gh api --paginate "repos/<owner>/<repo>/pulls/<pr>/reviews" \
    --jq '.[] | {id, user: .user.login, state, body}'
  ```
  Use the REST `/pulls/<pr>/reviews` response (numeric `id`, **not** GraphQL `PRR_...` node IDs) to inspect `current_user_vote` and `latest_review_id`. Identify the authenticated reviewer via `gh api user --jq .login`; if `gh api user` returns HTTP 403 (common with GitHub Actions `GITHUB_TOKEN` or GitHub App installation tokens), match the bot login or prior `APPROVED` reviews whose `body` starts with `**[Auto review]**`.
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
  For `re_review: true` (incremental diff between `last_reviewed_sha` and `head_sha`), fetch:
  ```bash
  gh api -H "Accept: application/vnd.github.v3.diff" \
    "repos/<owner>/<repo>/compare/<last_reviewed_sha>...<head_sha>"
  ```
  If the compare API returns 404 or a force-push/rebase broke ancestry between `last_reviewed_sha` and `head_sha`, fall back to the full PR diff (`gh pr diff`) and note `"force-push/rebase detected; reviewed full PR diff"`.
- **MCP capability:** Read pull request diff, compare commits, and changed-files list.

---

## 4. `read_file_at_sha`

Read any repository file at exact `<head_sha>` without a local clone (used for `review.convention_files` and the Verification Gate in API-only mode).

- **CLI (`gh`):**
  ```bash
  gh api -H "Accept: application/vnd.github.raw+json" \
    "repos/<owner>/<repo>/contents/<path>?ref=<head_sha>"
  ```
  (Cross-platform without `base64` portability issues and supports files up to 100MB.) If the endpoint returns 404 for an optional convention file, treat it as absent without failing the run.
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
- **Matching rule:** Normalize `marker_prefix` by stripping any trailing `-->` and whitespace from `output.comment_marker` (e.g., `<!-- pr-auto-review -->` → `<!-- pr-auto-review`). Find the comment whose `body` contains `marker_prefix`. Parse `sha:<40-char>` from `<marker_prefix> sha:<40-char> -->` to obtain `last_reviewed_sha` and `existing_id = id`. Extract any previously listed open findings from the comment table when `last_reviewed_sha != head_sha`.

---

## 6. `upsert_summary_comment`

Create a new summary comment or update the existing one **in place** (never post duplicate summary comments).

- **Create (when `existing_id` is null):**
  - CLI (returns numeric `id` for subsequent in-place updates if SHA changes mid-review):
    ```bash
    gh api -X POST "repos/<owner>/<repo>/issues/<pr>/comments" -F body=@"<tmp-body.md>" --jq '.id'
    ```
  - MCP capability: Add issue comment to `<owner>/<repo>#<pr>` and capture returned comment ID.
- **Update (when `existing_id` exists):**
  - CLI: `gh api -X PATCH "repos/<owner>/<repo>/issues/comments/<existing_id>" -F body=@"<tmp-body.md>"`
  - MCP capability: Update issue comment `<existing_id>` on `<owner>/<repo>`.
- Note: GitHub issue comments do not have an `Active`/`Closed` status field; ignore the `status` parameter.

---

## 7. `manage_pinpoint_threads`

Only run when `output.parts` includes `pinpoint`.

- **Merged/Closed PR Guard:** If PR `status != active`, **never** open new pinpoint review threads.
- **Creating new pinpoint comments (`P0` / `P1` with `file:line` on `active` PRs):**
  - Only include findings whose verified `line` lies inside a changed diff hunk on the `RIGHT` side; if a finding targets an unchanged context line outside any diff hunk (or if GitHub returns HTTP 422), keep that finding in the summary table linked via file permalink instead of failing the batch.
  - Submit a single `COMMENT` review containing all valid new inline `comments[]` (path relative to repo root without leading `/`, `line`, `side: "RIGHT"`, `body`) and capture `review_id`:
    ```bash
    REVIEW_ID=$(gh api -X POST "repos/<owner>/<repo>/pulls/<pr>/reviews" --input "<review-payload.json>" --jq '.id')
    gh api "repos/<owner>/<repo>/pulls/<pr>/reviews/${REVIEW_ID}/comments" --jq '.[] | {id, path, line, html_url}'
    ```
    where `review-payload.json` sets `commit_id: "<head_sha>"`, `event: "COMMENT"`, and `comments: [...]`. Use the fetched `html_url` values to link rows in the summary table.
  - MCP capability: Create a pull request review with line comments and event `COMMENT`, then read the created review's comment URLs.
- **Re-review (`re_review: true`):**
  - Discover existing inline `**[Auto review]**` review comments (works statelessly in `single-pr` mode too) via:
    ```bash
    gh api --paginate "repos/<owner>/<repo>/pulls/<pr>/comments" --jq '.[] | select(.body | startswith("**[Auto review]**")) | {id, path, line, html_url, body}'
    ```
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
