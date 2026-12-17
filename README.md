# tmux-soft-close

**Design stage, not installable yet.** This repository describes the planned tmux plugin. [Product requirements](PRD.md) · [Technical specification](SPEC.md)

Close a pane by mistake? Undo it **while the original SSH connection, editor buffer or shell job is still running**. The plugin delays destruction; it does not try to reconstruct a process after it dies.

```tmux
# Proposed v1 interface. No shortcuts are claimed unless you choose them.
set -g @plugin 'dabstractor/tmux-soft-close'
set -g @soft-close-pane-key   'X'
set -g @soft-close-undo-key   'u'
set -g @soft-close-grace-pane 15
```

With two panes, press **prefix + X**. The pane leaves your layout. Press **prefix + u** before expiry to bring back the same live pane. A last pane counts as a window; a last window counts as a session. The default is 30 seconds for every scope unless you override it. Choose keys you are willing to rebind.

**Important:** work continues while hidden. When the deadline passes, an unchanged, still-protected target is destroyed. Reopening or a detected structural change cancels destruction. A change reversed between checks can go unnoticed. Ordinary activity inside a process does **not** stop the timer. Native kills, application exits and server restarts are not undoable.

- [First-run and full-keymap recipes](PRD.md#configuration) · [safety and recovery](PRD.md#safety-and-recovery)
- [State machine and destruction guards](SPEC.md#destruction-protocol) · [release tests](SPEC.md#verification)
- [Standalone implementation checklist](SPEC.md#standalone-implementation-checklist) — no external config or personal keymap required. Keys, menus, styles and integrations belong to the caller.

No [Tubular](https://github.com/dabstractor/tubular-tmux), persistence plugin or [repeat group](https://github.com/dabstractor/tmux-bind-repeat) required. Close and undo actions are deliberately **not repeatable**.
