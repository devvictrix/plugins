# Platform Adapter: Azure DevOps (`ado`)

Load this file **only** when `platform: ado`. Implements the 8-operation Platform Adapter Contract using capability-based Azure DevOps MCP tools (preferred when available) or `az` CLI (`azure-devops` extension).

## Tool Selection (`platform_config.ado.tool`)

- `auto` (default): Prefer an installed Azure DevOps MCP server (e.g., `@azure-devops/mcp`) when available; fall back to `az repos pr` / `az devops invoke` CLI.
- `mcp`: Require Azure DevOps MCP capabilities only.
- `az`: Require `az` CLI only.

Organization URL: `https://dev.azure.com/<organization>` · Project: `<project>` · Repository: `<repo>` (URL-encode spaces in `<project>` as `%20` in web permalinks).

---

## 1. `list_prs` (Batch Mode)

List PRs per `repo × target`, then filter client-side.

- **MCP capability:** List pull requests for `<project>` / `<repo>` with `targetRefName: refs/heads/<target>`, `status: All`, `top: 100`.
- **CLI (`az`):**
  ```bash
  az repos pr list \
    --org "https://dev.azure.com/<organization>" \
    --project "<project>" \
    --repository "<repo>" \
    --target-branch "<target>" \
    --status all \
    --top 100 \
    --output json
  ```
- **Defensive Pitfall (HTTP 401 on email filter):** Do **not** pass `created_by_user` with an email address to ADO MCP list calls — some Azure DevOps MCP servers return HTTP 401 on that filter. Always list without an author filter and match `createdBy.displayName` client-side against `authors` (exact match).
- **Client-side filtering:**
  - Time window: apply `since_hours` to `closedDate` for `completed` PRs and to `creationDate` for newly seen `active` PRs. **Always retain `active` PRs already tracked in `state.json`** (regardless of `creationDate`) so older open PRs that receive new fix commits are re-reviewed whenever `lastMergeSourceCommit.commitId` changes.
  - Exclude: `status == "abandoned"`, `isDraft == true`, and `status == "completed"` when `include_completed: false`.

---

## 2. `get_pr`

Return normalized PR metadata: `id`, `title`, `description`, `author`, `source_branch`, `target_branch`, `head_sha`, `status` (`active | merged | closed`), `is_draft`, `linked_refs[]`, `current_user_vote`.

- **MCP capability:** Get pull request `<pr>` in `<project>` / `<repo>` with `includeWorkItemRefs: true`.
- **CLI (`az`):**
  ```bash
  az repos pr show --id "<pr>" --org "https://dev.azure.com/<organization>" --output json
  az repos pr work-item list --id "<pr>" --org "https://dev.azure.com/<organization>" --output json
  ```
- **Field mapping:**
  - `head_sha`: Full 40-character `lastMergeSourceCommit.commitId`.
  - `source_branch` / `target_branch`: Strip leading `refs/heads/` from `sourceRefName` / `targetRefName`.
  - `status`: `active` → `active`, `completed` → `merged`, `abandoned` → `closed`.
  - `current_user_vote`: Check `reviewers[]` for the authenticated token owner (`vote == 10` Approved, `vote == 5` ApprovedWithSuggestions, `vote == 0` NoVote).

---

## 3. `get_diff`

Compute total changed lines (`diff_lines`) and inspect changes.

- **Tier 1 / Tier 2 (Local checkout or detached worktree):**
  ```bash
  BASE=$(git -C "<workdir>" merge-base "origin/<target_branch>" "<head_sha>")
  git -C "<workdir>" diff --stat "$BASE" "<head_sha>"
  git -C "<workdir>" diff "$BASE" "<head_sha>"
  ```
- **Tier 3 (API-Only Fallback):**
  - Fetch PR iteration changes via MCP pull-request-changes capability or Azure DevOps REST API (`az devops invoke --area git --resource pullRequestIterationChanges ...`), then read changed file versions at base/head commits via `read_file_at_sha`.
  - For `re_review: true` (incremental diff between `last_reviewed_sha` and `head_sha`), list iterations (`pullRequestIterations`) to locate the iteration ID matching `last_reviewed_sha`, then call `pullRequestIterationChanges` with query parameter `$compareTo=<prior_iteration_id>`. If a force-push/rebase makes `last_reviewed_sha` unreachable or unmapped to an iteration, fall back to the full latest iteration diff and note `"force-push/rebase detected; reviewed full PR diff"`.

---

## 4. `read_file_at_sha`

Read any repository file at exact `<head_sha>` without a local clone (used for `review.convention_files` and the Verification Gate in API-only mode).

- **MCP capability:** Read repository file contents in `<project>` / `<repo>` at `/<path>` and commit version `<head_sha>`.
- **CLI (`az`):**
  ```bash
  az devops invoke \
    --org "https://dev.azure.com/<organization>" \
    --area git --resource items \
    --route-parameters project="<project>" repositoryId="<repo>" \
    --query-parameters path="/<path>" versionDescriptor.version="<head_sha>" versionDescriptor.versionType="commit" includeContent="true" \
    --output json
  ```
  If the file does not exist (404) when loading optional `convention_files`, skip silently.

---

## 5. `find_summary_comment`

Locate the existing auto-review summary thread (enables stateless dedup in `single-pr` mode without `state.json`).

- **MCP capability:** List pull request threads for `<project>` / `<repo>` / `<pr>`.
- **CLI (`az`):**
  ```bash
  az devops invoke \
    --org "https://dev.azure.com/<organization>" \
    --area git --resource pullRequestThreads \
    --route-parameters project="<project>" repositoryId="<repo>" pullRequestId="<pr>" \
    --output json
  ```
- **Matching rule:** Normalize `marker_prefix` by stripping any trailing `-->` and whitespace from `output.comment_marker` (e.g., `<!-- pr-auto-review -->` → `<!-- pr-auto-review`). Find the non-file-anchored thread (`threadContext == null`) whose first comment (`id == 1`, not deleted) contains `marker_prefix`. Parse `sha:<40-char>` from `<marker_prefix> sha:<40-char> -->` to obtain `last_reviewed_sha` and `existing_id = thread.id`.

---

## 6. `upsert_summary_comment`

Create a single non-file-anchored summary thread or update comment `1` of the existing summary thread **in place** (never create a duplicate summary thread).

- **ADO Thread Status Policy (Mandatory):**
  | PR State & Findings | Summary Thread `status` |
  | :--- | :--- |
  | PR is `merged` or `closed` (`include_completed: true`) | `Closed` |
  | PR is `active`, no `P0` / `P1` findings | `Closed` |
  | PR is `active`, has `P0` / `P1`, and `output.parts` does **not** include `pinpoint` | `Active` |
  | PR is `active`, has `P0` / `P1`, and `output.parts` **includes** `pinpoint` | `Closed` (pinpoint threads carry `Active`) |
- **Create (when `existing_id` is null):**
  - MCP capability: Create PR thread with `comments[0].content` and `status` from the table above.
  - CLI (`az`):
    ```bash
    az devops invoke --http-method POST \
      --org "https://dev.azure.com/<organization>" \
      --area git --resource pullRequestThreads \
      --route-parameters project="<project>" repositoryId="<repo>" pullRequestId="<pr>" \
      --in-file "<thread-payload.json>" --output json
    ```
    where `thread-payload.json` contains `{"comments":[{"parentCommentId":0,"content":"<body>","commentType":1}],"status":"<active|closed>"}`.
- **Update (when `existing_id` exists):**
  - MCP capability: Update comment `1` of `existing_id` in place AND update thread `status` to match the table above.
  - CLI (`az`):
    ```bash
    # 1) Update comment 1 in place
    az devops invoke --http-method PATCH \
      --org "https://dev.azure.com/<organization>" \
      --area git --resource pullRequestThreadComments \
      --route-parameters project="<project>" repositoryId="<repo>" pullRequestId="<pr>" threadId="<existing_id>" commentId="1" \
      --in-file "<comment-payload.json>" --output json
    # 2) Update thread status
    az devops invoke --http-method PATCH \
      --org "https://dev.azure.com/<organization>" \
      --area git --resource pullRequestThreads \
      --route-parameters project="<project>" repositoryId="<repo>" pullRequestId="<pr>" threadId="<existing_id>" \
      --in-file "<status-payload.json>" --output json
    ```
    where `comment-payload.json` is `{"content":"<body>"}` and `status-payload.json` is `{"status":"<active|closed>"}`.

---

## 7. `manage_pinpoint_threads`

Only run when `output.parts` includes `pinpoint`.

- **Merged/Closed PR Guard:** If PR `status != active`, **never** create `Active` pinpoint threads (skip pinpoint creation entirely).
- **Creating new pinpoint threads (`P0` / `P1` with `file:line` on `active` PRs):**
  - Create one file-anchored thread per finding with status `Active`:
    - **MCP capability (flat parameters):** `filePath` (leading `/` required, e.g. `/src/module/file.ts`), `rightFileStartLine`, `rightFileEndLine`, `status: "Active"`.
    - **CLI (`az devops invoke` POST `pullRequestThreads` with REST `threadContext`):**
      ```json
      {
        "comments": [{"parentCommentId": 0, "content": "<body>", "commentType": 1}],
        "status": "active",
        "threadContext": {
          "filePath": "/src/module/file.ts",
          "rightFileStart": {"line": 42, "offset": 1},
          "rightFileEnd": {"line": 42, "offset": 200}
        }
      }
      ```
- **Re-review (`re_review: true`):**
  - Previously created pinpoint threads for findings now marked `ADDRESSED` → update thread status to `Fixed` (MCP `update_status: Fixed`, or `az devops invoke --http-method PATCH` on `pullRequestThreads` with `{"status":"fixed"}`).
  - Previously created pinpoint threads for findings still `NOT ADDRESSED` → leave as-is (do not duplicate).
  - Newly discovered `P0` / `P1` findings → create new `Active` pinpoint threads (only when `output.parts` includes `pinpoint` and PR is `active`).

---

## 8. `submit_vote`

**Mandatory pre-vote guard:** Immediately before submitting any vote, call `get_pr` again and confirm `lastMergeSourceCommit.commitId == reviewed_head_sha`. If it changed mid-review, abort voting and update the summary comment footer in place.

| Normalized Decision | ADO Vote Value | `az` CLI Equivalent |
| :--- | :--- | :--- |
| `approve` | `Approved` (`10`) | `az repos pr set-vote --id "<pr>" --vote approve --org "https://dev.azure.com/<organization>"` |
| `approve_with_suggestions` | `ApprovedWithSuggestions` (`5`) | `az repos pr set-vote --id "<pr>" --vote approve-with-suggestions --org "https://dev.azure.com/<organization>"` |
| `withdraw` | `NoVote` (`0`) | `az repos pr set-vote --id "<pr>" --vote reset --org "https://dev.azure.com/<organization>"` |
| `none` | Do not call vote API | — |

- **Forbidden:** Never vote `WaitingForAuthor` (`-5`) or `Rejected` (`-10`).

---

## Permalink Formats & ADO Markdown Quirks (Consumed by `pr-comment.md`)

- **File:Line:**
  `https://dev.azure.com/<organization>/<project-url-encoded>/_git/<repo>?path=/<path>&version=GC<40-char-head-sha>&line=<n>&lineEnd=<n>&lineStartColumn=1&lineEndColumn=200&lineStyle=plain&_a=contents`
  (link text: `<filename>:<line>`)
- **Pinpoint Thread:**
  `https://dev.azure.com/<organization>/<project-url-encoded>/_git/<repo>/pullrequest/<pr>?discussionId=<threadId>`
- **ADO Markdown Quirks:**
  - Never write `#<threadId>` in comments — Azure DevOps auto-converts `#<digits>` into Work Item chips.
  - Limit `#<workItemId>` mentions to at most once per comment to avoid visual chip clutter.
  - Do **not** use HTML `<details>` tags — Azure DevOps PR comments do not render collapsible `<details>` blocks reliably.
  - Do **not** print internal enum strings like `ApprovedWithSuggestions` in user-facing comment text.
