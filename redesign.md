# RustyTerm Redesign Plan

## Decision: Drop the Terminal Emulator, Focus on the AI Agent

Roughly 50% of the original codebase (~3000 lines) is terminal emulation (alacritty_terminal + portable-pty + PTY rendering + keyboard/mouse event forwarding). tmux already does all of this better. Drop it. Rewrite the project as an **MCP Server for tmux**, focused entirely on the AI Copilot core.

## New Architecture

```
┌─────────────────────────────────────────────────────┐
│  MCP Client (Claude Code / VS Code / Continue ...)  │
│  ┌─────────────────────────────────────────────────┐│
│  │ AI Agent                                        ││
│  └──────────────────┬──────────────────────────────┘│
│                     │ JSON-RPC                       │
└─────────────────────┼───────────────────────────────┘
                      │
┌─────────────────────┼───────────────────────────────┐
│  MCP Server (Rust)  │                               │
│  ┌──────────────────┴──────────────────────────┐   │
│  │ Tools                                       │   │
│  │  tmux_list_panes   — list all pane metadata  │   │
│  │  tmux_capture_pane — read pane content       │   │
│  │  tmux_send_keys    — inject commands (entry  │   │
│  │                      point for security)     │   │
│  ├─────────────────────────────────────────────┤   │
│  │ Security / Audit                           │   │
│  │  allowlist         — command allowlist       │   │
│  │  audit_log         — audit log (SQLite)      │   │
│  │  tmux_allowlist_*  — allowlist mgmt tools    │   │
│  ├─────────────────────────────────────────────┤   │
│  │ Permission UI (external binary: rt-perm)   │   │
│  │  tmux display-popup → fzf selection → FIFO  │   │
│  └─────────────────────────────────────────────┘   │
└─────────────────────┴───────────────────────────────┘
                      │
┌─────────────────────┴───────────────────────────────┐
│  tmux (rendering / PTY / session persistence)       │
│  ┌──────────────────────┐ ┌──────────────────────┐  │
│  │ user terminal pane   │ │ Claude Code / other  │  │
│  └──────────────────────┘ └──────────────────────┘  │
└─────────────────────────────────────────────────────┘
```

## Code Migration

| Original Module | Status | Replacement |
|-----------------|--------|-------------|
| `shell/subprocess.rs` | Remove | tmux native PTY |
| `ui/terminal.rs` | Remove | tmux native rendering |
| `ui/layout.rs` | Remove | tmux native split-pane |
| `ui/visual.rs` | Remove | tmux native copy-mode |
| `event/terminal.rs` | Remove | tmux native key handling |
| `event/mouse.rs` | Remove | tmux native mouse |
| `utils/context.rs` | Remove | RAII cleanup no longer needed |
| `utils/shell2.rs` | Remove | use `tmux capture-pane` instead |
| `ai/session.rs` | Heavy refactor | keep prompt-building logic |
| `ai/prompt.rs` | Keep | possibly simplify to templates |
| `security/allowlist.rs` | Keep & enhance | core module, add adaptive learning |
| `security/analyzer.rs` | Keep | command risk analysis |
| `security/executor.rs` | Keep | verdict pipeline |
| `context/command_log.rs` | Keep | audit log data structures |
| `context/cwd.rs` | Rewrite | `tmux display -p '#{pane_current_path}'` |
| `context/history.rs` | Rewrite | `tmux capture-pane` + parsing |

## MCP Tools Design

### Read-only (no security verdict needed)

```
tmux_list_panes    → tmux list-panes -a -F ...
tmux_capture_pane  → tmux capture-pane -t <target> -p -S -<n>
```

### Execution (security layer entry point)

```
tmux_send_keys
  params: { target, command, execute? }
  flow:   allowlist check → hit → execute directly
                           → miss → pop up rt-perm for user authorization
```

### Security verdict tools (permission-controlled, LLM cannot freely invoke)

```
tmux_allowlist_add       → write to pending queue, requires out-of-band confirmation
tmux_allowlist_remove    → requires user confirmation
tmux_allowlist_list      → read-only
tmux_allowlist_suggest   → AI proposes upgrading a command's trust tier
tmux_audit_log           → query audit log
```

## Adaptive Allowlist

Each command entry tracks more than pattern → verdict. It continuously learns from usage:

```
{
  "pattern": "rm -rf *",
  "times_seen": 47,
  "times_allowed": 47,
  "times_blocked": 0,
  "first_seen": "2025-03-01",
  "last_seen": "2026-05-05",
  "source_context": ["tmp", "build", "cache"],
  "current_tier": "safe"
}
```

### Command Lifecycle

```
first encountered → unknown
                      │
          user denies │  user allows
                      ↓
                   blocked    learning
                                 │
                 user re-allows   │  N consecutive allows + context match
                                 ↓
                                safe → auto-approve
                                 │
              suspicious context (CWD not in history)
                                 ↓
                              learning (downgraded, re-prompt)
```

## Permission Popup (rt-perm)

### Flow

```
MCP Server security layer intercepts an allowlist miss
   │
   │  create FIFO: /tmp/rt-perm-XXXXX
   │  tmux display-popup -E -- rt-perm "rm -rf /tmp/*" > FIFO
   │
   ▼
┌──────────────────────────────────────┐
│  Permission Required                 │
│  ──────────────────                  │
│  Command: rm -rf /tmp/*              │
│  Risk:    recursive_delete           │
│  Source:  Claude Code                │
│                                      │
│  Allow & Remember                    │  ← fzf interactive picker
│  Allow once                          │
│  Deny                                │
└──────────────────────────────────────┘
   │
   │  user selects → writes to FIFO → popup closes
   │
   ▼
MCP Server reads FIFO result
   → "Allow & Remember" → write allowlist + execute
   → "Allow once"       → execute (don't persist)
   → "Deny"             → reject, return to Claude
```

### rt-perm Characteristics

- Minimal ratatui binary, ~50 lines
- FIFO-based result passing — no IPC, no sockets, no file polling
- Zero LLM contact — keyboard input is inside tmux popup's PTY, invisible to AI
- fzf-native UX — every developer already knows the Ctrl+R overlay pattern

## Security Model: Defense in Depth

### Layer 1: Tool Design Isolation

`tmux_allowlist_add` does not directly modify the allowlist. It writes to a pending queue. Activation requires out-of-band confirmation (user terminal action).

### Layer 2: Claude Code Permission System

```json
{
  "permissions": {
    "allow": [
      "mcp__tmux_list_panes",
      "mcp__tmux_capture_pane",
      "mcp__tmux_send_keys"
    ],
    "deny": [
      "mcp__tmux_allowlist_add",
      "mcp__tmux_allowlist_remove"
    ]
  }
}
```

Tools on the deny list are never even invoked by Claude Code — it cannot issue the call at all.

### Layer 3: Physical Isolation

`rt-perm` keyboard input occurs inside tmux popup's own PTY, which the LLM cannot touch. `display-popup` renders on the user's physical terminal overlay, entirely outside the MCP channel.

### Defense Matrix

| Attack Vector | L1 Design | L2 Permissions | L3 Physical |
|---------------|:---------:|:--------------:|:-----------:|
| LLM hallucinates allowlist_add | ✓ | ✓ | ✓ |
| Prompt injection | ✓ | ✓ | ✓ |
| Malicious MCP client | config-dependent | ✓ | ✓ |

Conclusion: regardless of LLM state, it cannot unilaterally modify the allowlist. Worst case, it can only call `send_keys`, and every allowlist-miss command is intercepted by `rt-perm`.

## Audit Log

### Recorded Fields

```
timestamp | session:window.pane | source | command | executed | user_confirmed | verdict | tier
```

### Use Cases

- Traceability: who, when, via which AI tool, executed what command
- Statistics: data for allowlist auto-upgrade decisions
- Compliance: complete command execution chain record

## Why Not a Claude Code Skill

| | Claude Code Skill | MCP Server |
|---|---|---|
| Scope | Claude Code only | All MCP clients |
| Context collection | On-demand | On-demand + extensible continuous |
| Command safety | Relies on prompt | Independent verdict engine + allowlist |
| Audit | None | Full audit log |
| UX | Natural terminal interaction | Natural terminal interaction + rt-perm popup |
| Maintenance | Low | Medium |

A Skill is good for rapid prototyping, but an MCP Server is the long-term infrastructure play — not coupled to a specific AI tool, security layer exists independently, and every action has an audit trail.

## Implementation Plan

| Phase | Scope | Estimate |
|-------|-------|----------|
| P0 | MCP Server skeleton + list_panes / capture_pane / send_keys (no security layer) | 1-2 days |
| P1 | Security layer: allowlist + rt-perm + display-popup integration | 2-3 days |
| P2 | Audit log + allowlist adaptive learning | 1-2 days |
| P3 | Claude Code permission config + multi-client testing | 1 day |
