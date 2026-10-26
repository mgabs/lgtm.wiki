# 5. Git Range, Revision & Pull Request Diffing

`lgtm` supports arbitrary Git revision ranges from the CLI, dynamically inside the TUI, and full pull request workflows across GitHub and Azure DevOps.

## CLI Usage
```bash
# Compare two branches
lgtm main..feature-auth

# Compare three-dot merge base
lgtm main...feature-auth

# Review the last 3 commits
lgtm HEAD~3..HEAD

# Review a specific commit hash
lgtm 0c20203

# Review a GitHub or Azure DevOps Pull Request
lgtm pr 42
```

## In-App Revision Switching
Type `:` in diff view to change comparison targets dynamically:
- `:diff main..feature`
- `:diff main` (a branch name): what the current branch changed since it diverged from `main` (same as `main...HEAD`); the diff is audited and the alert count shown. Uncommitted changes are not included.
- `:rev HEAD~2..HEAD`
- `:pr 104`
- `:reload` (or `:e`) to re-scan current target from disk

---

## Pull Request Reviews (GitHub & Azure DevOps)

`lgtm` automatically detects the provider from your repository `origin` remote:
- **GitHub**: detected for `github.com` remotes. Interfaces with Git, REST API, or `gh` CLI.
- **Azure DevOps**: detected for `dev.azure.com`, `ssh.dev.azure.com`, and `*.visualstudio.com`. Uses `az` CLI with `azure-devops` extension and REST authentication tokens.

### Open and Closed PRs

List PRs from the command line:
```bash
lgtm prs                # List open PRs (default)
lgtm prs --state closed # List closed & merged PRs
lgtm prs --state all    # List all PRs
```

Inside the TUI:
- Use `:prs open`, `:prs closed`, or `:prs all` to open the PR picker.
- Press `1` (open), `2` (closed), or `3` (all) inside the picker to toggle states instantly.
- Any PR can be opened directly with `lgtm pr <number>` or `:pr <number>`.

The closed view includes merged and closed GitHub PRs, and completed and abandoned Azure PRs.

**Historical and Stored Patch Handling**:
- **Azure DevOps**: Reads fresh PR metadata first through REST, reusing the cached authentication token with a CLI fallback. It uses recorded source and target commits before probing Git refs, preventing broken attempts on deleted branches. If commits exist locally, no additional fetch is performed.
- **GitHub**: Falls back to the stored PR patch from the API or `gh` CLI, avoiding guessing the current target branch for historical reviews. For public repositories on `github.com`, anonymous HTTPS fallback is supported via `curl` when `gh` is missing or unauthenticated and no token is present. Discussion threads and write operations always require credentials.
- **Diagnostics & Latency**: See [Diagnostics & Performance](13-Diagnostics-and-Performance) for profiling slow PR loads and request budgets.

### Azure DevOps Integration Details

To use Azure DevOps:
```bash
az extension add --name azure-devops
az login # or az devops login
```

| Feature | Support |
|---|---|
| `:prs open/closed/all` | List PRs filtered by state (default: open) |
| `:pr <n>` | Reads metadata via REST with cached auth and CLI fallback |
| `:checks` | Displays branch policy status as pass / fail / pending |
| `:threads` | PR threads via `az devops invoke`; system/deleted comments skipped; `fixed`, `closed`, `wontFix`, `byDesign` count as resolved |
| `:pr post --yes` | Directives on diff lines post as inline threads; rest post to combined general thread; `:thread reply`, `resolve` (`fixed`), `unresolve` (`active`) |
| Review submit | `APPROVE` sets vote `approve`, `REQUEST_CHANGES` sets `wait-for-author`, `COMMENT` posts body as discussion thread |

Speed: `:prs`, `:checks`, and `:threads` run in the background. Azure REST queries reuse one `az account get-access-token` per session (~30m, memory-only, passed to curl via private temporary file). Results are cached for 5 minutes; writes invalidate cache.

### PR Threads and Remote Discussions

- Run `:threads` to fetch remote discussion threads in the background.
- Lines with remote discussion receive gutter markers: `◆` (open thread), `◇` (resolved thread).
- Jump between discussions using `]t` / `[t`.
- Reply directly on marked lines with `r` or `:thread reply <n> <text> --yes`.
- Toggle thread resolution with `R` or `:thread resolve <n> --yes` / `:thread unresolve <n> --yes`.

### Directive Outcomes and Remote Posting

- **Directive Outcomes** (`lgtm_core::outcome`): Each comment stores the hash of its hunk when written. On diff reloads, directives are classified as:
  - `untouched`: same hunk content.
  - `changed`: file still in diff, hunk differs.
  - `gone`: file left the diff.
  - `orphaned`: commented code no longer found in file.
  - Agent claims via MCP (`lgtm_resolve_directive`) are tracked separately; unverified claims show `[claimed but not changed]` in red.
- **Posting Directives**:
  - `:pr post` previews comment count (inline vs general).
  - `:pr post --yes` dispatches comments to the remote forge.
  - Each comment's `remote_id` is recorded immediately so interrupted runs resume without duplication.

### Durable Review State and Comment Re-pinning

- **Hunk & File Review Marks**: Press `M` to mark/unmark the current hunk as reviewed, or `v` to mark the entire file. Marks persist per review target in `.lgtm/reviews/<target>.json` and survive code changes above the hunk.
- **Export & Import**: `lgtm review export [target]` outputs state JSON; `lgtm review import <file>` merges marks and directives.
- **Comment Re-pinning & Orphans**: On reload, comments in `.lgtm/comments.jsonl` re-pin using fuzzy content matching around neighboring lines. If code is deleted, the comment is preserved as `⚠ Orphaned` (viewable in `:c`, manageable via `:directives orphans repin <n>` or `:directives orphans drop`).

---

[Back to Table of Contents](Home)
