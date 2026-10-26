# 13. Diagnostics, Workload Benchmarking & Performance Debugging

`lgtm` includes an opt-in structured JSONL diagnostics and timing recorder engineered to isolate latency bottlenecks in UI rendering, filesystem watching, background scanning, and remote PR provider operations.

## Enabling Timing Diagnostics

Launch the binary with `--debug`:

```bash
# Debug active PR review (writes /tmp/lgtm-debug.jsonl by default)
lgtm --debug pr 42

# Specify a custom log path
lgtm --debug --debug-log /tmp/lgtm-review.jsonl pr 42
```

> **Note**: Setting `LGTM_DEBUG_LOG` alone has no effect unless `--debug` is explicitly supplied. Always use a log path outside the repository or inside `.lgtm/` to avoid treating diagnostic writes as workspace modifications. Arguments, command output, comment text, source code, and credentials are never logged.

## Diagnostic Records & Structure

Each operation records matched `start` and `end` JSONL records keyed by `pid` and numeric `id`. End records report `elapsed_ms`, `outcome`, and operational `counts`:
- A `start` record without a corresponding `end` indicates an operation still blocked on I/O or background workers.
- **UI diagnostics**: `ui.draw` (including terminal output), `ui.render`, `ui.input`, `ui.background_events`, `ui.callback`, and `ui.callback_wait` (wait time between job completion and UI callback dispatch; `counts.applied=0` means the callback was dropped).
- **Review operations**: `ui.pr_apply`, `review.local_snapshot`, `review.reanchor`, `review.outcomes`, `review.pr_directives`, and `review.load_marks`.
- **Local refreshes**: `ui.local_request` (`counts.coalesced`), `ui.local_discard` (superseded completions), and `ui.local_apply`.

## Terminal Event Loop Budgets

The main event loop draws at startup, upon input, after resize/focus changes, on applicable file watcher notifications, and on background worker completions:
- Idle check frequency: checks for background completions at most every 16 ms without redrawing.
- Processing limits per iteration: up to 32 terminal events, 32 watcher messages, and 8 callbacks, with a dedicated 4 ms budget per batch.
- Input processing remains strictly on the UI thread so external terminal editors (`$EDITOR`) retain full keyboard control.
- If the filesystem watcher fails to initialize, external repository status polls once per second; use `:reload` to manually refresh.

## Render & Viewport Caches

Diff rendering maintains granular incremental caches:
- Visible rows preparation: `ui.rows_prepare`, `ui.layout_prepare`, `ui.annotations_prepare`, `ui.words_prepare`.
- Viewport styling: `ui.diff_viewport`, `ui.drawer_viewport`.
- Navigation reuses selected file layouts and folded-row mappings.
- Token/word-level diffs are prepared only for visible line pairs and preserved across navigation, folding, annotations, and window resizes.

## Diagnostic Span Dictionary

| Span | Description |
|---|---|
| `pr.anonymous_read` | Public GitHub HTTPS fallback attempt (logs timing without repo URLs) |
| `pr.diff`, `git.fetch_*`, `pr.build_diff` | Fetching and building PR diffs, including fallbacks |
| `review.scan` / `review.reload` | Guard scanning and explicit diff reloads |
| `comments.add_comment` / `comments.save_comments` | Directive creation, replies, and resolution saves |
| `pr.post_batch`, `pr.head_sha`, `pr.post_inline` | Remote posting, persistence, and intentional request spacing |
| `pr.threads`, `pr.thread`, `pr.reply`, `pr.resolve` | Reading and updating remote discussions |
| `command.curl`, `command.gh`, `command.az` | Underlying provider commands (records safe category, exit code, and HTTP status; no raw output) |

## Workload Benchmarks & Performance Suites

### 1. Offline UI Workload Benchmark
Compares rendering and event loop latency across 100 lines, 10,000 lines, 1,000 comments, and 2,000 files:
```bash
cargo test --bin lgtm ui_workload_benchmark -- --ignored --nocapture

# Record instrumented spans
LGTM_UI_PERF_LOG=/tmp/lgtm-ui-performance.jsonl \
cargo test --bin lgtm ui_workload_benchmark -- --ignored --nocapture
```

### 2. Offline Forge Request-Budget Tests
Verifies request budgets across forge instances without wall-clock flakiness:
```bash
# Azure DevOps offline request budgets
cargo test -p lgtm-core forge::azure::performance_tests -- --nocapture

# GitHub offline request budgets (merge-ref fetch, cached fallbacks)
cargo test -p lgtm-core forge::github::performance_tests -- --nocapture
```

### 3. Live Forge Benchmarks (Opt-In)
Measure live network and checkout performance against real pull requests:
```bash
# Live Azure PR benchmark
LGTM_PERF_REPO=/path/to/azure-checkout LGTM_PERF_PR=19673 LGTM_PERF_RUNS=10 \
cargo test -p lgtm-core live_azure_pr_load_benchmark -- --ignored --nocapture

# Live GitHub PR benchmark
LGTM_PERF_REPO=/path/to/github-checkout LGTM_PERF_PR=19 LGTM_PERF_RUNS=10 \
cargo test -p lgtm-core live_github_pr_load_benchmark -- --ignored --nocapture
```

### 4. Offline PR Completion Fixture Benchmark
Measures background preparation and UI completion on a fixture with 1,000 directives and 2,000 lines:
```bash
cargo test --bin lgtm pr_completion_workload_benchmark -- --ignored --nocapture

# Optional phase diagnostics
LGTM_PR_PERF_LOG=/tmp/lgtm-pr-completion.jsonl \
cargo test --bin lgtm pr_completion_workload_benchmark -- --ignored --nocapture
```

---

[Back to Table of Contents](Home)
