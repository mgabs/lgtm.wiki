# 7. Headless CI & Security Gates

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

### Suppression, Thresholds & Baselines

Config (`.lgtm.toml`) is applied by `check`, `ci`, `scan`, `risk` and the TUI through one pipeline in `lgtm-core::findings`: suppress (inline + `[ignore]`), then `[severity]` overrides. Suppression forms:

- `lgtm:ignore` (and variants) hides every rule on that line.
- `lgtm:ignore(sec/tls-bypass, dead/*)` hides only the listed rules.
- `[ignore] paths` and `[ignore.rules]` globs (`*` within a segment, `**` across) hide by file.
- `[severity] "rule-or-prefix/*" = critical|high|warning|info|off`: exact IDs beat prefixes, `info` maps to `warning`, `off` drops the finding.
- `thresholds.complexity_increase` hides complexity spikes below that many points (guards report from 8).

Suppressed counts go to stderr; `check`/`ci --show-suppressed` lists them. `ci` ignores the user config file; `--no-user-config` or `LGTM_NO_USER_CONFIG=1` ignores it elsewhere.

Baselines: `lgtm baseline update [--prune]` runs a full scan and records `{rule_id, file, fingerprint}` entries, sorted, in `[baseline] file` (default `.lgtm-baseline.json`). `check`, `ci`, `scan`, `risk` and the TUI then treat matching findings as existing: they are counted on stderr and never affect the exit code. `scan` also reports stale entries (no matching finding); `--prune` removes them. Critical findings are never baselined unless `[baseline] allow_critical = true`. Fingerprints ignore line numbers, so moving code keeps its baseline entry; Editing the flagged line makes it new again.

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

### CI Pipeline Recipes

Gate a pull request on the committed range (needs full history: `fetch-depth: 0`). Exit codes: 0 pass, 1 blocking findings, 2 tool error.

#### GitHub Action (Composite Action)
Verified install, SARIF upload, and job summary:

```yaml
permissions: { contents: read, security-events: write }
steps:
  - uses: actions/checkout@v4
    with: { fetch-depth: 0 }
  - uses: mgabs/lgtm@v1.0.0
    with: { version: "1.0.0" }
```

Inputs: `version` (required), `base`, `strict`, `upload-sarif`. Outputs: `exit-code`, `new-findings`.

#### Standalone GitHub Actions Workflow Example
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

#### GitLab CI
```bash
lgtm ci --rev "origin/${TARGET_BRANCH}...HEAD" -f markdown
```

#### Azure Pipelines
Findings appear as `##vso[task.logissue]` annotations (auto-selected when `TF_BUILD` is set or with `-f azure`):

```yaml
steps:
  - checkout: self
    fetchDepth: 0
  - script: |
      lgtm ci --rev "origin/$(System.PullRequest.TargetBranch)...HEAD" -f azure
    displayName: lgtm
```

### Git Pre-commit Hook Integration

Manage `.git/hooks/pre-commit` to gate commits locally on the working tree:

```bash
# Manage pre-commit hook automatically:
lgtm hook install     # writes .git/hooks/pre-commit and chmod +x
lgtm hook status      # verifies hook presence and active state
lgtm hook uninstall   # cleanly removes hook
```

---
[Back to Table of Contents](Home)
