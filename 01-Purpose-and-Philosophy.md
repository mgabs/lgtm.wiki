# 1. Purpose & Architectural Philosophy

## 1. Purpose & Architectural Philosophy

### Why LGTM Exists
Modern software development has fundamentally shifted with the advent of autonomous AI coding agents (Claude Code, Cursor Composer, Windsurf, Aider, GitHub Copilot). While agents generate code at superhuman speeds, they introduce novel, insidious failure modes that traditional code review tools (like browser PR interfaces or standard `git diff`) fail to capture in real time:

1. **Stealth Test Neutering**: Agents quietly delete assertions, add `@pytest.mark.skip`, or introduce tautological tests (`assert True`) when encountering test failures.
2. **Blast Radius & Architectural Sprawl**: Agents modify 8+ unrelated files, import backend database sinks into UI layers, or add redundant helper functions that already exist elsewhere in the codebase.
3. **Identifier Typo Hallucinations**: Agents invent slightly misspelled variants of existing variables or methods (e.g. `user_token` when the project uses `usertoken`), leading to runtime `AttributeError` / `NameError` bugs.
4. **Cognitive Complexity Spikes**: Agents generate deeply nested conditionals (5+ indent levels) instead of clean, early-exit guard clauses.
5. **Accidental Credential & Secret Leaks**: Agents hardcode fallback API tokens, private keys, or `.env` entries during fast prototyping.

### The Human-in-the-Loop Steering Paradigm
`lgtm` bridges the speed of terminal-native developers and autonomous agents. Instead of waiting for a completed PR to review in a slow browser, `lgtm` runs locally alongside your agent in `tmux` or terminal split:
- **Instant AST feedback**: As the agent saves files on disk, `lgtm` immediately analyzes the diff and surfaces guardrail alerts.
- **Micro-steering via `#ref` Anchors**: Select any line, press `c` to drop a directive, and press `Enter` to inject the reference directly into the agent's active `tmux` pane.
- **Granular Staging**: Stage verified hunks (`s`), fold clean boilerplate (`zc`), discard suspicious changes (`x`), and synthesize conventional commits (`C`) without context-switching.

```
┌───────────────────────────────────────────────────────────────────────────────┐
│                           LGTM SYSTEM ARCHITECTURE                            │
└───────────────────────────────────────────────────────────────────────────────┘
                                       │
            ┌──────────────────────────┴──────────────────────────┐
            ▼                                                     ▼
   [ Interactive TUI ]                                   [ Headless CI / MCP ]
  - Ratatui / Crossterm                                 - `lgtm check` (Gate)
  - 1-Key Motions (j/k, ], [)                           - `lgtm scan` (Audit MD)
  - Hunk Staging & Visual Mode                          - `lgtm serve --mcp` (Stdio)
  - Interactive Commit Forge                            - SARIF 2.1.0 Export
            │                                                     │
            └──────────────────────────┬──────────────────────────┘
                                       │
                                       ▼
                     [ Deterministic Guardrail Engine ]
                    ├── Shannon Entropy (Secrets: H >= 4.3)
                    ├── OWASP Security Sniffer (SQLi, RCE, SSRF)
                    ├── Cognitive Complexity Calculator (>= +5 spike)
                    ├── Symbol Table Levenshtein Matcher (Typo guard)
                    ├── YAGNI Dead Function Tracker (0 usages)
                    ├── Public API Drift Detector (pub signatures)
                    └── Test Neutering & Inverted Test Verifier
```

---

---
[[Back to Table of Contents|Home]]
