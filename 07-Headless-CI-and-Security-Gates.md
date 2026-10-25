# 7. Headless CI & Security Gates

## 7. Headless CI & Security Gates

Integrate `lgtm` into pre-commit hooks, Makefiles, and GitHub Actions workflows to prevent broken or insecure agent code from merging:

### 1. `lgtm check` (CI Quality Gate)
Exits with code `1` if Critical or High severity security alerts, complexity spikes, or neutered tests are detected:
```bash
lgtm check --strict
```

### 2. `lgtm gate` (Human-in-the-Loop Agent Gate)
Halts an autonomous agent until a reviewer approves or rejects changes via TUI:
```bash
# Agent runs this before tool execution or committing
lgtm gate --timeout 300 --message "Review generated auth middleware"
```
Exit codes: `0` (Approved), `1` (Rejected or timeout), `2` (Tool error).

### 3. `lgtm scan` & Interactive Codebase Audit Mode
`:audit` and `:scan repo` audit the **whole codebase**, not just the diff; plain `:scan` and `:risk` cover changed files only.

Recursively audits all source files in the repository for security vulnerabilities, architectural violations, and code quality issues:

```bash
# Launch interactive in-app Codebase Audit TUI (shows only issues, no diff view)
lgtm scan repo
lgtm scan --tui
lgtm audit

# Headless terminal summary with scorecard grade (Grade A/B/C/F)
lgtm scan

# Headless Markdown audit report export
lgtm scan --output lgtm-report.md

# Generate SARIF 2.1.0 report for GitHub Security tab
lgtm scan --format sarif --output lgtm-results.sarif
```

Config (`.lgtm.toml`) is applied by `check`, `ci`, `scan`, `risk` and the TUI through one pipeline in `lgtm-core::findings`: suppress (inline + `[ignore]`), then `[severity]` overrides. Suppression forms:

- `lgtm:ignore` (and variants) hides every rule on that line.
- `lgtm:ignore(sec/tls-bypass, dead/*)` hides only the listed rules.
- `[ignore] paths` and `[ignore.rules]` globs (`*` within a segment, `**` across) hide by file.
- `[severity] "rule-or-prefix/*" = critical|high|warning|info|off`: exact IDs beat prefixes, `info` maps to `warning`, `off` drops the finding.
- `thresholds.complexity_increase` hides complexity spikes below that many points (guards report from 8).

Suppressed counts go to stderr; `check`/`ci --show-suppressed` lists them. `ci` ignores the user config file; `--no-user-config` or `LGTM_NO_USER_CONFIG=1` ignores it elsewhere.

Baselines: `lgtm baseline update [--prune]` runs a full scan and records `{rule_id, file, fingerprint}` entries, sorted, in `[baseline] file` (default `.lgtm-baseline.json`). `check`, `ci`, `scan`, `risk` and the TUI then treat matching findings as existing: they are counted on stderr and never affect the exit code. `scan` also reports stale entries (no matching finding); `--prune` removes them. Critical findings are never baselined unless `[baseline] allow_critical = true`. Fingerprints ignore line numbers, so moving code keeps its baseline entry; Editing the flagged line makes it new again.

Remote PR calls: `lgtm_core::github::GithubClient` hides `gh` (Azure DevOps uses `az`, see below); `:checks` shows CI pass/fail/pending in the PR header and `:threads` lists open review threads in the status line and marks their lines in the diff gutter (`◆` open, `◇` resolved). Both run only on demand; missing credentials give a clear message and local features keep working. See the [README diagnostics guide](../README.md#debugging-slow-pr-reviews) for opt-in timing logs.

Posting: `:pr post` previews how many comments would go inline (line is in the diff) or into one combined general comment; `:pr post --yes` sends them, saving each comment's `remote_id` right away so a failed run resumes without duplicates ("N of M posted"). Only unresolved comments made while that PR was open are posted. Not yet: re-anchoring on a changed PR head, orphan skipping, and a `↑ #id` marker in the UI.

Public GitHub listings and stored patches support anonymous HTTPS fallback for a
recognized `github.com` origin when no API token is set and `gh` is unavailable
or needs login. Successful CLI reads are reused. Each fallback sends one GET
without credentials; failures report missing/private resources, access restrictions,
or public rate limits without retrying. Invalid API tokens, Git-fetch auth errors,
network failures, enterprise hosts, and SSH aliases do not activate this fallback.
Discussion threads and writes still require credentials.

PR loading and directive preparation run in the background while the current review stays visible.
Closing drafts, modals, and visual selections allows the prepared review to appear. If its
comments, marks, or turn changed during loading, preparation runs again against the fetched
snapshot without another fetch or scan. The UI merges and saves current directives, preserving
new edits, replies, and posting receipts. Local refresh reconciliation and this final save
still run on the UI thread. Use `:reload` to fetch the current PR again.

Threads: after `:threads`, `:thread reply <n> <text>`, `:thread resolve <n>` and `:thread unresolve <n>` (n = 1-based position in the list) preview what they would do; add `--yes` to send. Nothing is replied to or resolved without it, and a 403 or auth failure is shown as is, never retried.

Directive outcomes (`lgtm_core::outcome`): each comment stores the hash of its hunk when written. On every diff reload, open directives from earlier turns are classified as `untouched` (same hunk), `changed` (file still in the diff, hunk differs), `gone` (file left the diff) or `orphaned` (no baseline, e.g. older comments). The result is saved on the comment. Agent claims are stored apart (`claim`) and never change the outcome or resolve anything; "claimed but not changed" is flagged. In the directive list (`:c`) each open directive shows its verdict (`[changed]`, `[claimed but not changed]` in red, ...) and the title shows the per-turn counts; `:directives recheck` recomputes on demand and prints the counts. Resolving stays a human action: `v`/Space in the list. No outcome filter yet.

Review state (`lgtm_core::review`): in the TUI, `M` marks or unmarks the current hunk and `v` the whole file; marks persist per target (`pr-N`, revision or `working`) and survive edits above the hunk. The file list shows `✓n/m` for partly reviewed files. `lgtm review export [target]` prints the JSON and `lgtm review import <file>` merges it (hunks by hash, comments by file+code+text; local wins on conflicts, which are listed on stderr). Storage: `.lgtm/reviews/<target>.json` holds hunk marks (keyed by a whitespace-normalized hunk content hash) and the review-store comment model with `reanchor`; files with a newer `version` are refused.

Comments and directives still live in `.lgtm/comments.jsonl` (ids stay stable for MCP). On every diff reload they are re-pinned: the commented code plus its neighbours is searched in the same file and the nearest match wins. If it is gone from a file still in the diff, the comment is flagged `orphaned` (`⚠ Orphaned` in `:c`, a count in the header, no inline marker) and never deleted automatically; it recovers if the code returns. `:directives orphans` lists them, `:directives orphans repin <n>` moves orphan n to the cursor line, and `:directives orphans drop` previews deleting them all (`--yes` to confirm). Comments on files outside the current diff, or on deleted lines, are left as they are.

In the TUI, suppressed and baselined findings never appear in the alert list or block anything. The header shows a dim `(+N suppressed, M baselined :hidden)` counter, and `:hidden` lists the first five in the status line.

Every finding carries a kebab-case `rule_id` (e.g. `sec/tls-bypass`) and a `fingerprint` (rule + file + whitespace-normalized line + occurrence index, independent of line number). JSON exposes both; SARIF uses `ruleId` and `partialFingerprints["lgtmFingerprint/v1"]`.

#### Interactive Audit Mode Keybindings
When in Codebase Audit Mode (`ActiveView::AuditReport`):
- `j` / `k` (or `Up` / `Down`): Navigate issues list.
- `1`: Filter to `[🔴 CRIT]` issues only.
- `2`: Filter to `[🟠 HIGH]` and `[🔴 CRIT]` issues.
- `3` / `a`: Show all issues (`Critical`, `High`, `Warn`).
- `Enter`: Inject violation remediation directive directly to agent `tmux` pane / OSC 52 clipboard.
- `e` / `o`: Open violation file and line number directly in configured editor (default: `nvim`).
- `w` / `E`: Export full repository audit report to `lgtm-report.md`.
- `Esc`: Return to diff review mode.
- `:w [path]`: Export report to a custom Markdown path.
- `:diff`: Return to Diff mode.

### GitHub Actions Workflow Example
Create `.github/workflows/lgtm-gate.yml`:

```yaml
name: LGTM Security & Quality Gate

on:
  pull_request:
    branches: [ main ]

jobs:
  security-gate:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Install LGTM
        run: cargo install --git https://github.com/mgabs/lgtm.git

      - name: Run LGTM Pre-Merge Gate
        run: lgtm check --strict

      - name: Generate Security SARIF
        if: always()
        run: lgtm scan --format sarif --output lgtm-results.sarif

      - name: Upload to GitHub Code Scanning
        uses: github/codeql-action/upload-sarif@v3
        if: always()
        with:
          sarif_file: lgtm-results.sarif
```

---

### CI recipes

Gate a pull request on the committed range (needs full history: `fetch-depth: 0`). Exit codes: 0 pass, 1 blocking findings, 2 tool error.

**GitHub Action** (verified install, SARIF upload, job summary):

```yaml
permissions: { contents: read, security-events: write }
steps:
  - uses: actions/checkout@v4
    with: { fetch-depth: 0 }
  - uses: mgabs/lgtm@v1.0.0
    with: { version: "1.0.0" }
```

Inputs: `version` (required), `base`, `strict`, `upload-sarif`. Outputs: `exit-code`, `new-findings`.

**GitLab CI** (any runner: install the release tarball, then run):

```bash
lgtm ci --rev "origin/${TARGET_BRANCH}...HEAD" -f markdown
```

**Azure Pipelines** (needs `fetchDepth: 0`; findings appear as `##vso[task.logissue]` annotations, auto-selected when `TF_BUILD` is set or with `-f azure`):

```yaml
steps:
  - checkout: self
    fetchDepth: 0
  - script: |
      # install the lgtm release tarball, then:
      lgtm ci --rev "origin/$(System.PullRequest.TargetBranch)...HEAD" -f azure
    displayName: lgtm
```

**pre-commit hook** (`.git/hooks/pre-commit`, checks the working tree):

```bash
# Manage pre-commit hook automatically:
lgtm hook install     # writes .git/hooks/pre-commit and chmod +x
lgtm hook status      # verifies hook presence and active state
lgtm hook uninstall   # cleanly removes hook
```

### Azure DevOps pull requests

lgtm picks the provider from the `origin` URL (`dev.azure.com`, `ssh.dev.azure.com`, `*.visualstudio.com` are Azure DevOps; other remotes use the GitHub provider). Azure uses the `az` CLI with the `azure-devops` extension: `az extension add --name azure-devops`, then `az login` (or `az devops login`). The REST path reuses a short-lived token in memory and passes it to curl through a private temporary file.

| Works | Not yet (planned) |
|---|---|
| `:prs open/closed/all`, `lgtm prs --state open/closed/all`: list PRs by state (default open) | |
| `:pr <n>`, `lgtm pr <n>`: reads fresh metadata through REST with cached authentication and CLI fallback; uses recorded commits before probing refs, including completed/abandoned PRs | |
| `:checks`: branch policies as pass / fail / pending | |
| `:threads`: PR threads (via `az devops invoke`; system and deleted comments skipped; `fixed`, `closed`, `wontFix`, `byDesign` count as resolved) | |
| `:pr post --yes`: inline comments become threads on the new-side line, the rest one general thread; `:thread reply`, `resolve` (status `fixed`), `unresolve` (`active`) | |
| Review submit: `APPROVE` sets vote `approve`, `REQUEST_CHANGES` sets `wait-for-author`, `COMMENT` only comments (body posted as a thread) | |

After `:threads`, diff lines with remote discussion get a gutter marker (`◆` open, `◇` resolved) on both GitHub and Azure DevOps. Markers cover threads attached to a new-side line; general threads show only in the status line. Jump between thread lines with `]t`/`[t`, and trigger inline reply or toggle resolution directly on the marked line with `r` or `R`.

Speed: `:prs`, `:checks` and `:threads` run in the background (the status line shows "Loading..."), and Azure reads call the REST API with `curl` using one `az account get-access-token` per session (about 30 minutes, memory only; the token goes to curl through a private temp file, never the command line). Results are cached for 5 minutes and any write (post, reply, resolve, vote) clears the cache. If `curl` or the token fails, lgtm falls back to `az repos` / `az devops invoke` (slower, same result).

Errors name the fix: missing `az`, missing extension, or not logged in. The organization and project come from the git remote (`--detect true`). Unverified against a live Azure DevOps project.

---
[[Back to Table of Contents|Home]]
