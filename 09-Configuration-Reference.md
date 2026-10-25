# 9. Configuration Reference (`.lgtm.toml`)

## 9. Configuration Reference (`.lgtm.toml`)

Run `lgtm init` (or `lgtm --init`) to create a starter configuration file at `.lgtm.toml`:

```toml
# LGTM Configuration File (.lgtm.toml)
# Documentation: https://github.com/mgabs/lgtm

editor = "nvim"
agent_sink = "tmux"

[thresholds]
complexity_line_delta = 15
complexity_nesting_depth = 4
blast_radius_files = 8

[ignore]
paths = [
    "package-lock.json",
    "Cargo.lock",
    "yarn.lock",
    "**/*.min.js",
    "target/**",
    "dist/**"
]

[severity]
# Override rule severity ("critical", "high", "warn", or "off"), e.g.:
# "arch/blast-radius" = "off"

[baseline]
path = ".lgtm-baseline.json"
```

---
[[Back to Table of Contents|Home]]
