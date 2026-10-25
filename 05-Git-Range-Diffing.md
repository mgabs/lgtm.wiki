# 5. Git Range & Revision Diffing

## 5. Git Range & Revision Diffing

`lgtm` supports arbitrary Git revision ranges from the CLI and inside the TUI:

### CLI Usage
```bash
# Compare two branches
lgtm main..feature-auth

# Compare three-dot merge base
lgtm main...feature-auth

# Review the last 3 commits
lgtm HEAD~3..HEAD

# Review a specific commit hash
lgtm 0c20203

# Review a GitHub Pull Request
lgtm pr 42
```

### In-App Revision Switching
Type `:` in diff view to change comparison targets dynamically:
- `:diff main..feature`
- `:diff main` (a branch name): what the current branch changed since it diverged from `main` (same as `main...HEAD`); the diff is audited and the alert count shown. Uncommitted changes are not included.
- `:rev HEAD~2..HEAD`
- `:pr 104`
- `:reload` (or `:e`) to re-scan current target from disk

---

---
[[Back to Table of Contents|Home]]
