# 11. Additional Guardrails & Quality Tooling

## 11. Additional Guardrails

Beyond section 4, these guards run on every diff / scan:

- **Architecture (`guard/arch.rs`)**: stray/sensitive file leaks (Critical), layer boundary violations (High), `pub` scope inflation (Warn), blast radius across many files.
- **Dependencies (`guard/deps.rs`)**: unpinned/wildcard deps (High) and suspicious/typosquatted packages (Critical) in `Cargo.toml`, `package.json`, `pyproject.toml`, `requirements.txt`, `go.mod`.
- **Duplicate helpers (`guard/duplicate.rs`)**: names like `format_date_2` suggesting an existing utility was reimplemented (Warn).

### Suppressing alerts
Add any of `lgtm:ignore`, `lgtm-ignore`, `nolint:lgtm`, `lgtm[ignore]`, `lgtm_ignore` on a line. Code inside `#[cfg(test)]` is auto-ignored during `lgtm scan`.

---

## 12. Quality Tooling (`make` targets)

| Target | Purpose |
|---|---|
| `make build` / `release` | Debug / LTO release binary |
| `make test` | Unit + integration tests |
| `make bdd-report` | Automated BDD scenario catalog report (`./scripts/bdd-report.sh`) |
| `make lint` / `fmt` / `check-fmt` | Clippy (`-D warnings`) / rustfmt |
| `make check` | `check-fmt` + `lint` + boundary check + `test` |
| `make ci` | `check` + SARIF export |
| `make tap` | `scripts/update-tap.sh` — update Homebrew formula |

### Behavior scenarios and coverage

Public API acceptance scenarios live in `crates/lgtm-core/tests/bdd.rs`; scenarios
that launch the application live in `tests/bdd.rs`. Both use ordinary Rust tests
with Given/When/Then comments. Run them with:

```sh
cargo test --workspace --test bdd
```

Private UI and provider behavior tests stay beside their modules and run with
`cargo test --workspace`. The [scenario catalog](bdd-scenarios.md) maps both types
and distinguishes offline fixtures from terminal and live-provider verification.
The [Q0–Q6 roadmap](superpowers/roadmap.md#q--bdd-acceptance-gaps-added-2026-10-23)
tracks the acceptance milestones (all complete).

Run the automated BDD catalog coverage report:

```sh
make bdd-report
# or ./scripts/bdd-report.sh
```

It maps all 41 agreed criteria to executable tests and evaluates pass/fail status,
automation coverage, verified coverage, and pass rate.

---

---
[[Back to Table of Contents|Home]]
