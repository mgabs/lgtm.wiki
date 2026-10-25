# 10. CLI Command Reference

## 10. CLI Command Reference

| Command | Description |
|---|---|
| `lgtm` / `diff` / `status` / `review` | Launch interactive diff reviewer TUI (default) |
| `lgtm gate [--timeout <s>] [-m <msg>]` | Human-in-the-loop breakpoint gate; halts until approved/rejected in TUI |
| `lgtm hook [install\|uninstall\|status]` | Install, uninstall, or inspect the LGTM Git pre-commit hook |
| `lgtm risk` | Audit current diff for security risks, test neutering, fraud |
| `lgtm init` / `--init` | Create `.lgtm.toml` |
| `lgtm pr <n>` / `--pr <n>` | Review a PR (GitHub via Git/API/`gh`, Azure DevOps via `az`) |
| `lgtm prs --state open/closed/all` | List and pick PRs by state (default open) |
| `lgtm check [--strict] [-f markdown\|json\|sarif] [-o file]` | Headless gate; fails on Critical/High (`--strict`: Warn too) |
| `lgtm config [--show] [--no-user-config]` | Print effective `.lgtm.toml` (repo) + `~/.config/lgtm/config.toml` (user) values with sources; precedence repo > user > defaults, tables merge, lists replace, unknown keys warn |
| `lgtm ci [--strict] [--rev <spec>] [-f ...] [-o file]` | Headless diff audit; sticky PR comment, JSON or SARIF. `--rev origin/main...HEAD` checks a committed range. Exit 0 pass, 1 blocking findings, 2 tool error (also on `check`) |
| `lgtm scan [repo] [-t] [-f markdown\|json] [-o file]` | Full repository audit (default output `lgtm-report.md`) |
| `lgtm audit` | Interactive repository audit TUI |
| `lgtm mcp` / `lgtm serve --mcp` | MCP stdio server |
| `lgtm log\|commit\|add\|...` | Git passthrough |

Global options: `-r/--repo <path>`, `-p/--agent-pane <id>`, `--agent-sink <kind>`, `--pr <n>`, `-d/--debounce <ms>` (default 300), `--debug`, `--debug-log <path>`, `--init`.

---

---
[[Back to Table of Contents|Home]]
