# 6. Model Context Protocol (MCP) Server

## 6. Model Context Protocol (MCP) Server

`lgtm` provides a native JSON-RPC Model Context Protocol (MCP) server over standard I/O (`stdio`). This allows AI agents (Claude Code, Cursor, Windsurf, Aider) to query diffs, run security audits, and read review directives programmatically.

### Starting the Server
```bash
lgtm serve --mcp
# or shorthand
lgtm mcp
```

### Configuration with Claude Code / Cursor / Windsurf / Aider

#### Claude Code (`~/.claude/claude_desktop_config.json` or project `.mcp.json`)
```json
{
  "mcpServers": {
    "lgtm": {
      "command": "lgtm",
      "args": ["mcp", "--repo", "."]
    }
  }
}
```

#### Cursor (`.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "lgtm": {
      "command": "lgtm",
      "args": ["serve", "--mcp"]
    }
  }
}
```

#### Windsurf (`~/.codeium/windsurf/mcp_config.json`)
```json
{
  "mcpServers": {
    "lgtm": {
      "command": "lgtm",
      "args": ["mcp"]
    }
  }
}
```

#### Aider (`.aider.conf.yml` or CLI)
```yaml
# In .aider.conf.yml:
lint-cmd: "lgtm check --strict"
test-cmd: "cargo test"
```
Or start Aider in one tmux/zellij/wezterm pane and `lgtm` in the other for real-time steering via `Enter` or chords (`ca`, `cs`, `cr`, `cp`, `cw`).

### Available MCP Tools

| MCP Tool | Description | Parameters |
|---|---|---|
| `lgtm_diff` | Get structured diff snapshot with file-by-file stats | `rev_spec` (optional string, e.g. `main..feat`) |
| `lgtm_security_scan` | Run static analysis guardrails for OWASP leaks, complexity spikes, and test neutering | `strict` (boolean, flag only Critical/High) |
| `lgtm_list_directives` | Read all human review directives from `.lgtm/comments.jsonl` | *(None)* |
| `lgtm_add_directive` | Anchor a review directive to a specific file and line | `file` (string), `line` (integer), `content` (string) |
| `lgtm_directive_status` | Directives with 1-based `id`, outcome, claim and verdict | *(None)* |
| `lgtm_review_state` | Reviewed hunk count and directive counts | *(None)* |
| `lgtm_scan_changes` | Findings new since the previous call | *(None)* |
| `lgtm_resolve_directive` | Record a claim only; never resolves | `id` (integer), `note` (string) |

**Claims:** an agent calls `lgtm_resolve_directive` to say it handled a directive. lgtm only stores the claim and checks it against the diff (shown as a verdict such as `claimed but not changed` in the directive list). Only the human resolves. MCP writes are limited to directives and claims; it never stages, commits, posts or edits code. `lgtm_scan_changes` keeps its seen fingerprints in `.lgtm/last_scan.json`.

### MCP Live Resources & Subscriptions
Agents can discover and subscribe to real-time review resources via standard MCP protocol (`resources/list`, `resources/read`, `resources/subscribe`, `resources/unsubscribe`). A background filesystem watcher automatically emits `notifications/resources/updated` whenever repository files or directives change, debouncing events and serializing messages safely under a locked stdout:

| Resource URI | MIME Type | Description |
|---|---|---|
| `lgtm://directives` | `application/json` | Active and claimed human review directives with line anchors and verdicts |
| `lgtm://diff` | `text/plain` | Current repository git diff snapshot |
| `lgtm://findings` | `application/json` | Security alerts, complexity spikes, and test fraud detections across working tree |
| `lgtm://review-state` | `application/json` | Reviewed hunk counts, progress percentage, and review marks |

---

---
[[Back to Table of Contents|Home]]
