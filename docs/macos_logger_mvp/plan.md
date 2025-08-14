# OS-Agent Logger (macOS)

## Result

* macOS menubar app + CLI that records OS interactions as **structured events only** (no images/video, no text input values).
* Dataset for training an OS agent:

  * Events: `mouse.move`, `mouse.click`, `scroll`, `drag`, `key.down|up`, `app.switch`, `win.open|close|move|resize`, `ui.hover`, `ui.focus`, `ui.change`, optional `ui.index`, `ui.index.diff`, `browser.click`.
  * Each click/focus includes an Accessibility snapshot of the target element.
  * Hover emits only on element change or dwell. Other events are deltas.
* Constraints: macOS 13+, CPU ≤ 5% idle, RAM ≤ 150 MB, **no network IO**, local storage only.
* Storage: JSONL with rotation (daily + size) and retention. Optional SQLite WAL mode.

---

## Permissions

* Accessibility: `AXIsProcessTrustedWithOptions(prompt:true)`.
* No Screen Recording entitlement.

---

## Config (YAML)

```yaml
storage:
  dir: ~/OSAgent/logs
  max_bytes_per_file: 100000000  # 100MB
  max_files: 30
write:
  format: jsonl                   # jsonl | sqlite
  fsync_interval_ms: 500
sampling:
  mouse_hz: 15                    # 5–30
  scroll_hz: 60                   # 30–120
hover:
  dwell_ms: 150
  jitter_px: 2
neighbors:
  k: 6                            # 0–8
ui:
  hit_test: true
  index:
    enabled: false
    roles_whitelist: [AXButton, AXTextField, AXCheckBox, AXRadioButton, AXLink, AXPopUpButton, AXComboBox, AXSlider, AXTabGroup, AXMenuItem]
    max_nodes: 200
    depth_limit: 6
    time_budget_ms: 40
    throttle_ms: 500
redact:
  window_title_patterns: []
privacy:
  skip_identifiers: false
heartbeat:
  period_sec: 10
backpressure:
  queue_max: 5000
  policy: drop_oldest_high_rate
```

---

## Event Types (schemas for code)

TypeScript for clarity; generate Swift `Codable` analogs.

```ts
type Timestamp = string; // ISO8601 UTC with ms

type AppRef = { bundle_id: string; name: string; pid: number };
type Rect = { x: number; y: number; w: number; h: number };
type WindowRef = { id: number; title: string | null; space?: number; layer?: number; bounds: Rect };
type Pointer = { x: number; y: number };

type UIState = {
  enabled?: boolean; focused?: boolean; selected?: boolean; checked?: boolean;
  pressed?: boolean; busy?: boolean; required?: boolean; has_popup?: boolean
};

type UISnapshot = {
  role: string; subrole?: string | null; role_description?: string | null;
  label?: string | null; description?: string | null; value?: string | number | null;
  state?: UIState;
  frame_screen: Rect; frame_window?: Rect;
  identifier?: string | null; actions?: string[];
  index_in_parent?: number; path?: string[];
  ax_uid: string;          // stable hash
};

type HoverEvent = {
  ts: Timestamp; type: "ui.hover";
  app: AppRef; win: WindowRef; pointer: Pointer;
  ui: Pick<UISnapshot,"role"|"label"|"frame_screen"|"identifier"|"ax_uid"> & { path_hash?: string }
};

type FocusEvent = {
  ts: Timestamp; type: "ui.focus"; app: AppRef; win: WindowRef; ui: UISnapshot
};

type ClickEvent = {
  ts: Timestamp; type: "mouse.click"; app: AppRef; win: WindowRef; pointer: Pointer;
  input: { button: 0|1|2; modifiers?: string[]; repeat?: boolean };
  ui: UISnapshot | null; ui_unavailable_reason?: "ax_denied"|"not_found"|"timeout";
  neighbors?: Array<Pick<UISnapshot,"role"|"label"|"frame_screen"|"ax_uid">>
};

type MoveEvent = { ts: Timestamp; type: "mouse.move"; app: AppRef; win: WindowRef; pointer: Pointer };
type ScrollEvent = { ts: Timestamp; type: "scroll"; app: AppRef; win: WindowRef; delta: { dx:number; dy:number } };
type DragEvent = { ts: Timestamp; type: "drag"; app: AppRef; win: WindowRef; pointer: Pointer };

type KeyEvent = {
  ts: Timestamp; type: "key.down"|"key.up"; app: AppRef; win: WindowRef;
  input: { key_code: number; key_name?: string; modifiers?: string[] }; text: null
};

type AppSwitch = { ts: Timestamp; type: "app.switch"; from: string; to: string };
type WinEvent = { ts: Timestamp; type: "win.open"|"win.close"|"win.move"|"win.resize"; win: WindowRef; app: AppRef };

type UIChange = {
  ts: Timestamp; type: "ui.change"; app: AppRef; win: WindowRef; ax_uid: string;
  diff: Partial<{ frame_screen: { from: Rect; to: Rect }; state: Record<string,{from:any,to:any}>; label: {from:string|null,to:string|null} }>
};

type UIIndex = {
  ts: Timestamp; type: "ui.index"; app: AppRef; win: { id:number; version:number };
  nodes: Array<Pick<UISnapshot,"ax_uid"|"role"|"label"|"frame_screen"|"identifier">>; truncated: boolean
};

type UIIndexDiff = {
  ts: Timestamp; type: "ui.index.diff"; win: { id:number; from:number; to:number };
  add: Array<Pick<UISnapshot,"ax_uid"|"role"|"label"|"frame_screen">>;
  remove: string[]; update: Array<Partial<Pick<UISnapshot,"ax_uid"|"label"|"frame_screen">> & {ax_uid:string}>
};

type BrowserClick = {
  ts: Timestamp; type: "browser.click";
  browser: { url: string; element: { role: string; name: string | null; tag: string;
             aria?: Record<string,any>; rect_viewport: Rect; css_selector?: string; xpath?: string | null } }
};

type Heartbeat = { ts: Timestamp; type: "heartbeat"; rates: Record<string,number>; queue_depth:number; file:string };
```

Emit **full `UISnapshot` on every click and focus**. Emit deltas for others. Never include text input values.

---

## Delta Policy (emit rules)

* `ui.hover`: sample hit-test ≤ `sampling.mouse_hz`. Emit when hit-tested `ax_uid` changes or after `hover.dwell_ms`. Suppress repeats if same `ax_uid`, `label`, and `frame_screen` within `hover.jitter_px`.
* `ui.focus`: emit when focused `ax_uid` changes or state toggles.
* `mouse.click`: always emit full snapshot and up to `neighbors.k` nearby interactives.
* `ui.change`: subscribe to AX change notifications. Throttle to `ui.index.throttle_ms`. Emit only if fingerprint changed.
* `ui.index` and `ui.index.diff`: optional. Emit baseline on window activation, then diffs only. Obey `max_nodes`, `depth_limit`, `time_budget_ms`.

---

## Module Breakdown (Swift)

Create a SwiftPM package `LoggerCore` with these modules:

```
LoggerCore/
  Clock/              // Monotonic and wall clock
  Config/             // YAML loader + validation + live reload
  Events/             // Codable models + JSON schema + encoder
  Storage/            // Writer, rotation, retention
  Pipe/               // Bounded queue, backpressure
  Metrics/            // Rate meters, heartbeat
  Captures/
    EventTap/         // CGEventTap wrapper
    Windows/          // NSWorkspace + CGWindowList join
    AXClient/         // Accessibility wrappers + hit-test + snapshots
    AXIndex/          // Optional BFS index + diffs
    BrowserBridge/    // Native messaging for extensions
  Dedup/              // Hover dedup + jitter filter
  Redact/             // Secure fields + window title regex
  CLIShared/          // Shared helpers for CLI
```

App targets:

* `OSLoggerApp` (AppKit menubar UI).
* `oslogger` (CLI using `ArgumentParser`).

---

## Step-by-Step Build Plan

### 1) Workspace and Targets

1. Create Xcode workspace with `LoggerCore` (SwiftPM), `OSLoggerApp` (AppKit), `oslogger` (Command-line Tool).
2. Add `.editorconfig`, `.swiftlint.yml`, `Makefile` with `make build test pkg`.

### 2) Config

3. Define `struct Config: Codable` matching YAML. Add defaults.
4. Load order: CLI flag → env → `~/Library/Application Support/OSLogger/config.yaml` → defaults.
5. Implement file watcher for live reload. Validate ranges.

### 3) Time and IDs

6. Implement `Clock.nowISO8601ms()`, `Clock.monotonic()`.
7. Generate `session_id` UUID v4. Optional event `id` counter.

### 4) Storage

8. Implement `EventWriterJSONL`:

   * open current file, append `JSONEncoder().encode(event) + "\n"`.
   * buffered writes with `fsync` every `write.fsync_interval_ms`.
9. Implement rotation by size and by day. Update symlink `current`.
10. Implement retention `max_files` LRU delete.
11. Provide `WriterProtocol` to allow `EventWriterSQLite` later.

### 5) Event Queue and Backpressure

12. Implement single-producer single-consumer queue (serial `DispatchQueue` is fine).
13. On overflow `backpressure.queue_max`, drop oldest **high-rate** classes (`mouse.move`, `scroll`) first.

### 6) Metrics and Heartbeat

14. `RateMeter` per `type` with 60-s EMA.
15. Emit `Heartbeat` every `heartbeat.period_sec`.

### 7) App and Window Tracking

16. Subscribe `NSWorkspace.shared.notificationCenter` for frontmost app changes.
17. Implement `WindowTracker`:

    * fetch `CGWindowListCopyWindowInfo` for on-screen windows of active app.
    * detect open/close/move/resize via diff.
18. Implement hit window lookup for pointer point.

### 8) Accessibility Permission

19. On start, call `AXIsProcessTrustedWithOptions` with prompt once if not trusted.
20. Expose `AccessibilityStatus` to UI and block capture until granted.

### 9) Event Tap

21. Create `CGEventTap` for mouse and keyboard on `kCGHIDEventTap`.
22. Map:

    * move → `mouse.move` (sampled at `sampling.mouse_hz`)
    * left/right/middle down/up → `mouse.click`
    * scroll wheel → `scroll` (coalesce at `sampling.scroll_hz`)
    * drag → `drag`
    * key down/up → `key.*` with key codes + modifiers only
23. Push into queue with `app` + `win` populated from `WindowTracker`.

### 10) AX Hit-Test and Hover

24. Build `AXClient`:

    * `func elementAtScreenPoint(_ p: CGPoint) -> AXUIElement?`
    * `func snapshot(_ el: AXUIElement, in win: WindowRef) -> UISnapshot?`
25. On sampled mouse move, hit-test. Use `Dedup` to emit `ui.hover` only on change or dwell.
26. Compute `ax_uid = hash(pid|role|identifier?|frame_center_rounded|label_hash)`.

### 11) Click Snapshot and Neighbors

27. On `mouse.click`:

    * hit-test target and build **full `UISnapshot`**.
    * if missing, set `ui:null` with `ui_unavailable_reason`.
28. Collect neighbors:

    * traverse parent and immediate siblings, filter `roles_whitelist`.
    * add items whose rect overlaps or within 300 px of pointer.
    * sort by distance and truncate to `neighbors.k`.

### 12) Focus and AX Change Notifications

29. Register `AXObserver` for:

    * `kAXFocusedUIElementChangedNotification` → emit `ui.focus` with snapshot.
    * `kAXValueChangedNotification`, `kAXUIElementDestroyedNotification`, `kAXWindowResizedNotification` → compute fingerprint diff and emit `ui.change` (throttled).

### 13) Optional Window Index (off by default)

30. On window activation, run BFS limited by `ui.index.*` to collect whitelisted roles → emit `ui.index` with `version++`.
31. On throttled structure change, compute `add/remove/update` vs cached map → emit `ui.index.diff`.

### 14) Redaction and Privacy

32. If window title matches any `redact.window_title_patterns`, set `title = "[REDACTED]"`.
33. For text inputs, if `AXSecure == true`, never read `AXValue`. Always set `text = null` on key events.
34. If `privacy.skip_identifiers`, set `identifier = null` and strip from `ax_uid` hash salt.

### 15) CLI

35. Build `oslogger` with subcommands:

    * `start`, `stop`, `status`
    * `tail --since 10m`
    * `export --from 2025-08-01 --to 2025-08-15 --out events.jsonl`
    * `summarize --from … --to …` → counts by `type`, hover→click conversion, % clicks with AX.
36. Implement file scanning across rotated files by timestamp bounds.

### 16) Menubar App (minimal, dev-focused)

37. NSStatusItem with Start/Stop, Pause/Resume, Status summary, Open Logs, Preferences, Troubleshooting, Quit.
38. Preferences bound to `Config`. Apply immediately.
39. Optional debug overlay: outline current hit-tested rect for verification (never persisted).

### 17) Tests — Unit

40. Keycode mapping, modifier encoding.
41. JSONL writer rotation/retention correctness.
42. Redaction rules and secure field handling.
43. AX snapshot builder with mocked AX APIs.
44. Hover dedup and jitter suppression.

### 18) Tests — Integration

45. Build a small Cocoa test app with known UI tree.
46. Drive scripted interactions via AX or AppleScript:

    * move pointer, hover dwells, clicks, focus changes.
47. Verify emitted events against golden JSONL fixtures.

### 19) Performance and Faults

48. 10-minute scripted scenario. Sample CPU and RSS. Assert CPU ≤5% idle, RAM ≤150 MB.
49. Stress 500 events/s. Verify backpressure drops only high-rate event types.
50. Revoke AX mid-run → auto-pause capture, surface error, no crash.
51. Simulate disk full → pause writes, keep last valid file intact.
52. Kill mid-write → file remains readable line-by-line on next start.

### 20) Packaging

53. Codesign with Hardened Runtime. Entitlement: `com.apple.security.files.user-selected.read-write`.
54. Create `.dmg` or `.pkg` with app, CLI, sample config.
55. Notarize. Ship checksums.

---

## AX Snapshot Details (implementation checklist)

* Attributes to read safely:

  * `AXRole`, `AXSubrole`, `AXRoleDescription`
  * `AXTitle`, `AXDescription`
  * `AXValue` (only for non-secure controls like sliders/steppers; never text fields)
  * `AXEnabled`, `AXFocused`, `AXSelected`, state-specific attrs (pressed, busy, required, hasPopup)
  * `AXFrame` (convert to screen; subtract window origin for `frame_window`)
  * `AXIdentifier` (optional)
  * `AXActionNames`
* Parent chain:

  * Repeatedly `AXParent` until window. For each parent, record role and index among siblings with same role.
  * Build `path` like `["AXWindow","AXGroup[1]","AXButton[0]"]`.
* Hash:

  * `ax_uid = SHA1(pid | role | identifier? | round(center.x,2),round(center.y,2) | labelHash)`

---

## Acceptance Gates (automate in CI)

* ≥90% of clicks in Safari, Finder, Notes resolve to a `UISnapshot` with correct `role` and `frame_screen`.
* Hover duplicate suppression ≥80% during steady cursor over the same element.
* Rotation, retention, and crash-safety verified.
* CPU and RAM caps satisfied in perf test.
* No Screen Recording prompts across flows.

---

## Minimal Public APIs (Swift)

```swift
protocol Writer {
  func write(_ evt: Event)
  func flush()
}

final class EventBus {
  func emit(_ evt: Event)
}

final class WindowTracker {
  var activeApp: AppRef { get }
  func window(at point: CGPoint) -> WindowRef?
  func currentWindows() -> [WindowRef]
}

final class AXClient {
  func element(atScreenPoint p: CGPoint) -> AXUIElement?
  func snapshot(of el: AXUIElement, in win: WindowRef) -> UISnapshot?
}

final class EventTap {
  func start()
  func stop()
}
```
