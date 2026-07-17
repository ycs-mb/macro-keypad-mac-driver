# Claude Micro — Phase 0 Recon Findings & Plan (2026-07-17)

Status: **PHASE 0 COMPLETE — GATE: awaiting review before any code is written.**

Previous session plan (2026-05-30, all complete) is preserved in git history at `tasks/todo.md@a16c580`.

---

## Phase 0 Findings

### 1. Hardware LED reality — NOT host-addressable (constraint confirmed)

- The Hardware Reference wiki lists **"RGB — 12 lighting modes"** driven by a **physical mode button and switch buttons on the bottom plate**. Lighting is firmware-local.
- `probe_serial.py` results: the CH340 serial interface exists but was **silent at every baud rate (9600–115200) against 14 probe payloads** and during passive listen. No config protocol found.
- `identify_keys.py` results: direct HID access is blocked by macOS TCC anyway (`0xE00002E2`, sudo does not bypass).
- The device enumerates as **standard USB HID keyboard class** (per PROJECT_SUMMARY and the wiki). No evidence anywhere in this repo of a writable HID output report.
- **Caveat, reported not assumed:** I could not dump the USB report descriptor from this environment (no device attached). A conclusive check is a one-command descriptor dump on the Mac (`ioreg -l -w0 | grep -A5 ReportDescriptor` scoped to VID 0x30FA — reading descriptors does not require Input Monitoring TCC). If that ever shows an Output/Feature report on a vendor usage page, LEDs *might* be writable — but nothing found so far suggests it. **Plan proceeds on: no device LEDs, status lives in the HUD.**

### 2. Claude Code CLI — verified against installed binary v2.1.212 + current docs

All flags you listed **exist**:

| Flag | Status |
|---|---|
| `--print` / `-p` | ✅ in `--help` |
| `--output-format stream-json` | ✅ in `--help` |
| `--input-format stream-json` | ✅ in `--help` (`-p` only) |
| `--permission-prompt-tool` | ✅ **exists but hidden from `--help`** — binary accepts it (unknown flags error out, this one doesn't) and it is documented in the CLI reference: names an MCP tool to handle permission prompts in `-p` mode. Claude Code waits for that tool's MCP server to connect (up to `MCP_TIMEOUT`, 30s). Since v2.1.199 the prompt tool cannot approve MCP tools marked as requiring user interaction. |
| `--permission-mode` | ✅ choices: `acceptEdits`, `auto`, `bypassPermissions`, `manual`, `dontAsk`, `plan` |
| `--resume` | ✅ (plus `--fork-session`, `--from-pr`) |
| `--model` | ✅ |
| `--allowedTools` | ✅ (alias `--allowed-tools`) |

**Approval flow is viable as designed.** No `--dangerously-skip-permissions` fallback needed.

Bonus findings that materially help (report, not scope creep):

- **`--include-hook-events`** — with `--output-format stream-json`, background agents emit *the same hook lifecycle events* foreground sessions produce. This further unifies the two event sources into one parser path.
- `--bg` + `claude agents` — the CLI now has native background-agent management. We still spawn our own (`-p` + worktree) for full control, but it's an option if worktree lifecycle gets hairy.
- `-w` / `--worktree` — the CLI can create its own git worktree per session.
- `--session-id <uuid>` — we can *assign* session IDs at spawn instead of parsing them out of the stream.
- `--max-budget-usd`, `--json-schema` — useful later for background agent guardrails.

### 3. Hook events — all verified in current docs

All seven you listed exist: `SessionStart`, `SessionEnd`, `UserPromptSubmit`, `PreToolUse`, `PostToolUse`, `Stop`, `Notification`.

- `SessionStart` input includes `session_id`, `cwd`, `transcript_path`, `source` (`startup`/`resume`/`clear`/`compact`) — the hook script adds `tty` and git branch itself. Confirmed workable.
- Common fields on every event: `session_id`, `transcript_path`, `cwd`, `permission_mode`, `effort`, `hook_event_name`.
- **Better-than-expected signals for the state machine:**
  - **`PermissionRequest`** — fires when a permission dialog appears. Direct `awaiting_approval` signal for *foreground* sessions; no inference from `Notification` needed.
  - `Notification` matchers `permission_prompt` and `idle_prompt` — backup/secondary signal for `awaiting_input`.
  - `PostToolUseFailure`, `StopFailure` — clean `error` state transitions.
  - `SessionEnd` matchers include `clear`, `logout`, `other` — but reaping is still required for `kill -9`/closed tabs, as you specified.

### 4. Thinking keywords — your information is stale; mechanism replaced

The thinking-keyword mechanism (`think` / `think hard` / `ultrathink`) is **no longer the documented control**. Current mechanism is **effort levels**: `low` / `medium` / `high` / `xhigh` / `max`, set via:

- `--effort <level>` at launch (background agents: trivial),
- `/effort` command or Shift+Tab cycling in interactive sessions.

**Rotary dial mapping:** rotate = step effort level. Background agents get it at spawn (`--effort`); for the focused foreground session the dial types `/effort <level>` + return into the tab (Class A path). This is cleaner than keyword injection ever was. Dial press = cycle model → `/model` similarly Class A for foreground, `--model` at spawn for background.

### 5. iTerm2 Python API — available and sufficient

- Docs live at iterm2.com/python-api (v0.26). Ships as the `iterm2` pip package; connects to iTerm2 over a local websocket. Requires the user to enable **Settings → General → Magic → Enable Python API** once.
- Confirmed capabilities: `iterm2.App` singleton → windows → tabs → sessions; `session.async_activate(select_tab, order_window_front)` focuses a specific session/tab; `session.async_send_text()` can inject text as a fallback to keystroke synthesis.
- Session → tty mapping: sessions expose a `tty` variable (`async_get_variable("tty")`). **Runtime confirmation of the variable name happens on the real Mac at the start of Phase 2** — it's a 3-line script, and Phase 2 is the first phase that depends on it.

### 6. Joystick — digital, emits arrows, auto-repeats on hold ✅ (the good outcome)

- The "joystick" is a **digital 4-way rocker + center click** (wiki: "Rocker button — Joystick/D-pad with 4 directions + centre click"). Not analog, no distinct HID codes.
- It emits **standard keyboard key codes**: `down_arrow` (16), `left_arrow` (17), `right_arrow` (18), `up_arrow` (19), `return_or_enter` (20, centre — wiki notes this can vary by firmware; confirm with EventViewer on your unit).
- **Repeat-on-hold: yes.** The Mouse Control wiki page states "Hold the key — the pointer moves continuously while held" — Karabiner's `mouse_key` only does that when the key reports held state, so the rocker behaves as a held keyboard key. With plain arrow passthrough, macOS system key repeat applies. Walking thirty hunks is a hold, not thirty clicks.
- The v1.2.1 "joystick hotfix" (`bd306d7`) was UI-only — porting the Halo Ring widget to the `src/` files Tauri actually serves. No HID implications.
- **Consequence:** `awaiting_input` TUI navigation (Claude Code's prompts are arrow-driven) is a **Phase 1 Class A freebie** — the Claude profile passes the stick through as arrows + return. Context-sensitive stick behaviour still lands in Phase 3 with the registry/HUD.

### 7. Existing systems inventory (what we extend, not rewrite)

- **Action schema** (`src/configurator.html`): action types `shell | key | media | app | text | mouse`, `SCHEMA_VERSION = '7'` in localStorage, `PRESET_PROFILES` seeded once and never overwrite user-customised profiles. New `claude` action type + a `Claude` preset + bump to `'8'` slots straight in.
- **Rust backend** (`src-tauri/`): Tauri v2; modules `commands / karabiner / hid_monitor / profile_store / tray / error`; only plugin is `tauri-plugin-log`. Karabiner writes already do timestamped backup → inject → `karabiner_cli` reload.
- **Needed additions:** local HTTP endpoint for hooks (tiny axum server or Tauri localhost plugin), `tauri-plugin-autostart`, non-activating `NSPanel` (via `objc2`/`tauri-nspanel`-style raw window flags on the existing windowing), MCP permission server (small stdio/HTTP MCP server hosted by the app).
- `karabiner_generator.js` is confirmed dead code (CLAUDE.md says safe to delete during migration) — will not be touched or extended.
- `tasks/lessons.md` did not exist — created this session.
- **Key 20 caveat** for the kill/double-tap semantics: centre press is `return_or_enter` on current firmware; sharing a keycode with the real Return key is fine (device_if scoping) but must be verified on your unit in Phase 1.

---

## Plan (checkable, gated per phase)

### Phase 0 — Recon ✅ THIS DOCUMENT
- [x] Hardware LED reality (no host-addressable RGB found; descriptor-dump one-liner offered for conclusive proof)
- [x] CLI flags verified against installed binary v2.1.212 + docs (all exist; `--permission-prompt-tool` hidden but real)
- [x] Hook events verified (all 7 exist + `PermissionRequest` bonus)
- [x] Thinking keywords → replaced by effort levels; dial plan updated
- [x] iTerm2 Python API available (`async_activate`, `tty` variable; runtime check deferred to Phase 2 on the Mac)
- [x] Joystick: digital, arrows + enter, auto-repeats on hold → TUI nav is a Phase 1 freebie
- [ ] **GATE: Yash reviews findings before any code**

### Phase 1 — Karabiner `Claude` profile + Class A keys
- [ ] New `claude` action type in configurator schema (bump `SCHEMA_VERSION` to 8)
- [ ] `Claude` preset profile: bank roles per spec, mapped to real key IDs; slot keys 1–3 bound, 4–6 dark (slot count from config, not hardcoded)
- [ ] Class A actions end-to-end against a real iTerm2 session: plan mode, interrupt, `/clear`, `/compact`, approve-at-prompt
- [ ] Stick → arrow/return passthrough for TUI prompt navigation (confirmed freebie)
- [ ] Knob rotate → `/effort` step, knob press → `/model` cycle (foreground path)
- [ ] Tests + demo; review section; **GATE**

### Phase 2 — Session registry (foreground only)
- [ ] Registry crate/module with state machine `idle → queued → running → awaiting_input → awaiting_approval → done | error`; tests first
- [ ] Local hooks endpoint in the Tauri app (localhost, token-guarded)
- [ ] Hook scripts capturing tty/pwd/branch/session_id; POST on SessionStart/SessionEnd/UserPromptSubmit/PreToolUse/PostToolUse/Stop/PermissionRequest/Notification
- [ ] Hook installer/uninstaller **button in configurator with settings diff preview** before writing
- [ ] iTerm2 Python API runtime check on the Mac (tty variable, async_activate)
- [ ] tty/pid liveness reaper; slot arbitration (background-first, sticky, overflow) with tests
- [ ] Persistence across restart; reconcile on launch
- [ ] Proof + review section; **GATE**

### Phase 3 — HUD dock
- [ ] Non-activating NSPanel: `canJoinAllSpaces`, `stationary`, `fullScreenAuxiliary`, accessory activation policy, click-through except tiles
- [ ] Fixed right edge, remembers position/monitor; dimmed idle / lit active; colour states paired with glyphs
- [ ] Tiles mirror key order: cwd, branch, elapsed, last tool call, state; dimmed overflow row
- [ ] Context-sensitive joystick over focused slot incl. overflow navigation
- [ ] Launch at login (autostart plugin / SMAppService)
- [ ] Proof + review section; **GATE**

### Phase 4 — Background agents
- [ ] Worktree lifecycle (create/reconcile/clean — no orphans on crash)
- [ ] Spawn `claude -p --output-format stream-json --include-hook-events --session-id …`; stream parser → same registry states (tests first)
- [ ] Arbitration proves background-first claiming
- [ ] Proof + review section; **GATE**

### Phase 5 — Approval flow
- [ ] Local MCP permission server hosted in the app; agents get `--permission-prompt-tool`
- [ ] Blocking tool call raises `awaiting_approval`; physical Approve/Reject resolves
- [ ] Proof + review section; **GATE**

### Phase 6 — Push-to-talk, thinking dial polish, prompt macro editor
- [ ] whisper.cpp sidecar, hold-to-record, insert into focused session (local only)
- [ ] Prompt macro editor with `{{selection}}` from clipboard
- [ ] Dial: background-agent effort at spawn; model cycle
- [ ] Proof + review section; **GATE**

---

## Review — Phase 0

- Every "verify before building" item resolved with evidence; two of your beliefs needed correction (thinking keywords → effort levels; `--permission-prompt-tool` hidden from help but real and documented).
- No blockers found. The one deliberately deferred check is the iTerm2 `tty` variable name at runtime (needs the real Mac, first needed in Phase 2) and the optional USB descriptor dump if you want conclusive LED proof.
- Nothing hardcodes 3 slots anywhere in this plan; slot count is a config value read by key map, HUD, and arbitration alike.
