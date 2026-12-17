# Technical specification · tmux-soft-close v1

**Design only.** [PRD](PRD.md) defines the experience and complete option table. This document defines implementation obligations. “Must” is a release gate, not a statement that the prototype already satisfies it.

[Safety](#safety-invariants) · [Installation](#installation-and-binding-ownership) · [State](#identity-state-and-serialization) · [Transitions](#state-transitions) · [Destruction](#destruction-protocol) · [Clock](#clock-and-publication) · [Formats](#public-formats) · [Recovery](#reconciliation-and-recovery) · [Tests](#verification)

## Starting point and boundaries

Port the [Python prototype](https://github.com/dabstractor/tmux-config/blob/f435e994edd3fc790763156cc11331493c88ef18/scripts/soft-close.py), [key bindings](https://github.com/dabstractor/tmux-config/blob/f435e994edd3fc790763156cc11331493c88ef18/tmux.conf), [lifecycle tests](https://github.com/dabstractor/tmux-config/blob/f435e994edd3fc790763156cc11331493c88ef18/tests/close-lifecycle.py) and [PTY harness](https://github.com/dabstractor/tmux-config/blob/f435e994edd3fc790763156cc11331493c88ef18/tests/harness.py) selectively. Preserve live parking, promotion, restoring order/geometry, one shared holder, generation-fenced deadlines and key-time targeting. Do **not** import the personal config, legacy migration unbinds, hardcoded shortcuts, fixed hook index, PID-only ownership, global countdown, or Tubular-specific calls. Do not ship the prototype unchanged.

| Component | Responsibility |
| --- | --- |
| `soft_close.tmux` | Only executable TPM entry point. POSIX sh, stable path resolution, explicit server selection, run Python initialization synchronously. |
| `scripts/soft-close.py` | Private CLI for installation, key actions, reconciliation and the deadline worker. Standard library only. Separate transport, pure policy and state transitions in functions or modules; no public Python API. |
| `tests/` | Unit fixtures for formats, validation, transitions and time; isolated live tmux clients for object identity, races and installation. No personal configuration dependencies. |
| `README.md`, `PRD.md`, `SPEC.md`, `LICENSE`, `CHANGELOG.md` | User guide, requirements, engineering contract, licensing and migration history. |

Initial target: Unix, tmux 3.8+ and Python 3.9+ with `fcntl`, `subprocess`, `json`, `secrets`, `time.monotonic`. Test the minimum and a current release; publish actual results, not a claim about every build. No `pip`, running service, shell integration, external database, status plugin or config-directory assumption. Avoid APIs above the advertised floor. Test dependencies may have a higher, documented floor.

## Safety invariants

1. A destructive action requires **positive authority**, not absence of an error. Empty, missing, unsupported, ambiguous or corrupt state cannot authorize a kill. A successful user-visible close always has a recoverable live target or an explicit failure explaining where work is.
2. An identity is scoped to one server incarnation. Names, indices, current selection, socket path alone and the most recently used pane are never sufficient targets. The holder's reserved name is a convenience, not proof of ownership.
3. A key event refers to the target **at the key event**, before waiting for a helper or lock. Never substitute the current stack top if the captured one was retired. An expired quick commit cannot open the quit table. Automatic expiry never targets a landing workspace.
4. The original PTY is moved, never respawned. A normal process exit retires or invalidates a record; it is not a new soft close. Never send application keystrokes or OS signals for cleanup. The only disposable process is a positively identified plugin bootstrap, never a shell guessed by name.
5. A reconnect, visit, grouping, link or structural mismatch cannot silently reauthorize an object. The lock serializes **our helpers only**, not arbitrary tmux clients. Enforce the final check inside the server. If a guarantee cannot be met on a target version, disable that destructive path and report why.
6. Runtime metadata belongs to this tmux server. One client cannot undo another's work. No pending keys are captured at root, no timeout changes a later key table, and no status renderer or picker is an authority source.

## Installation and binding ownership

### Initialize

Resolve the plugin root relative to the executable and the server from the invoking tmux context. Do not infer a default socket if context is absent. Pin the absolute socket, server PID, start time and a random server nonce. A fresh installation creates the nonce once; a reload reuses it. For the entry point, obtain the socket from tmux's own `#{socket_path}` in the invoking context; do not naïvely split a `TMUX` value on the first comma. Check for Python, required tmux commands, formats/flags (including `pane_floating_flag` and client creation time), writable server options, and compatible state version. Treat a missing boolean as **unknown**, not false. Do not perform destructive feature probes.

Use `subprocess.run` with argument lists, explicit encoding, bounded timeouts, captured output and checked return codes. Follow-up calls require `tmux -N -S <socket>` with inherited `TMUX` and `TMUX_PANE` removed; no fallback, implicit new server, shell evaluation of data or user-controlled command construction. Scope targets explicitly even when a client context is available. Separate diagnostics from protocol data. Bound and escape any data displayed as a tmux format. Preserve `#`, `%`, quotes, spaces, tabs and Unicode safely; avoid parsing free-form names as delimiters in identity records.

Read the [global settings](PRD.md#configuration) into a candidate snapshot. Parse strict finite decimal seconds, ranges as specified, no `NaN`, infinities, exponent tricks or “invalid means zero.” Resolve key names with tmux semantics. Reject duplicate canonical keys across actions, `Any`, `None`, mouse pseudo-keys and malformed tokens. Require undo whenever any close key is configured. Do not partially apply a bad profile. No options configured and no existing state: no keys, clock, lifecycle hooks or UI changes.

### Install or reconcile

- Install explicit **nonrepeatable prefix** bindings with `bind-key -N` descriptions. A key option may contain several keys. Use the same handler for aliases. Keep a private manifest of binding/table/hook signatures. On reload, remove stale owned entries only when the current command still matches; protect later user overrides. Explicit new declarations can replace existing keys by design. No global unbind, prefix change or hardcoded key migration.
- If `quit-key` is set, reserve the `soft-close-quit` table only if free or already owned. Bind exactly `q`, `w`, `s`, `Escape`, `Any`; all one-shot. A foreign table is an error, not permission to empty it. No table for retention or quick commit.
- Add a synchronous, narrowly scoped visit hook to `client-session-changed` using an available indexed slot. Capture the **event's** session ID, not the currently selected client on a later query. Invalidate the session's live protection mark immediately with native commands; do not start a blocking helper waiting on the current lock. Cover attach/switch and an immediate visit-and-leave in integration tests; add `client-attached` coverage where required. An absent/overwritten guard must stop authorization until recovery, not silently rearm it. Preserve other hook slots and avoid duplicate hooks on reload.
- Install/reconcile under the server's transition lock. Do not replace a known-good profile with a partially applied one. If a tmux call fails, compare installed signatures, roll back provable changes where safe and report any residue. Do not claim arbitrary tmux commands are transactional. TPM may suppress stderr: use a concise visible initialization error as well. Success is silent.
- If a user disables all keys with pending work, retain recovery access and safeguards: refuse removal of the last undo binding until resolved. Do not strand pending entries or restart their deadlines. On a clean disabled reload remove owned hooks/table/signatures only. Restore displaced shortcuts through the user's config, not a stale backup snapshot.

### Key dispatch

Use a synchronous `run-shell` transition for the initiating client. Only the independent clock detaches. Resolve the installed path safely once; quote through tmux and the shell (`#{q:...}` where applicable). Never interpolate a name into executable source. Treat these as **internal event envelopes**, not a shell API:

| Event | Captured at key time, in addition to server identity and client tuple |
| --- | --- |
| `close(scope)` | Requested scope and focused session, window and pane IDs. |
| `undo`, `commit` | Exact advertised head token for this owner, or explicit empty sentinel. |
| `quit` | Head token **and** advertised quick-eligibility bit from the same published snapshot; focused IDs for possible menu. |
| `quit-choice` | Menu nonce, choice and client identity. Check current focus against the menu's original IDs and fingerprint. |
| `reconcile` / `clock` | Server identity and, for worker ticks, unique worker generation. No inherited default client target. |

Bind using live tmux formats, not values expanded at installation. Encode absent fields explicitly so an empty token cannot shift argument positions. The prototype passes a key-time map of heads; prefer a bounded client-specific projection. If a map is used, encode only numeric identity fields and hexadecimal tokens, require exact delimited matches, enforce size bounds, and never parse client names as shell words. A stale or malformed envelope is a no-op with feedback.

## Identity, state and serialization

| Entity | Minimum identity / evidence |
| --- | --- |
| Server | Explicit socket + server PID/start time + random nonce stored in a private server option. Check on each helper transition and again in destructive guard. |
| Owner | Attached client PID + creation time + client name/TTY, verified against the active client list. No transfer on reconnect. Reject ambiguous or unsupported clients. |
| Close | Random token (at least 128 bits), immutable effective scope and target ID, original session/window, owner, monotonic deadline, optional quick deadline. |
| Session close | Original `$session_id`, unique session protection token, complete ordered fingerprint of windows and panes. |
| Pane/window close | Shared holder `$session_id`, random holder token, independent close token and parked `@window_id`. Expected original `%pane_id` or window ID. |
| Content | For each affected window: stable ID, link state and ordered pane IDs with PTY process IDs, dead/floating flags. Include grouping and attachment checks separately. Never use title, command, CWD or window number as identity. |
| Restore hints | Original ordered window/pane IDs, following neighbors, pre/post `window_layout`, prior zoom and focus. Hints guide placement; they cannot authorize destruction. |

Use versioned, server-local JSON for the ordered ledger (`@_soft_close_state`, private server option), not disk. Include schema version, server nonce, revision, worker generation, holder identity, records, menu nonces and enough transition phase data to recover a failed move. All internal fields use `@_soft_close_*` except documented public marks. Keep arbitrary command output, environment, scrollback and credentials out. Validate schema, token uniqueness, ID syntax, scope, bounds and referential integrity before use. Reject unknown versions and preserve for recovery. Do not deserialize executable data.

Materialize a **per-object live guard**: a pane/window record has its own close token on the parked window; a session uses its session token. The shared holder has a different token. This prevents a stale timer from destroying a restored and reclosed object with the same IDs and holder. Clear/invalidate the old token as part of retirement. Do not rely on the shared token alone.

Use one cooperating writer lock per server across setup, close, menu, undo, commit, sweep and clock ticks. Prefer an OS-released advisory lock on a mode-0600 regular file in a verified owner-only local runtime directory keyed by server identity; no state or names in the file. Prevent symlink races, do not lock a replaceable plugin executable across upgrades, and never unlink a lock while other writers can hold it. If no secure lock location exists, fail closed. No lock while sleeping. Do not deadlock on a synchronous hook re-entering the helper. A helper timeout means **unknown result**: reread server state, never blindly repeat a move or kill.

Increment the ledger revision on transitions. Publish the authoritative snapshot, advertised heads, quick bits and display fields together in one ordered tmux command sequence. Include a revision/token check to reject a torn view. Cap state and CLI payload size conservatively below platform argument/option limits. Preflight the prospective record before parking; refuse additional closes rather than dropping the oldest or truncating safety evidence. A failed publication after a move enters recovery, not expiry.

## State transitions

```text
live → preparing → verified park/switch → pending
preparing → partial or uncertain move → recovery (no expiry)
pending → restore, adoption or structural change → live / recovery
pending → verified commit or expiry → retired
```

`preparing` and recovery records are **never eligible for expiry**. A pending record is eligible only while all guards hold. Removing from the ledger is not the same operation as killing work. All mutation branches must leave a discoverable result and recheck actual tmux state after partial failures.

### Close

1. Serialize and re-read owner/focus. Require the exact captured IDs, one attached initiating client, ungrouped ordinary source, no pending/holding mark and no affected linked, floating, dead or ambiguous objects. Enumerate by stable ID. Reject shared sources even for a single pane. Check effective `destroy-unattached` policies for the original, prospective detached holder and session switch; conservatively require `off` where detachment can destroy work. Never change a user's global options. Warn that `exit-unattached` or server shutdown defeats retention.
2. Promote `pane` with one pane to `window`; then `window` with one window to `session`. Compute timings and affected fingerprint **after** promotion. Capture restore hints, expected structural membership and the prospective destination. Persist non-destructive preparation intent before moving original work.
3. **Pane/window:** reuse only a valid detached, ungrouped, token-marked holder matching the ledger. If absent, create a detached session with the reserved base name `__tmux_close_hold__`, an explicit inert short-lived bootstrap command and captured IDs. A foreign name collision must refuse or use a unique suffix, never adopt. Mark and verify it before use. Use `break-pane -dP` into the holder for a pane, `move-window -d` for a window. Capture the resulting window ID, per-item token and post-removal layout. Dispose only of the positively identified bootstrap pane. The holder disappears naturally with its last window; never issue a blanket kill against it.
4. **Session:** leave all original windows where they are. Select an ordinary detached, ungrouped, nonpending landing session or make a fresh normal one at the user's home. Do not switch into another person's attached workspace. Switch exactly the initiating client. Recheck original detachment and detect intervening visits before granting any expiry authority. If a hook adds work or invalidates a mark during the transition, preserve work and cancel.
5. Compare pre-move expected PTY membership to the actual parked set (ignore the expected window-ID change for a broken-out pane only). Revalidate marks and holder. On mismatch leave work live, reconcile and explain. Never baseline unexpected new work into a kill fingerprint.
6. At successful parking time set `deadline = monotonic_now + grace[effective_scope]`. Disarm prior quick opportunities for this owner only. If enabled set `quick_until = min(deadline, now + quick_window)`. Append, publish and arm the worker. Report effective scope, seconds and configured undo key. A failed arm must report and recover; it must not silently leave a hidden unclocked object.

### Undo and commit selection

Read the newest pending record for this owner under lock. The captured token must match exactly, be nonempty, and still be before the deadline. **Do not sweep first and select a replacement.** If the selected record is missing, expired, adopted or changed, report the reason and retire/recover as appropriate. Other owners and older records are not fallback targets. A dedicated `commit` skips only the quick-window check, not retention or protection checks.

### Restore

- Recheck protection, then revoke destructive authority before moving anything. Persist a non-destructive restore intent. If the command fails, verify the actual location; never restart expiry on a partially restored object.
- Session: switch this client back to the original session by ID. A visit hook invalidating its mark is expected. Do not remove the landing workspace.
- Window: use the original session when private and usable, insert before the first surviving following sibling (`move-window -b`) or append. Renumbering and duplicate names do not matter.
- Pane: if the original unlinked window exists, rejoin beside the nearest surviving neighbor, respecting the old ordering and split orientation where feasible. Reapply captured layout and zoom only when post-close layout and relevant membership remain unchanged and current geometry permits. A failed layout selection is not a reason to kill or undo a successful join. Never replace user edits.
- Missing/unsafe parent: return the intact parked window to a safe original or current private session. If none is safe, keep it visible and report recovery instructions. Never steal another client's destination. Recheck focus, select the restored target and retire precisely this record; update public fields and clocks. Do not replay input into the restored process.

### Optional quit dispatcher

`quit` with key-time quick bit `1` is **only** a guarded commit of its captured token. Revalidate both deadlines under lock. If stale, no-op with feedback; never arm a menu. With bit `0` and valid snapshot, capture focused object identities and structural fingerprint in a per-client menu nonce; enter `soft-close-quit`, refresh natively and show the choices. Do not reinterpret it as a new quick commit if a close raced with the key.

One-shot `q/w/s` use stable captured targets, verify the same client, menu nonce, focus and affected structure, and refuse internal/shared/unsupported objects. These **explicit** immediate kills target attached work, not the pending ledger, and must not use the pending expiry guard. Cancel on mismatch, Escape, unknown key, leaving the table or detach. Consume the nonce once. A stale menu must not affect the next invocation. Keep native `x`, `&`, bare `q`, `Q`, Meta keys and root untouched. No UI-specific callback is required.

## Destruction protocol

All automatic expiry and pending commits share one implementation. The following is a predicate specification, **not** a shell snippet:

```text
candidate = exact record from the current, locked, versioned ledger
require authorized cause (due worker generation OR matching owner/token commit)
require correct server nonce, pending phase, live object token and exact scope
require session ID, protection token, detached, ungrouped
require ordinary pending session OR exact marked holder + parked window ID
require complete affected fingerprint equals saved fingerprint
require no linked/floating/dead object and no invalidated visit guard
if anything is unknown: preserve/recover; do not issue a kill
```

Recompute this against fresh tmux data. **Also** check the server nonce, object token, session/holder ID and mark, attachment/grouping, exact membership and final target in the server immediately before execution. Use a targeted native format guard (`if-shell -F` or a stronger verified equivalent) and a direct native command with explicit ID, no intervening background job or shell. Compare canonical, delimiter-safe complete format output (`#{W:...}` and `#{P:...}` as appropriate), not substring matches. Test target scoping with several sessions and linked windows. Do not assume a client-side check plus a later CLI kill is atomic. Verify actual command-queue interleaving on supported tmux builds; if the guard cannot prevent retargeting, **withhold that destructive path**.

| Effective kind | Authorized destruction only |
| --- | --- |
| Pane | Recorded `%pane_id` still the sole expected pane of the exact protected parked window. |
| Window | Recorded `@window_id` still in the exact holder with its complete original PTY set. |
| Session | Original `$session_id` still marked with this close token, detached, unchanged, not the holder or landing session. |

No holder-wide cleanup kill, no kill by name/index, no process group signals. If the guarded command skips, times out or reports a missing target, inspect the actual result. Treat uncertain survivors as protected live work, not retry targets. One failed entry must not prevent unrelated entries from being considered. Messages must distinguish committed, already gone and kept for safety.

## Clock and publication

- Use an independent, short-lived Python worker detached from client stdio, started only with pending work. At most one **authoritative** generation per server. Re-arm on an earlier deadline by publishing a new random generation; a superseded process exits without writing on its next check. No permanent daemon, cron job or per-item sleeper carrying a kill target.
- On each tick lock, verify incarnation/generation, reload the ledger, sample monotonic time and inspect current protection. Retire missing work; recover changed/visited work; clear expired quick flags permanently; guard each due item independently. Refresh projections after changes. Sleep unlocked until the nearest deadline, quick boundary or next countdown update (at most one second). Avoid busy loops and per-second per-client shell renderers.
- The displayed remaining seconds use `ceil(max(0, deadline - now))`. At `now >= deadline` a new undo/commit is expired even if a delayed worker has not run. A stale positive quick hint must result in harmless refusal at the boundary. Startup/reload must not extend timestamps. Define suspended-clock behavior by the platform monotonic clock, not civil time.
- Empty ledger: remove owned transient fields and generation, stop the worker and let an empty holder vanish normally. Server disappearance or mismatch: exit, never start a replacement server. Transient failures require bounded backoff and revalidation. On persistent corruption, withhold destruction, expose recovery instructions and stop retrying destructive work.

## Public formats

Expose global **format templates**, consumed via `E:` in the viewing client's context. Generate only bounded numeric comparisons, fixed labels and sanitized constants; no names, arbitrary command strings, shell substitutions or recursive rendering of untrusted text. Project from the same revision as the head snapshot, using PID plus client creation identity. Read display values as hints only.

| Format | Per-client value | Empty state |
| --- | --- | --- |
| `#{E:@soft-close-count}` | Number of this client's pending records | `0` |
| `#{E:@soft-close-kind}` | `pane`, `window` or `session` for the newest | empty |
| `#{E:@soft-close-seconds}` | Rounded-up time left on that head | `0` |
| `#{E:@soft-close-quick}` | `1` when the optional quit key advertises quick commit | `0` |
| `#{E:@soft-close-status}` | Compact text, e.g. `2 pending · window 11s` | empty |

A disabled/uninstalled plugin may leave fields unset; consumers should test for positive matches. Keep the public session-local mark `@tmux_close_pending` nonempty for a protected pending session or holder; `@tmux_close_holding` identifies the holder separately. Values are opaque. During adoption remove pending visibility suppression; preserve enough internal evidence to return windows intact. A picker can filter with `-f '#{==:#{@tmux_close_pending},}'`. Do not rewrite native pickers, hook other plugins or promise exclusion from every external tool.

```tmux
# Optional Tubular configuration, set before its loader. No plugin-side theme writes.
set -g @tubular_state_color '#{?#{==:#{E:@soft-close-kind},window},#678b86,#{?#{==:#{E:@soft-close-kind},pane},#6e9690,}}'
```

The status consumer owns any key labels, icons, alignment and colors. Native `refresh-client` on relevant changes is sufficient; do not set `status-interval`, use `client_prefix` as a pending flag or issue an asynchronous table reset. Avoid disturbing an unrelated client's message line.

## Reconciliation and recovery

Run reconciliation during initialization, after partial transitions and when protection changes. Inspect actual IDs and marks before trusting a ledger entry. No update may convert unknown work into a valid expiry candidate.

| Observed state | Required response |
| --- | --- |
| Valid unexpired pending record, missing worker | Keep deadline, republish, start a new generation. |
| Valid due record on reload | Use the normal guarded expiry path, never a special cleanup kill. |
| Session reopened, even briefly | Invalidate mark immediately, retire that item, leave session intact. |
| Holder visited | Revoke all sibling expiry authority; return intact windows to safe origins or a visible recovery destination. Do not remove a visitor's work. |
| One changed parked window | Revoke and return that window intact. Untouched siblings retain independent deadlines if holder protection still holds. |
| Process exited, origin vanished, user moved a parked window | Retire gone items; respect deliberately moved work. Use safe restore fallback for a missing parent. |
| Untracked window, failed move, crash in preparation | Never kill. Recover only positively identified plugin work. Otherwise leave visible, give precise manual instructions and stable IDs. |
| Foreign holder name, unsupported schema, malformed ledger, legacy `@close_stack` or ambiguous ownership | Refuse automatic adoption or deletion. Preserve data, stop granting authority and ask for manual resolution using the owning version. |
| Replaced socket, changed server nonce or stale generation | Exit with no mutations on the replacement server. |

For manual inspection use tmux's command prompt: `list-sessions -F '#{session_id} #{session_name} #{@tmux_close_pending} #{@tmux_close_holding}'` and `list-windows -a -F '#{session_id} #{window_id} #{window_name}'`. Never treat a name match as proof. With intact visit safeguards, switching to the identified pending session adopts it; visiting the shared holder affects **every** parked window. Verify returned work before further cleanup. With missing hooks or corrupted metadata, do not promise automatic rescue; document how to inspect exact IDs and move an intact window to a private session without a destructive command.

Upgrade/uninstall: resolve all live records, verify no worker authority or managed windows remain, clear key options and reload the installed plugin once to retire owned hooks and bindings. Then remove the loader and restore user bindings. Never prescribe deleting a session, emptying global hooks, removing a plugin with active timers, resetting a server or deleting another installation's metadata.

## Verification

### Isolation is a prerequisite, not a test case to skip

Use a fresh owner-only temporary directory per server, temporary HOME/XDG/TMUX_TMPDIR, safe `PATH`, disabled login config, explicit inert commands and a unique absolute socket. Clear `TMUX`/`TMUX_PANE` on the harness. Only the dedicated startup function may create a server (`-f /dev/null`); all other tmux calls, including helpers, nested commands and teardown, **must** use the verified test socket and `-N`. Route any bare tmux invocation through a rejecting shim. Reject missing paths, symlink escapes, inherited sockets and production config before any mutating call. Check server PID/start identity and a test-only nonce before cleanup. Never run an untargeted shutdown, kill by process name, send input to an existing client, or use the user's TPM, agents, clipboard, hooks or persistence. If ownership is uncertain, stop and report; do not guess. Test the isolation guard with a fake transport first.

Use real PTY clients and byte capture for input, a live counter for continuity, injected monotonic time for unit boundaries and barriers for races. Poll observable conditions with deadlines, not arbitrary startup sleeps. Record every destructive command and assert **both** the expected target and survival of unrelated sentinel PTYs. Make failure logs useful without recording user data.

| Suite | Required scenarios and assertions | PRD |
| --- | --- | --- |
| Install and ownership | Manual and TPM-style cold start, no keys, full profile, aliases, bad options, conflicting keys/table/hook slots, nondefault paths, three reloads, changed user binds, disabled profile and uninstall. | SC9 |
| Identity and placement | Pane/window/session, both promotions, only session, detached landing, zoom, uneven splits, intervening resize/reorder, missing parent, duplicate names and renumbering. Verify IDs, counter, scrollback, order, focus and unrelated survivors. | SC1–4 |
| Stack and time | Independent grace periods, newest expires before oldest, quick disabled/short/capped, dedicated commit, exact boundary, stale head during lock wait, no older quick rearm, no further input. | SC3, SC5, SC10 |
| Input and menu | First key immediately after close, paste beginning with Q, Unicode, prefix, root Meta, copy mode, unknown/menu Escape, every menu choice, changed focus, detach and stale quick event. | SC6, SC10 |
| Multi-client | Two private clients sharing holder only; different countdowns, attach/reconnect, ownership loss, fast visit-and-leave, simultaneous reload/close, two independent servers. | SC3, SC7–9 |
| Safety and adversarial races | Shared/grouped/linked/floating/dead work, destructive detach settings, hook overwritten, changed content between precheck and final guard, user moves target, same-ID reclose, sentinel siblings, foreign holder and socket reuse. No unauthorized kill. | SC5, SC8 |
| Crash recovery | Fault after each park/switch/publish step, missing worker, stale generation, natural process exit, oversized/corrupt state, old schema, failed call with unknown result, missing destination. Keep survivors discoverable, no rebaselining. | SC8–9 |
| UI and cost | No statusline, native formats, optional styling, two viewers, hostile titles, filter correctness, no shell per render, no repeated popup, no authoritative worker when idle. | SC6–7, SC9 |

### Implementation order

1. Isolation guard and fake transport; port prototype behavioral fixtures. Build pure scope, deadline, validation, token and projection tests.
2. Implement verified transport, lock and ledger. Prove safe live parking and recovery **without enabling destruction**.
3. Prove the guarded native transition against adversarial races on each supported build. Only then enable expiry and dedicated commit. Add worker/reload resilience and failure injection.
4. Add opt-in keys, quit menu, feedback, installation/removal and full client matrix. Ship runnable test commands, exact version evidence and unresolved limitations. Treat any wrong-target loss, implicit real-server access, key swallowing or unsafe partial upgrade as a release blocker.
