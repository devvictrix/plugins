# PR Auto Review

An agent-agnostic, read-only **Pull Request Auto Review** skill package built on the open [Agent Skills](https://agentskills.io) format (`SKILL.md` + `references/`). Works identically across **Claude Code**, **Gemini (Antigravity / Gemini CLI)**, **Codex**, and other coding agents.

Designed for both:
- **Scheduled Batch Runs (`mode: batch`)** — poll multiple repositories and target branches with `state.json` deduplication.
- **CI/CD Single-PR Runs (`mode: single-pr`)** — review a single PR on open/push using a hidden HTML comment marker (`<!-- pr-auto-review sha:... -->`) with zero external state files required.

---

## Key Features

- **Progressive Disclosure (`references/`):** Only loads the active platform adapter, active issue tracker, and (when PRs exist) review/output templates — keeping token usage low and making it easy to add new platforms without editing `SKILL.md`.
- **Two-Pass Independent Review:** Adapted from [`obra/superpowers`](https://github.com/obra/superpowers) (MIT License):
  - **Pass 1 (`spec-reviewer`):** Checks the diff against Acceptance Criteria (Missing / Extra / Misunderstood) and honestly surfaces `⚠️ Cannot verify from diff` items instead of guessing runtime/UI behavior.
  - **Pass 2 (`code-reviewer`):** Independently checks code quality, error handling, edge cases, security, performance, test adequacy, and production readiness, with explicit `Strengths` and `Declined to Judge` sections.
- **P0–P3 Triage + Verification Gate:** Every `P0`/`P1` finding must be verified directly against the actual file and line (local checkout, temporary detached worktree, or API-only `read_file_at_sha`). Unverified claims downgrade to `P2 (unverified)` and still block auto-approval.
- **Multi-Platform (v1):** GitHub (`github`) and Azure DevOps (`ado`).
- **Pluggable Issue Trackers (v1):** GitHub Issues (`github-issues`), Azure Boards Work Items (`ado-wi`), Jira (`jira`), Linear (`linear`), and PR-description fallback (`none`).
- **Safe by Default:** Read-only on target repositories, static-only by default (`allow_scoped_tests: false`), opt-in auto-approve (`approve.enabled: false`), never casts negative/blocking votes (`Request Changes` / `Rejected`), updates a single summary comment in place on new commits, and supports bilingual PR comments (`en` / `th`).

---

## Architecture & Progressive Disclosure

```text
plugins/pr-auto-review/
├── plugin.json                       # Plugin manifest (Antigravity / Claude Code)
├── README.md
└── skills/
    └── pr-auto-review/
        ├── SKILL.md                  # Lean entrypoint: core rules, config, routing table, 5-step workflow
        ├── config.example.yaml       # Template config (copy to gitignored config.yaml)
        └── references/
            ├── platforms/            # Loaded ONLY for active `platform`
            │   ├── github.md         # gh CLI + capability-based GitHub MCP
            │   └── ado.md            # az CLI + capability-based Azure DevOps MCP
            ├── trackers/             # Loaded ONLY for active `tracker`
            │   ├── github-issues.md
            │   ├── ado-wi.md
            │   ├── jira.md
            │   ├── linear.md
            │   └── none.md           # PR-description fallback
            ├── review/               # Loaded ONLY when >= 1 PR matches
            │   ├── spec-reviewer.md  # Pass 1 (obra/superpowers style)
            │   ├── code-reviewer.md  # Pass 2 (obra/superpowers style)
            │   └── triage-and-voting.md # P0-P3 rubric, Verification Gate, Auto-Approve rules
            └── output/               # Loaded ONLY when enabled
                ├── pr-comment.md     # Summary + pinpoint + hidden SHA marker + en/th phrases
                └── report.md         # Per-PR report, state.json, daily batch summary
```

---

## Prerequisites

Install whichever CLI or MCP server matches your chosen `platform` and `tracker`:

| Integration | CLI Option | MCP Option (Capability-Based) |
| :--- | :--- | :--- |
| **GitHub PRs & Issues** | [`gh`](https://cli.github.com/) (`gh auth login`) | Official `github/github-mcp-server` (or equivalent) |
| **Azure DevOps PRs & Work Items** | [`az`](https://learn.microsoft.com/en-us/cli/azure/devops) (`azure-devops` extension) | `@azure-devops/mcp` (or equivalent) |
| **Jira** | `jira` CLI | Atlassian / Jira MCP server |
| **Linear** | `linear` CLI | Linear MCP server |

---

## Installation

### Option 1 — Install as a Plugin or Agent Skill

Copy `plugins/pr-auto-review/` into your plugins directory, or copy `plugins/pr-auto-review/skills/pr-auto-review/` into your skills directory:

- **Antigravity Plugin:** `~/.gemini/config/plugins/pr-auto-review/`
- **Claude Code Skill:** `~/.claude/skills/pr-auto-review/` (or `<project>/.claude/skills/pr-auto-review/`)
- **Shared Agent Skills:** `~/.agents/skills/pr-auto-review/`

### Option 2 — Standalone Clone

Clone the repository anywhere and point your scheduler or CI runner prompt directly at `<path-to-repo>/plugins/pr-auto-review/skills/pr-auto-review/SKILL.md`.

---

## Configuration

Copy `config.example.yaml` to `config.yaml` (automatically excluded by `.gitignore` so organization and team settings are never committed):

```bash
cp config.example.yaml config.yaml
```

Key settings in `config.yaml`:

| Key | Default | Description |
| :--- | :--- | :--- |
| `mode` | `batch` | `batch` (multi-repo polling) or `single-pr` (single PR event) |
| `platform` | `github` | `github` or `ado` |
| `workspace_dir` | `""` | Optional folder containing local clones (`<workspace_dir>/<repo>`); falls back to API-only if empty or missing |
| `tracker` | `github-issues` | `github-issues`, `ado-wi`, `jira`, `linear`, or `none` |
| `review.max_diff_lines` | `1000` | Above this cap, focus on highest-risk hunks and disable auto-approve |
| `review.allow_scoped_tests` | `false` | Strict static-only by default (recommended for CI) |
| `post_to_pr` | `true` | Set `false` for dry-run (local reports only) |
| `output.language` | `en` | `en` or `th` for PR comments |
| `output.parts` | `[summary]` | `[summary]` or `[summary, pinpoint]` |
| `approve.enabled` | `false` | Opt-in auto-approve when no blocking or unverified findings exist |

---

## Usage Examples

### 1. Scheduled Batch Run (Scheduler / Cron)

Point your scheduled agent task at `SKILL.md` and your local `config.yaml`:

```text
Read and follow <skill-root>/SKILL.md completely using config file <path-to>/config.yaml.
```

### 2. Single-PR Run (CI/CD Invocation)

Pass inline overrides without maintaining a `state.json` file:

```text
Read and follow <skill-root>/SKILL.md completely with overrides:
mode=single-pr platform=github repo=your-org/your-repo pr=42 tracker=github-issues post_to_pr=true output.language=en
```

### 3. Dry-Run Preview (Before Enabling Posting or Auto-Approve)

```text
Read and follow <skill-root>/SKILL.md completely using config.yaml with overrides:
post_to_pr=false
```

---

## Extending to a New Platform or Tracker

Because `SKILL.md` delegates all vendor details to adapter contracts:

- **Add a new PR platform (e.g., GitLab):**
  1. Create `references/platforms/gitlab.md` implementing the 8 operations (`list_prs`, `get_pr`, `get_diff`, `read_file_at_sha`, `find_summary_comment`, `upsert_summary_comment`, `manage_pinpoint_threads`, `submit_vote`) plus permalink formats.
  2. Add `gitlab` to the Stage A routing table and validation list in `SKILL.md` and `config.example.yaml`.
- **Add a new Issue Tracker (e.g., YouTrack):**
  1. Create `references/trackers/youtrack.md` implementing `resolve_ticket_ids` and `extract_acceptance_criteria` returning the standard AC Table.
  2. Add `youtrack` to the Stage A routing table and validation list in `SKILL.md` and `config.example.yaml`.

---

## Credits & License

- **License:** [MIT License](../../LICENSE)
- **Review Methodology Attribution:** The two-pass independent review architecture (`spec-reviewer` + `code-reviewer`), *"The spec is a vision document"*, *"Do not trust the PR description"*, *"Declined to Judge"*, calibration rules, and scoped re-review verdict model are adapted from [**`obra/superpowers`**](https://github.com/obra/superpowers) by Jesse Vincent, released under the MIT License.
