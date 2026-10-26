# LGTM (Looks Good To Me) — Wiki & Documentation

> **Real-Time Terminal Diff Reviewer, AI Agent Steering Platform & Deterministic Security Guardrail Engine.**  
> *"Because code shouldn't ship until it actually looks good to you."*

Welcome to the official documentation for **lgtm**. Browse the sections below:

---

## Table of Contents

1. **[Purpose & Architectural Philosophy](01-Purpose-and-Philosophy)**
   - Core philosophy: human in the loop, zero trust towards AI hallucinations, instant keyboard speed.

2. **[Installation & Setup](02-Installation-and-Setup)**
   - Homebrew tap, binary downloads, building from source with Cargo.

3. **[Interactive TUI User Guide](03-Interactive-TUI-Guide)**
   - Motions & navigation (`hjkl`), hunk & line staging (`s/u/x/V`), syntax-aware AST folding (`zf/zo`), inline directives (`c`), and commit forge (`C`).

4. **[Deep Static Analysis & Guardrails](04-Deep-Static-Analysis)**
   - Cognitive complexity spikes, hallucination detection, dead function detection (YAGNI), breaking API drift, and OWASP security rules.

5. **[Git Range, Revision & PR Diffing](05-Git-Range-Diffing)**
   - Diffing branch ranges (`lgtm main..feat`), commit histories (`lgtm HEAD~3..HEAD`), in-TUI `:diff <rev>`, GitHub & Azure DevOps PR review workflows, open/closed PR filtering, and remote discussion threads.

6. **[Model Context Protocol (MCP) Server](06-Model-Context-Protocol-MCP)**
   - Autonomous AI agent stdio server (`lgtm serve --mcp` / `lgtm mcp`), resources, and tools.

7. **[Headless CI & Security Gates](07-Headless-CI-and-Security-Gates)**
   - `lgtm check`, `lgtm ci --rev`, GitHub Actions composite action, Azure Pipelines, SARIF export, baselines, and pre-commit hooks.

8. **[Ex-Commands Dictionary (`:cmds`)](08-Ex-Commands-Dictionary)**
   - Full reference of ex-commands (`:diff`, `:audit`, `:export`, `:directives`, `:help`, `:q`).

9. **[Configuration Reference (`.lgtm.toml`)](09-Configuration-Reference)**
   - Workspace configuration schema, severity thresholds, baseline paths, and ignore patterns.

10. **[CLI Command Reference](10-CLI-Command-Reference)**
    - Headless and interactive CLI subcommands (`scan`, `ci`, `review`, `hook`, `init`).

11. **[Guardrails & Quality Tooling](11-Guardrails-and-Tooling)**
    - Security rules catalog and developer `make` targets.

12. **[Architecture, Module Map & Contributing](12-Architecture-and-Contributing)**
    - Internal codebase architecture, crate boundaries, and developer contribution guidelines.

13. **[Diagnostics, Workload Benchmarking & Performance Debugging](13-Diagnostics-and-Performance)**
    - Opt-in JSONL timing logs, UI event loop budgets, offline UI benchmarks, and forge request-budget tests.

---

### Quick Links
- [GitHub Repository](https://github.com/mgabs/lgtm)
- [Releases & Changelog](https://github.com/mgabs/lgtm/releases)
- [Issue Tracker](https://github.com/mgabs/lgtm/issues)
