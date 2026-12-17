# Product requirements · tmux-soft-close v1

**Status:** proposed product, not released. [Overview](README.md) · [Implementation and safety specification](SPEC.md)

[Configuration](#configuration) · [Behavior](#interaction-contract) · [Recovery](#safety-and-recovery) · [Status and pickers](#integration-examples) · [Delivery](#delivery-gates)

## Product boundary

**Generalize first.** The standalone product owns reversible parking, restoration, deadlines, guarded commit and neutral state formats. It owns no personal keymap, quit menu, immediate-kill shortcuts, theme, picker, editor integration, preferred directory, timing profile or legacy config migration. No built-in personal preset, even behind an option. Examples are arbitrary caller input, not defaults. Never special-case a particular user, path, key, table, theme, session name or installed plugin.

Implement and test with stock tmux and unrelated synthetic inputs before opening any consumer config. The actual user profile is a later, separate end-to-end test of an unchanged plugin using only documented interfaces. A workaround for a single profile belongs downstream, not in the plugin.

## Outcome

A user should be able to remove work from view immediately, realize a mistake, and recover the **same live terminal** with one prefixed action. No confirmation on the reversible path, no shell reconstruction, and no interference with typing in the replacement pane.

An editor with unsaved buffers, an SSH connection and a running build make the distinction obvious. Starting the same command in the same directory is not undo. A pane parked for 15 seconds can still write files, send network requests, consume CPU or exit on its own. **The grace period delays tmux destruction; it does not pause or back up work.**

### Who this serves

- **Daily tmux users** who want a safer alternative to selected kill shortcuts without learning a second window manager.
- **People with long-lived interactive programs** who cannot recreate in-memory state by reopening a directory.
- **Users of one server from multiple terminals** who expect a local undo stack, not an action that reaches into the last workspace somebody else touched.
- **Configuration authors** who want a small opt-in keymap and documented format fields, not a mandated theme, session picker or prefix.

### Explicit non-goals

No interception of native `kill-*`, shell `exit`, Ctrl+D, process crashes, other plugins' closes or OS signals. No persistence across server death, process resurrection, automatic save/restore changes, permanent trash browser, global key grabs, session navigation product, layout editor or mandatory statusline. Not protection against a malicious party with control of the same tmux socket. Do not promise exact geometry after incompatible edits or a terminal resize.

## Configuration

These are **release-target examples**, not instructions to install the design-only repository. Target tmux 3.8+ and Python 3.9+ with POSIX file locking; no pip packages. Publish the exact tested versions before release.

### Start small

Put options before TPM runs. Keep your existing TPM runner and install as usual (normally prefix + `I`), then reload. For a manual checkout, omit the `@plugin` line and run `run-shell '~/.config/tmux/plugins/tmux-soft-close/soft_close.tmux'` **after** setting options. No second initialization step.

```tmux
set -g @plugin 'dabstractor/tmux-soft-close'
set -g @soft-close-pane-key 'X'
set -g @soft-close-undo-key 'u'
```

On a disposable two-pane workspace start a counter in one pane. Press prefix + `X`, keep typing normally in the other pane, then prefix + `u`. The same counter should be further along, with its scrollback and PID retained. Native `x` remains untouched. The example uses `X`, not `c`, because stock prefix + `c` creates a window. **Check your own bindings first:** explicitly assigning a key replaces its current prefix action.

### A different profile

This user wants only a window shortcut, a longer session grace and no early commit. Other users can choose completely different actions without modifying the plugin.

```tmux
set -g @soft-close-window-key 'F6 F7'
set -g @soft-close-undo-key 'F8'
set -g @soft-close-grace-session 90
```

### Stable settings

All settings are global tmux user options. No shortcut is enabled by default. Key options accept whitespace-separated **prefix** key names, not tmux command text. Empty string disables an action. Each explicit key takes ownership of that prefix binding only. `C` is uppercase c; `C-c` means Ctrl+c. No `root`, repeat or copy-mode binding is installed. Configure at least one undo key before enabling any close key; invalid groups fail before modifying bindings.

| Option (`@soft-close-` prefix) | Default | Meaning |
| --- | --- | --- |
| `pane-key`, `window-key`, `session-key` | empty | Request soft close at the specified scope. Promotion is automatic even if the wider scope has no direct key. |
| `undo-key` | empty | Restore the newest pending item owned by this client. |
| `commit-key` | empty | Explicitly and permanently destroy that exact pending item at any time before expiry. Never kill current focus as a fallback. |
| `quick-key` | empty | Commit only during the newest close's short window. Otherwise give feedback or enter the configured table. |
| `otherwise-table` | empty | Optional existing user-owned table to enter on a clean negative quick decision. Requires `quick-key`. Never created, bound or cleared by this plugin. |
| `grace-pane`, `grace-window`, `grace-session` | `30` each | Seconds of retention by **effective** scope. Positive finite decimals in `[0.1, 86400]`. Never interpret zero or a malformed value as immediate destruction. |
| `quick-window` | `0` | Seconds after the newest close in which `quick-key` means commit. `0` disables quick commit, not retention or the explicit commit key. Range `0` or `[0.1, 86400]`, capped at the item's grace. |

Changing timing options affects **future closes only**. Reload applies key changes and reconciles existing work; it must not grant an older item a fresh grace or quick window. Before assigning a key, inspect `list-keys -T prefix KEY`. Later explicit bindings can override the plugin's. Removing a plugin binding cannot reconstruct an overwritten user command: restore it in the user's config.

## Interaction contract

| ID | Experience | Acceptance signal |
| --- | --- | --- |
| SC1 | Soft-close the focused object without a prompt. Work disappears from the normal layout but runs continuously in the same tmux server. | Same pane ID, process and advancing output after undo; no respawn or input injection. |
| SC2 | Last pane becomes a window close; last window becomes a session close. Announce effective scope and time. | Last object is not lost. The wider timer applies. The client stays attached to an ordinary landing session. |
| SC3 | Undo the latest pending close for **this attached client**, one at a time, even after navigating elsewhere. | LIFO per client. Another terminal cannot claim or commit it. Empty/expired undo is a short, harmless message. |
| SC4 | Restore the prior place, focus, layout and zoom when possible. Never rewind changes made while something was hidden. | Preserve unaffected pane ordering and user edits; use a safe fallback window if the parent vanished. |
| SC5 | Deadlines expire without another keypress. A commit acts on the captured pending item only. | At or after the deadline no new undo/commit succeeds. A stale action cannot target the next item or new focus. |
| SC6 | Keep the replacement terminal immediately usable. | First and subsequent characters, paste, Unicode, root shortcuts, copy mode, prefix and application keys behave normally. No temporary input table for retention. |
| SC7 | Make state understandable with or without a theme. | Short client-targeted feedback on close/undo/refusal. Optional status fields show the correct client's count, kind, remaining seconds and quick eligibility. No per-tick popups. |
| SC8 | Protect work on a visit, detected sharing or structural change, or uncertain identity. | No destructive fallback. Safe recovery documented and verified in concurrency and failure tests. |
| SC9 | Install, reload, upgrade and remove without replacing unrelated config or hooks. | Empty install binds nothing. Stable repeated loads, no duplicate timers with authority, no new persistent service or on-disk undo history. |
| SC10 | Only destroy an exact pending item. | Quick commit, dedicated commit and optional handoff have independent tests. No stale action enters a table or targets current focus. |

### Close, stack and landing behavior

- Park panes/windows in a **single detached holding session per server**, not as extra tabs in the user's workspace. A session close leaves the original session intact and switches only the initiating client away. Prefer a private, detached, nonpending destination. If none exists, create a normal landing workspace; never automatically dispose of it afterward.
- Confirm with e.g. `Window pending · 15s · prefix u to undo` using the configured undo key. Never assume C-b or C-Space. If the statusline is hidden, the message alone must explain recovery. A successful timer expiry should be quiet.
- Example: close pane A, then window B. Undo restores B, then A if A's independent deadline has not passed. If B expires while an undo for B is queued, that key must **not** undo A. A subsequent fresh key can address A. Another client has its own stack, even if entries share storage.
- A detached client loses its interactive undo identity. The original deadlines continue; a new attach does not acquire the old stack. Explain how to adopt work manually before expiry. No permanent synchronization process runs after the last pending record is retired.

### Expiry, commit and optional handoff

1. **Expiry** is automatic, subject to the structural safety checks. It destroys the recorded tmux object, not a process tree outside tmux.
2. **Commit** acts only on the newest pending item belonging to this client. An optional dedicated key is available throughout retention. The optional quick path accepts `quick-key` only during the newest close's short window. A second close permanently disarms the previous quick opportunity. Undoing the second does not rearm the first.
3. **Handoff** is not a kill. If quick commit was explicitly unavailable at key time and that decision remains valid, enter the optional caller-supplied table for the next key. Never send a key or run a fallback command. No table configured? Give a brief message. A stale or malformed request does neither commit nor handoff. The caller alone defines any second stroke or menu.

## Safety and recovery

- **Refuse before moving anything** when the source is shared or grouped, the affected work is linked/floating, the source is internal/pending, the client's focus has changed, or the server/session policy would destroy the workspace during parking. Report the specific reason and a remedy. Never silently substitute a hard close.
- **Reopening a pending session adopts it.** Attaching to the shared holder cancels expiration for *all* of its parked work, even if the visitor leaves immediately. Return intact windows to safe workspaces or leave them plainly discoverable for recovery. Never kill a holder by name. Detected structural changes to one parked window protect it without canceling unrelated valid entries.
- **Not every change is detectable.** tmux IDs, PTY process identity, membership, linking, grouping, attachment and supported structural flags are safety inputs. Visits revoke protection immediately. Other structural changes are checked at snapshots; linking then unlinking a window between checks may go unnoticed and does **not** guarantee cancellation. Bytes printed to a terminal, a changing process name, unsaved data and shell jobs are not safety inputs. The timer is real. Users should not rely on a status countdown as a lock.
- **If things look wrong:** stop issuing closes. Use undo from the original attached client before the deadline. If necessary, inspect `list-sessions` and `list-windows -a` with stable IDs, then visit the exact pending session or marked holder using tmux's ordinary switcher. Visiting the holder affects other clients' pending windows too. Verify where the work landed. Never delete a similarly named session. A failed clock or corrupt state must favor visible live work over cleanup. See [recovery details](SPEC.md#reconciliation-and-recovery).
- **Before uninstalling or changing implementations:** resolve outstanding entries first. Removing TPM declarations or deleting files alone does not cancel an already-running timer. Remove the loader/options, restore previous prefix bindings and follow the documented owned-hook cleanup procedure. No server restart should be required for cleanup.
- Session pickers, new-session hooks and persistence tools can see temporary work. Supply a filter recipe, but do not modify third-party configuration. Status is opt-in; do not rewrite `status-right`, `status-interval`, colors, prefix settings or other people's hooks.

## Integration examples

The plugin exports safe **tmux formats**, not shell snippets. With a custom bar, include `#{E:@soft-close-status}` in existing text. An example rendered value is `2 pending · window 11s`; it is empty for a client without work. Keys and styles are the user's choice. `#{E:@soft-close-quick}` is `1` only during that client's advertised quick opportunity, otherwise `0`. Never use a display field as authorization to destroy work.

```tmux
# Optional: filter pending sessions and the shared holder in a user-owned picker.
choose-tree -s -f '#{==:#{@soft-close-pending},}'
```

[Technical integration contract](SPEC.md#public-formats) includes the per-client kind/count fields. Neither a theme nor a picker is required for correct operation.

## Delivery gates

1. Demonstrate live identity, private landing, exact undo, safe promotion and refusal on disposable servers. No public release with an unresolved wrong-target destruction case.
2. Exercise clients racing with expiry, reattachment, adoption, corrupt metadata, a replaced socket, lost clock and config reload. Require **zero** unrelated object deaths, leaked input, or silent fallbacks. An unattested configuration is unsupported, not “probably fine.”
3. Add bindings, optional handoff, diagnostic messages, formatting and picker examples. Verify first install, manual install, disabled keys, two unrelated synthetic profiles and removal on a clean server without any other plugin.
4. Publish a license, changelog, compatibility matrix, install and upgrade steps, known limitations, a small reproducible demo, recovery procedures and a link to the isolated tests. Remove design-stage notices only when installable. Keep the user-facing README shorter than this document.
