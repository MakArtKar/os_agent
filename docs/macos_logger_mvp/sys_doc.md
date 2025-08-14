# macOS OS-Agent Logger MVP

## Goal

Log user–OS interaction as structured data only. Enable training of an OS agent without screenshots or video.

## Scope

* Platform: macOS 13+ on Apple Silicon and Intel.
* Events:

  * Mouse: move, click, scroll, drag.
  * Keyboard: key down/up. Never text.
  * App/window: focus switch, open/close, move/resize, minimize, fullscreen.
  * UI: Accessibility (AX) snapshots on hover, focus, and click.
  * Browser: DOM element snapshot via WebExtension.
* Storage: local JSONL with rotation. Optional SQLite WAL.
* Controls: menubar toggle and CLI.
* Config: YAML/JSON.

## Out of Scope

Screenshots, video, image hashes, OCR, VLM, and network sync.

## Permissions

Accessibility (AX) only. No Screen Recording.

## Deliverables

Source, CLI binary, menubar app, config sample, tests, README, data dictionary.

## Event Model (JSONL)

One event per line.

```json
{
  "ts": "2025-08-14T12:34:56.789Z",
  "type": "mouse.click",
  "session_id": "uuid4",
  "app": {"bundle_id":"com.apple.Safari","name":"Safari","pid":1234},
  "win": {"id":42,"title":"Example","space":1,"layer":0,"bounds":{"x":0,"y":23,"w":800,"h":600}},
  "pointer": {"x":1404,"y":312},
  "ui": {
    "role":"AXButton",
    "subrole":null,
    "role_description":"button",
    "label":"Sign In",
    "description":null,
    "value":null,
    "state":{"enabled":true,"focused":false,"selected":false,"checked":false,"pressed":false,"busy":false,"required":false,"has_popup":false},
    "frame_screen":{"x":120,"y":200,"w":88,"h":28},
    "frame_window":{"x":120,"y":177,"w":88,"h":28},
    "identifier":"signin_btn",
    "actions":["press"],
    "index_in_parent":0,
    "path":["AXWindow","AXGroup[1]","AXButton[0]"],
    "ax_uid":"hash(pid|role|identifier|frame|label)"
  },
  "neighbors":[{"role":"AXTextField","label":"Email","frame_screen":{"x":120,"y":150,"w":240,"h":24}}],
  "browser": null,
  "input": {"button":0,"modifiers":["cmd"],"repeat":false},
  "privacy":{"masked_fields":[]},
  "meta":{"logger_version":"0.3.0","host":"Darwin-23.5.0"}
}
```

### Minimal schemas

* `ui.hover`

```json
{ "ts":"...", "type":"ui.hover",
  "app":{...}, "win":{...}, "pointer":{"x":1404,"y":312},
  "ui":{"role":"AXButton","label":"Sign In","frame_screen":{"x":120,"y":200,"w":88,"h":28},
        "identifier":null,"ax_uid":"...", "path_hash":"..."}
}
```

* `ui.focus`

```json
{ "ts":"...", "type":"ui.focus",
  "app":{...}, "win":{...},
  "ui":{"role":"AXTextField","label":"Search",
        "frame_screen":{"x":40,"y":80,"w":220,"h":24},
        "state":{"focused":true,"enabled":true},
        "identifier":"search_field","ax_uid":"..."}
}
```

* `ui.change` (diff)

```json
{ "ts":"...", "type":"ui.change", "win":{...}, "ax_uid":"...",
  "diff":{"frame_screen":{"from":{"x":120,"y":200,"w":88,"h":28},"to":{"x":120,"y":240,"w":88,"h":28}},
          "state":{"pressed":{"from":false,"to":true}}}
}
```

* Keyboard

```json
{ "ts":"...", "type":"key.down", "app":{...}, "win":{...},
  "input":{"key_code":0,"key_name":"A","modifiers":["shift"]}, "text":null }
```

* Browser click

```json
{ "ts":"...", "type":"browser.click",
  "browser":{"url":"https://example.com/login",
    "element":{"role":"button","name":"Sign In","tag":"button",
               "aria":{"pressed":false,"disabled":false,"haspopup":false},
               "rect_viewport":{"x":112,"y":384,"w":88,"h":28},
               "css_selector":"form#auth button[type=submit]"}}
}
```

## Delta Policy

* Hover: sample hit-test ≤15 Hz. Emit only when hit-tested `ax_uid` changes or after ≥150 ms dwell. Suppress repeats if `label` and `frame` unchanged (tolerate ≤2 px jitter).
* Focus: emit when focused `ax_uid` changes or a state flag toggles.
* Click: always emit a full snapshot plus up to `k` neighbors. Neighbors are nearby interactives by overlap or distance.
* AX change notifications: throttle ≤1 Hz per window. Emit `ui.change` only when a cached fingerprint differs.
* Optional window index:

  * Emit `ui.index` once on window activation.
  * Then emit `ui.index.diff` deltas only.
  * Disabled by default.

## Optional Window Index (bounded)

* Trigger: active-window change and throttled AX structure changes.
* Traverse: BFS with role whitelist (buttons, text fields, checkboxes, radios, links, popups, combos, sliders, tabs, menu items).
* Limits: `max_nodes`, `depth_limit`, `time_budget_ms`. Set `truncated:true` on budget hit.
* Never capture values or free text.

```json
{ "ts":"...", "type":"ui.index",
  "app":{...}, "win":{"id":42,"version":5},
  "nodes":[{"ax_uid":"...","role":"AXButton","label":"Sign In","frame_screen":{"x":120,"y":200,"w":88,"h":28}}],
  "truncated":false
}
```

```json
{ "ts":"...", "type":"ui.index.diff", "win":{"id":42,"from":5,"to":6},
  "add":[{"ax_uid":"...","role":"AXButton","label":"Retry","frame_screen":{"x":140,"y":240,"w":88,"h":28}}],
  "remove":["axuid123"], "update":[{"ax_uid":"...","label":"Continue"}]
}
```

## Functional Requirements

* Deterministic ordering within process. Map monotonic time to UTC wall time.
* Mouse move sampling ≤30 Hz. Scroll coalesced at 60 Hz.
* AX hit-test on clicks and throttled on hover. Join to window via PID and bounds.
* Backpressure: bounded queue. Drop oldest high-rate events first.
* Rotation: new file per day and per size. Keep N files.
* Heartbeat every 10 s with event rates and queue depth.

## Non-Functional

CPU ≤5% idle. RAM ≤150 MB. No network IO. Crash-safe writes. UTC ISO-8601 ms timestamps.

## Privacy and Safety

* Never store typed text. Only key codes and modifiers.
* Skip AX data for secure and password fields.
* Redact window titles by regex list.
* Browser path: do not log input values or innerText. Only role, name, rect, selector, ARIA flags.
* One-click pause via menubar or hotkey.

## Interfaces

* Menubar: start/stop, permission status, event rate, last file path.
* CLI:

  * `oslogger start|stop|status`
  * `oslogger tail --since 5m`
  * `oslogger export --from 2025-08-01 --to 2025-08-14 --out events.jsonl`

## Config (example)

```yaml
storage:
  dir: ~/OSAgent/logs
  max_bytes_per_file: 100000000
  max_files: 30
sampling:
  mouse_hz: 15
  scroll_hz: 60
hover:
  dwell_ms: 150
  jitter_px: 2
neighbors:
  k: 6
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
  window_title_patterns: ["^New Private Window", ".*Password.*"]
```

## Tech Outline

Input: `CGEventTap` for mouse and keyboard.
Windows/apps: `NSWorkspace` notifications, `CGWindowListCopyWindowInfo`.
UI: AX (`AXUIElementCopyElementAtPosition`, `CopyAttributeValue`, `CopyActionNames`).
Browser: WebExtension content script.
Storage: JSONL append with fsync or SQLite WAL.

## Steps

1. Project bootstrap and config.
2. Event tap with sampling and queue.
3. Window/App tracking join.
4. AX trust flow. Hit-test. UI snapshot builder.
5. Browser extension and bridge.
6. Writer with rotation.
7. Privacy filters and redaction.
8. Menubar and CLI.
9. Metrics and heartbeat.
10. Tests and fixtures. Packaging.

## Acceptance Criteria

* Runs after granting AX. No Screen Recording prompts.
* ≥90% of clicks in standard apps resolve to a correct AX element with role and frame.
* Hover events emit only on change or dwell. Focus events on focus change.
* Clicks always include full snapshot and up to `k` neighbors.
* Optional window index emits baseline and diffs only when enabled.
* Keyboard logs key codes only.
* Rotation works. Files valid after simulated crash.
* CPU and RAM budgets met in a 10-minute scripted session.
* Redaction hides secure fields and configured title patterns.
* `oslogger status` shows rates. `tail` streams lines.

## Data Dictionary (excerpt)

* `type`: enum (`mouse.move`, `mouse.click`, `scroll`, `drag`, `key.down`, `key.up`, `app.switch`, `win.move`, `win.resize`, `win.open`, `win.close`, `ui.hover`, `ui.focus`, `ui.change`, `ui.index`, `ui.index.diff`, `browser.click`).
* `ui.role|subrole|role_description`: strings from AX.
* `ui.label|description|value`: strings or null.
* `ui.state.*`: booleans.
* `ui.frame_screen|frame_window`: rects.
* `ui.identifier`: string or null.
* `ui.actions`: string array.
* `ui.path`: array of ancestors with indices.
* `ui.ax_uid`: stable hash of element identity.
* `neighbors`: array of nearby interactives `{role,label,frame_screen}`.
* `browser.element.*`: role, name, tag, rect, selector, ARIA flags.
