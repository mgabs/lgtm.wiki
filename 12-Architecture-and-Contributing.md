# 12. Architecture, Module Map & Contributing

## 13. Source Module Map

| Path (under `crates/lgtm-core/src/` unless noted) | Role |
|---|---|
| `src/main.rs`, `src/event_loop.rs`, `src/diagnostics.rs` | Entry point, bounded terminal/watcher/callback event loop, and UI workload diagnostics |
| Root `tests/bdd.rs`, `crates/lgtm-core/tests/bdd.rs` | Application-launch and public API acceptance scenarios |
| `crates/lgtm-core/tests/live_provider.rs` | Opt-in live GitHub & Azure DevOps provider verification |
| `scripts/bdd-report.py`, `scripts/bdd-report.sh` | Automated BDD scenario catalog coverage and verification reporting |
| `src/cli.rs`, `src/headless.rs` | CLI definitions; headless runners (`ci`, `risk`, `review`, `init`) |
| `src/app/` | TUI state machine and background coordinators (`refresh`, `view_data`, `rows`, `audit/jobs`, `pr/completion`) |
| `src/ui/` | Ratatui rendering with viewport/layout caches (`diff/cache.rs`, `diff/viewport.rs`) and `modals/` |
| `crates/lgtm-ast/src/lib.rs` | Tree-sitter AST parsing, queries, and block folding (TS/JS, Swift, Python, Go, Java) |
| `model.rs`, `debug.rs` | `DiffSnapshot`, `FileDiff`, `DiffHunk`, `DiffLine`; structured JSONL timing recorder |
| `scan.rs` | Full repo scanner and report generator |
| `git/`, `pr/`, `forge/` | Git diff engine; PR providers (`forge`: GitHub via Git/API/`gh`, Azure DevOps via `az`, `failure.rs`) |
| `guard/` | Static analysis guards behind the `Guard` trait and `registry()` (see sections 4, 11) |
| `config/`, `findings/`, `baseline/` | `.lgtm.toml` loader, suppression/severity pipeline, and baseline partitioning |
| `comment/`, `turn/`, `review/`, `outcome/` | Directives, reviewed-file state, durable hunk/fold marks, and directive outcome tracking |
| `ipc/` | Multiplexer sinks (`tmux`, `zellij`, `wezterm`, `kitty`), OSC 52 clipboard; `AgentSink` trait (`sink.rs`) |
| `diff_source.rs` | `DiffSource` trait: working tree, revision, PR |
| `watcher/` | Debounced filesystem watcher |
| `crates/lgtm-mcp/src/lib.rs` (crate root) | MCP server and live resource watcher notifications |

---

## Contributing & Support

See [CONTRIBUTING.md](../CONTRIBUTING.md).

- **Repository**: [https://github.com/mgabs/lgtm](https://github.com/mgabs/lgtm)
- **Issue Tracker**: [https://github.com/mgabs/lgtm/issues](https://github.com/mgabs/lgtm/issues)
- **Discussions**: [https://github.com/mgabs/lgtm/discussions](https://github.com/mgabs/lgtm/discussions)
- **License**: MIT

---
[[Back to Table of Contents|Home]]
