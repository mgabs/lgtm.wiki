# 8. Ex-Commands Dictionary (`:cmds`)

## 8. Ex-Commands Dictionary (`:cmds`)

Press `:` in diff view to enter Ex-Command Mode with `Tab` / `Shift-Tab` wildmenu auto-completion:

| Command | Aliases | Description |
|---|---|---|
| `:audit` | — | Audit the whole codebase (issues only, no diff) |
| `:scan [repo]` | `:issues` | Scan changed files; `:scan repo` audits the whole codebase |
| `:export [path]` | — | Export audit scorecard report to Markdown (default: `lgtm-report.md`) |
| `:w [path]` | `:write` | In Audit mode: exports report to disk. In Diff mode: saves review directives to `.lgtm/comments.jsonl` |
| `:diff [range]` | `:rev`, `:range` | Return to Diff mode (or load a range, e.g. `:diff main..feat`; a bare branch name means `<branch>...HEAD`, audited on load) |
| `:q` | `:quit` | Quit `lgtm` (`:q!` force quit without saving) |
| `:wq` | `:x`, `:exit` | Save directives and quit |
| `:commit [msg]` | `:ci` | Open Commit Forge modal or commit staged changes with message |
| `:pr <number>` | — | Review an open or closed GitHub/Azure DevOps PR in the background |
| `:prs [open\|closed\|all]` | — | Open PR picker; `1`/`2`/`3` select open/closed/all |
| `:f` | `:files`, `:find` | Open fuzzy file switcher popup |
| `:pane [id]` | `:panes` | Select or set target agent pane ID (`tmux`, `zellij`, `wezterm`, `kitty`) |
| `:sink [name]` | — | View or set active agent steering sink (`tmux`, `zellij`, `wezterm`, `kitty`, `clipboard`, `auto`) |
| `:sp` | `:split`, `:vsp` | Toggle Unified Diff vs Side-by-Side Dual Pane Diff |
| `:tree` | `:drawer`, `:sidebar` | Toggle file tree sidebar |
| `:c` | `:comments`, `:directives`, `:todo` | Open review directives management drawer |
| `:c recheck` / `:c orphans [repin <n> \| drop [--yes]]` | `:directives` | Reclassify outcomes; list, re-pin or drop orphaned comments |
| `:clear` | — | Clear all review directives |
| `:clear-resolved` | — | Purge all resolved directives while preserving active ones |
| `:resolve [all]` | `:res` | Mark directive on current line (or all directives) as resolved |
| `:unresolve [all]` | — | Mark directive on current line (or all directives) as active |
| `:checks` / `:threads` | — | CI status in the header / list PR threads and mark their lines (`]t`/`[t` jump) |
| `:thread reply <n> <text>` / `resolve <n>` / `unresolve <n>` | — | Preview; add `--yes` to send |
| `:r` | `:review`, `:send`, `:push` | Compile directives batch prompt and blast to target agent pane |
| `:risk` | — | Re-scan current diff for security, test fraud, and complexity risks |
| `:reload` | `:e`, `:edit` | Reload diff snapshot from working tree or GitHub PR |
| `:filter <1\|2\|3\|crit\|high\|all>` | `:sev` | Filter audit issues by severity |
| `:inject [all]` | — | Inject violation remediation directive(s) into agent pane |
| `:approve` | `:lgtm` | Approve pending agent breakpoint gate (`.lgtm/gate.json`) |
| `:reject` | — | Reject & revert hunk under cursor and re-prompt agent with reason |
| `:reject-all` | `:reject-gate` | Reject waiting agent breakpoint gate |
| `:prompt` | `:context` | Open agent prompt context modal from gate, prompt log, or commit |
| `:editor [name]` | — | View or configure active editor (`nvim`, `vim`, `vi`, `vscode`, `code`, `cursor`, `helix`) |
| `:hook [install\|uninstall\|status]` | — | Manage Git pre-commit hook directly from the TUI |
| `:y` | `:yank` | Yank current code line to clipboard |
| `:yr` | `:ref` | Yank `#ref file:line` to clipboard |
| `:<number>` | — | Jump directly to line number (e.g. `:42` or `:150`) |

---

---
[[Back to Table of Contents|Home]]
