# Plugins

A collection of modular, agent-agnostic **plugins** (skills and rules) designed to work across **Antigravity**, **Claude Code**, **Gemini CLI**, and **Codex**. Each subdirectory under `plugins/` is an independent plugin bundle that can be installed individually or together.

---

## Available Plugins

| Plugin | Type | Description | Docs |
| :--- | :--- | :--- | :--- |
| **`pr-auto-review`** | Skill | Automated, read-only PR review for GitHub & Azure DevOps using a `obra/superpowers`-style two-pass review, `P0–P3` triage + Verification Gate, 5 pluggable issue trackers, and Progressive Disclosure (`batch` Scheduler + `single-pr` CI/CD). | [README](plugins/pr-auto-review/README.md) |
| **`reply-style`** | Rule | Always-on Thai communication & response formatting rules (BLUF, Minto, 1-3-1, SBAR, Standup, Fact sheet) with screen & API impact framing. | [README](plugins/reply-style/README.md) |

---

## Repository Layout

```text
plugins/
├── README.md
├── LICENSE
├── .gitignore
└── plugins/
    ├── pr-auto-review/
    │   ├── plugin.json
    │   ├── README.md
    │   └── skills/
    │       └── pr-auto-review/
    │           ├── SKILL.md
    │           ├── config.example.yaml
    │           └── references/
    └── reply-style/
        ├── plugin.json
        ├── README.md
        └── rules/
            └── AGENTS.md
```

---

## Quick Install

Clone the repository:

```bash
git clone https://github.com/devvictrix/plugins.git
```

Install any plugin individually:

- **Antigravity:** Copy `plugins/<plugin-name>/` into `~/.gemini/config/plugins/<plugin-name>/`.
- **Claude Code / Gemini CLI / Codex:**
  - Skills: copy `plugins/<plugin-name>/skills/<skill-name>/` into `~/.claude/skills/` or `~/.agents/skills/`.
  - Rules: copy `plugins/<plugin-name>/rules/AGENTS.md` into your rules directory (e.g., `~/.claude/rules/<plugin-name>.md`).

---

## Credits & License

- **License:** [MIT License](LICENSE)
- **Attribution:** The two-pass review methodology inside `plugins/pr-auto-review` is adapted from [`obra/superpowers`](https://github.com/obra/superpowers) by Jesse Vincent (MIT License).
