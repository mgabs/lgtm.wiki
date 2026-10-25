# 3. Interactive TUI User Guide

## 3. Interactive TUI User Guide

Launch `lgtm` inside any repository:
```bash
lgtm
```

### Motions & Navigation

| Key | Action | Description |
|---|---|---|
| `j` / `k` or `↓` / `↑` | Line Cursor | Move cursor down / up across diff lines |
| `]` / `[` | **File Navigation** | **Single tap immediately jumps to Next / Previous changed file** |
| `]h` / `[h` | Hunk Navigation | Jump to next / previous diff hunk |
| `]w` / `[w` or `w` / `W` | Alert Jump | Jump to next / previous security / quality guardrail alert |
| `]c` / `[c` | Directive Jump | Jump to next / previous inline review comment |
| `]t` / `[t` | Thread Jump | Jump to next / previous remote PR thread line in the file (after `:threads`) |
| `gg` / `G` | Top / Bottom | Jump to top / bottom of current file diff |
| `Ctrl-d` / `Ctrl-u` | Half-Page | Scroll half-page down / up (15 lines) |
| `Ctrl-f` / `Ctrl-b` | Full-Page | Scroll full page down / up (25 lines) |
| `}` / `{` | Paragraph | Jump to next / previous blank line / section header |
| `/` | Regex Search | Interactive regex search across all diff lines (`n` / `N` to cycle) |
| `*` / `#` | Word Search | Search symbol under cursor forward / backward |
| `zz` / `zt` / `zb` | Viewport | Center cursor / align top / align bottom |
| `f` / `Ctrl-p` | Fuzzy Finder | Open fuzzy file switcher popup to jump to any file |
| `Tab` | Drawer Sidebar | Toggle 35-column changed file list on the left |
| `d` | Split View Toggle | Toggle between Unified Diff and Side-by-Side Dual Pane Diff |
| `o` / `e` | Open in Editor | Open current file and line in configured editor (default: `nvim`, configurable: `:editor <name>` or config `editor = "vscode"`) |
| `?` / `h` | **Help Modal** | Open 7-tab interactive documentation modal |
| `q` | Quit | Exit `lgtm` |

---

### Interactive Hunk & Visual Line Staging

`lgtm` includes a complete staging engine directly connected to your Git index:

- **Stage Hunk (`s`)**: Stages the entire diff hunk under the cursor into the git index.
- **Unstage Hunk (`u`)**: Unstages the hunk under the cursor from the git index.
- **Stage File (`S`)**: Stages all hunks in the current file into the git index.
- **Unstage File (`U`)**: Unstages all hunks in the current file from the git index.
- **Discard Hunk (`x` / `<Space>x`)**: Restores working tree file to index state for current hunk.
- **Discard File (`X`)**: Discards all uncommitted changes in current file (`git restore`).
- **Visual Line Selection Mode (`V`)**:
  1. Press `V` on any diff line to enter Visual Mode.
  2. Move cursor with `j` / `k` to highlight an arbitrary range of lines.
  3. Press `s` to stage only highlighted lines into git.
  4. Press `u` to unstage only highlighted lines.
  5. Press `x` to discard only highlighted lines.
  6. Press `Esc` or `V` to exit visual mode.

---

### Syntax-Aware AST & Hunk Folding

When reviewing large pull requests or AI-generated changes, noise files (lockfiles, generated schema, boilerplate) distract from core logic. Use Vim-style folding with AST block awareness to collapse and isolate diffs:

| Fold Key | Action |
|---|---|
| `za` | Toggle AST block fold (function, class, inner loop/block) or hunk under cursor |
| `zc` | Close (fold) innermost AST block or hunk under cursor |
| `zo` | Open (unfold) AST block or hunk under cursor |
| `zM` / `zm` | Fold **ALL** hunks and blocks across the diff |
| `zR` / `zr` | Unfold **ALL** hunks and blocks across the diff |

Folds use a visible-rows indirection for cursor motion (`j`, `k`, `G`, `gg`, `Ctrl-d`, `Ctrl-u`), ensuring smooth navigation that hops directly over folded ranges without getting stuck. Block folds persist across sessions in the review store (`.lgtm/reviews/<target>.json`).

---

### Inline Directives & AI Agent Steering

`lgtm` enables precise human-in-the-loop steering by attaching anchored directives directly to code lines:

#### 1. Adding Directives
- Press `c` on any line to open the directive input modal.
- Type your feedback (e.g. `Use parameter binding here rather than string concatenation`) and press `Enter`.
- Directives are immediately persisted to `.lgtm/comments.jsonl`.

#### 2. Quick Steering Chords (2-Key Templates)
To minimize typing during fast pairing sessions, use instant directive chords:
- **`ca`**: ⚡ Test Coverage (`Add unit/regression tests covering these branches.`)
- **`cs`**: 🔒 Security (`Ensure inputs are sanitized, parameterized, and auth checks enforced.`)
- **`cr`**: 🧹 Refactor / DRY (`Simplify logic, reduce cognitive nesting, eliminate duplication.`)
- **`cp`**: 🚀 Performance (`Optimize hot-path allocations and database query batching.`)
- **`cw`**: ❓ Rationale / Why (`Explain rationale and verify architectural invariants.`)

#### 3. Injecting Directives to AI Agent Panes
- **`Enter`**: Context-aware agent injection. If the cursor line has an active security/quality alert or human directive, formats and dispatches `#ref <file>:<line> [<rule_id>] <alert> | DIRECTIVE: <text>`. If neither is present, sends the clean `#ref <file>:<line>`.
- **`X` / `:reject`**: 1-key reject & re-prompt. Reverts the current hunk from the working tree and dispatches `REVERTED hunk in <file>:<line>, reason: <directive/alert>` to your agent's pane or clipboard.
- **`Ctrl-s` / `:review`**: Compiles all active directives into a structured batch prompt and blasts it into the active agent pane (`tmux`, `zellij`, `wezterm`, `kitty`) or copies it to clipboard via OSC 52.
- **`p` / `<Space>p`**: Opens pane selector modal for current terminal multiplexer to choose which pane receives steering messages.
- **`<Space>y` / `yr`**: Yanks `#ref <file>:<line>` to system clipboard.
- **`v` / `R`**: Marks a directive as resolved (`✓ RESOLVED`).

#### 4. Human-in-the-Loop Breakpoint Gate (`lgtm gate`)
Agents often run tools in loops, modify multiple files, and produce diffs without pausing for human verification.
- **Agent Hook**: Agents call `lgtm gate [--timeout 300] [--message "Reviewing core auth logic"]` before running destructive tools or committing.
- This creates `.lgtm/gate.json` and halts the agent until a human acts.
- **TUI Indicator**: The header displays a bright `🛑 GATE WAITING (A/:approve)` indicator.
- **Approval (`A` / `:approve` / `:lgtm`)**: Writes `"status": "approved"` to the gate file, allowing the agent to proceed.
- **Rejection (`:reject-all`)**: Writes `"status": "rejected"`, signaling the agent to halt or course-correct.

#### 5. Agent Prompt & Session Correlation (`P` / `:prompt`)
- Press **`P`** (or **`:prompt`** / **`:context`**) to open a dedicated modal displaying the exact instructions the agent was executing.
- Sources checked automatically:
  1. Active `.lgtm/gate.json` prompt message.
  2. Workspace `.lgtm/prompt.txt` session log.
  3. Git repository HEAD commit message.
- Press `Esc`, `q`, or `P` to return to the diff.

#### 6. In-App Test Risk Summary (`T`)
- Press **`T`** to summarize `test/` alerts already present in the current review.
- Test guards identify tautological assertions, constant truth evaluations, and deleted assertions. This key reports those findings; it does not execute tests or mutate source.

---

### Interactive Commit Forge

Once you have staged your verified hunks (`s` / `S`), press **`C`** (or type **`:commit`**) to open the **Commit Forge**:

1. `lgtm` inspects your staged diff and **auto-synthesizes Conventional Commit titles**:
   - `feat(guard): add cognitive complexity analyzer`
   - `fix(git): resolve hunk index offset calculation`
   - `refactor(ui): extract status line paragraph widget`
2. Edit the title or add an optional extended commit body.
3. Press `Enter` to commit directly to git.
4. `lgtm` immediately refreshes the working tree diff snapshot.

---

---
[[Back to Table of Contents|Home]]
