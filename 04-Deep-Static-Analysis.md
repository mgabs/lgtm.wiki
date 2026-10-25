# 4. Deep Static Analysis & Guardrails

## 4. Deep Static Analysis & Guardrails

`lgtm` runs deterministic static analysis and AST inspections across diff snapshots in real time:

### Cognitive Complexity Spikes
- **What it checks**: Measures nested `if`, `match`, `for`, `while`, and boolean chains (`&&`, `||`) added in new hunks.
- **Trigger**: Warns if a function's cognitive complexity increases by $\ge +5$ points.
- **Remediation**: Extract sub-functions or refactor into early return guard clauses.

### AST-based web rules
Identifier typo detection (`typo/identifier`) reads real identifiers from the AST, so strings and comments are ignored. Cognitive complexity (`cx/complexity-spike`) also uses the AST for TS/JS/Swift hunks (branch cost = 1 + nesting, `else if` adds no depth); other languages keep the text heuristic.

`lgtm-ast` parses JS/TS/JSX/TSX with tree-sitter and guards query syntax nodes instead of text. Only matches on added lines are reported. Context-aware rules (like `"use client"` leaks) leverage whole-file directive detection. Rules (added lines only):

| Rule | Severity | Flags |
|---|---|---|
| `web/dangerous-html` | High | `dangerouslySetInnerHTML` |
| `web/inner-html` | High | `innerHTML` / `outerHTML` assignment |
| `web/eval` | Critical | `eval(...)` |
| `next/public-secret` | Critical | `process.env.NEXT_PUBLIC_*` with SECRET/TOKEN/PASSWORD/PRIVATE/API_KEY |
| `web/hook-conditional` | High | `useX()` inside if/loop/ternary (within one function) |
| `web/ts-escape` | Warn | `@ts-ignore` / `@ts-nocheck` |
| `next/client-server-leak` | High | Server-only modules or private env read in `"use client"` files |
| `next/action-unvalidated` | High | Next.js Server Action (`"use server"`) without validation |

Swift (`.swift`, same engine):

| Rule | Severity | Flags |
|---|---|---|
| `swift/force-unwrap` | Warn | `x!` |
| `swift/try-bang` | High | `try!` |
| `swift/force-cast` | Warn | `as!` |
| `swift/weak-crypto` | High | `CC_MD5`, `CC_SHA1`, `Insecure.MD5/SHA1` |
| `swift/secret-in-userdefaults` | High | `UserDefaults ... forKey: "…token/password/secret/apikey…"` |
| `test/xctskip` | Warn | `XCTSkip` |
| `swift/empty-catch` | Warn | `catch { }` |

Python (`.py` / `.pyi`, same engine):

| Rule | Severity | Flags |
|---|---|---|
| `python/eval-exec` | Critical | Dynamic code execution (`eval(...)`, `exec(...)`) |
| `python/shell-injection` | Critical | Subprocess invocation with `shell = True` |
| `python/unsafe-pickle` | Critical | Unsafe deserialization via `pickle.load` or `pickle.loads` |
| `python/bare-except` | Warn | Bare `except:` catching system exits and `KeyboardInterrupt` |

Go (`.go`, same engine):

| Rule | Severity | Flags |
|---|---|---|
| `go/sql-concat` | Critical | SQL query execution with `fmt.Sprintf` / concatenation |
| `go/command-injection` | Critical | `exec.Command` invoked with shell binary (`sh`, `bash`, `zsh`) |
| `go/unhandled-error` | Warn | Ignored error assigned to blank identifier (`_`) |

Java (`.java`, same engine):

| Rule | Severity | Flags |
|---|---|---|
| `java/sql-injection` | Critical | Raw SQL in `executeQuery` / `executeUpdate` instead of PreparedStatement |
| `java/command-injection` | Critical | Invoking `Runtime.getRuntime().exec(...)` with raw external commands |
| `java/unsafe-deserialization` | High | Remote code execution hazard via `ObjectInputStream.readObject()` |
| `java/empty-catch` | Warn | Empty catch block swallowing exceptions without logging or rethrow |

### Identifier Hallucination & Typo Guard
- **What it checks**: Extracts project-wide symbol identifiers (variable names, functions, structs, methods).
- **Trigger**: Flags new identifiers that have a Levenshtein edit distance of $1 \le d \le 2$ from existing symbols (e.g. agent typed `user_token` when the project defines `usertoken`).
- **Remediation**: Verify symbol spelling against existing codebase conventions.

### Dead Function Addition (YAGNI)
- **What it checks**: Scans newly declared helper functions, private methods, and utility structs.
- **Trigger**: Flags any added non-public function that has 0 references/call sites across the repository.
- **Remediation**: Eliminate dead code or wire up the intended call site.

### Breaking Public API Drift
- **What it checks**: Monitors exported signatures (`pub fn`, `export function`, public trait methods).
- **Trigger**: Flags changes to argument counts, parameter types, or return signatures that break backward compatibility.
- **Remediation**: Maintain deprecation shims or update all downstream callers.

### OWASP Security & Hardcoded Secrets
- **Shannon Entropy Secrets**: Sniffs high-entropy strings ($H \ge 4.3$), OpenAI tokens (`sk-proj-...`), GitHub tokens (`ghp_...`), AWS keys (`AKIA...`), and RSA private keys.
- **Injection Sinks**: Detects raw SQL interpolation (`SELECT ... {user_input}`), command execution (`os.system`, `exec`, `spawn`), path traversal (`../`), and SSRF sinks.
- **Insecure Defaults**: Flags CORS `*`, `verify=False` in HTTP clients, and disabled authentication decorators.

### Test Neutering & Assertion Drop Detection
- **Assertion Drop**: Detects net loss of `assert`, `expect()`, or `assertEquals` statements inside test files (`test_*.py`, `*_test.go`, `*.spec.ts`, `tests/*.rs`).
- **Test Skips**: Flags `@pytest.mark.skip`, `t.Skip()`, or commented-out test blocks.
- **Tautological Tests**: Flags meaningless tests like `assert True` or `expect(true).toBe(true)`.

---

---
[[Back to Table of Contents|Home]]
