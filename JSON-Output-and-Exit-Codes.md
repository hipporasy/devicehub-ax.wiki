# JSON Output and Exit Codes

## JSON

With `--json`, every command prints exactly one JSON object on stdout. Messages for people still go to stderr.

Success:

```json
{"ok": true, "pressed": {"role": "AXRadioButton", "label": "Progress", "identifier": "chart.bar.fill",
  "value": "1", "selected": true, "enabled": true, "pressable": true},
 "window": {"title": "iPhone Duo – iOS 27.1", "device": "1657320D-E2D8-437C-BD9F-661AF3FF8302"}}
```

Failure:

```json
{"ok": false, "error": "not_found",
 "message": "Nothing on the screen matched \"Start Readng\" within 2.0 s.",
 "hint": "Labels there include: \"Start Reading\", \"Start Focus\", ...",
 "candidates": ["Start Reading", "Start Focus", "..."]}
```

`candidates` lists the closest labels on the screen, best match first. An `ambiguous` failure carries `matches` instead: the different elements the label matched.

### Fields by command

| Command | Fields |
|---|---|
| `doctor` | `version`, `checks`: `[{name, ok, detail, fix}]`. `ok` is false when any check fails. |
| `state` | `device` `{udid, name, runtime}`, `foldable`, `pose`, `orientation`, `displays`, `activeDisplay`, `window` |
| `pose` | `pose`, `verified`, `device`, `activeDisplay` |
| `rotate` | `turns`, `verified`, `orientation`, `activeDisplay` |
| `screenshot` | `path`, `width`, `height`, `display`, `device`, and `warning` when the display is off |
| `tap`, `press`, `control` | `pressed` (the element), `window`, and `confirmed: "screen changed"` when only the screen change confirmed the press |
| `wait` | `found` (the element), or `gone: true` |
| `screen` | `window`, `elements` |
| `controls` | `window`, `controls` (labels) |
| `list` | `elements`, each with `depth`, `title`, `description` and `help` as well |

A display looks like this:

```json
{"id": 3, "uniqueId": "3B7EAEC7-...", "position": "inner", "primary": false, "active": true,
 "backlight": "activeOn", "width": 2007, "height": 2853, "orientation": "rot270"}
```

`position` is `outer` or `inner` on a foldable device, and `main` otherwise.

## Exit codes

| Code | `error` values | What to do |
|---|---|---|
| 0 | | Nothing. The action is done and confirmed. |
| 1 | `not_found` | Use a label from `candidates`, or run `ax screen`. |
| 2 | `usage`, `ambiguous`, `ambiguous_device`, `ambiguous_window`, `unknown_device`, `unknown_display` | Fix the command: use an exact label, add `--role` or `--device`. |
| 3 | `accessibility_denied` | Grant the terminal Accessibility access. |
| 4 | `app_not_running`, `app_not_responding`, `no_device_window`, `no_booted_simulator` | Open Device Hub, show the device's window, or boot the simulator. |
| 5 | `pose_not_confirmed`, `rotation_not_confirmed`, `press_failed`, `disabled`, `still_present` | The action did not take effect. Check with `ax state` or `ax screen` before retrying. |
| 6 | `simulator_tool_failed` | `simctl` or `devicectl` failed. Read `message`. |

## Scripting with exit codes

```bash
ax tap "Continue" --json > result.json
case $? in
  0) echo "pressed" ;;
  1) jq -r '.candidates[]' result.json ;;   # labels to try instead
  3) echo "grant Accessibility access first" ;;
  *) jq -r '.message, .hint' result.json ;;
esac
```
