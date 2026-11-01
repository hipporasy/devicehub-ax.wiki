# Commands

```
ax <command> [options]
```

## Device

| Command | What it does |
|---|---|
| `ax doctor` | Checks Xcode, Accessibility access, Device Hub, its device windows and the booted simulators. Prints a fix for each failure. |
| `ax state` | Shows the device, its pose (`closed`, `unfolded` or `n/a`), its orientation, and each display with its size and whether it is on. |
| `ax pose closed\|partial\|open` | Presses Device Hub's pose button, then waits until the matching display is on: the outer display for `closed`, the inner one otherwise. |
| `ax rotate [N]` | Presses Rotate Right N times (default 1). It confirms each quarter turn before the next press, and presses once more if Device Hub ignores a press. |
| `ax screenshot PATH` | Captures the active display. A `.jpg` or `.jpeg` path writes JPEG at quality 0.95, and any other path writes PNG. Neither has an alpha channel. |
| `ax controls` | Lists Device Hub's buttons under the device. |
| `ax control LABEL` | Presses one of them, e.g. `Home`, `Screenshot` or `Record`. |

## App on the simulator

| Command | What it does |
|---|---|
| `ax screen` | Lists the elements on the device's screen, one per line: `role \| label \| identifier \| value \| flags`. Duplicates and unnamed containers are left out. |
| `ax tap LABEL` | Presses an element on the screen (see Matching below). |
| `ax wait LABEL` | Waits until an element is on the screen (default 10 s). With `--gone`, it waits until the element is no longer there. |
| `ax scroll [down\|up\|left\|right]` | Scrolls a list on the screen by a page, confirmed by the screen changing. `--pages N` scrolls N pages. `--to LABEL` keeps scrolling until LABEL is on the screen (at most 10 pages unless `--pages` says otherwise). It stops at the end of the list. On a screen with several lists it scrolls the first one that moves; `--in LABEL` picks the list. |
| `ax type TEXT` | Sets the text of a text field on the screen, then reads it back to confirm. `--into LABEL` picks the field by label, identifier or placeholder; without it, the field must be the only one on the screen or the focused one. `--append` adds to the text. It sets the value rather than pressing keys, so it cannot press Return; some fields, such as Safari's address bar, need an `ax tap` first to enter edit mode. |
| `ax action LABEL NAME` | Runs one of the element's custom actions, such as a row's swipe action (Delete, Pin) or an app icon's Edit mode. `ax screen` lists each element's actions. There is no long press: `AXShowMenu` does nothing on iOS elements. |

## Any app

| Command | What it does |
|---|---|
| `ax list` | Prints the whole accessibility tree: `role \| title \| description \| identifier \| help \| value selected enabled`. |
| `ax press LABEL` | Presses the first button or radio button with this label anywhere in the app. Use `--app` or `--pid` for apps other than Device Hub. |

## Options

| Option | Meaning |
|---|---|
| `--json` | Print one JSON object. See [[JSON Output and Exit Codes]]. |
| `--device UDID\|name` | The simulator to use. Default: `$AX_DEVICE`, then the only booted simulator, then the simulator in Device Hub's only device window. |
| `--timeout SECS` | How long to wait for an element or a state. Defaults: 2 s for `tap`, `control` and `press`; 10 s otherwise. |
| `--contains` | Match labels by case-insensitive substring instead of exactly. |
| `--role ROLES` | Only match these roles, separated by `\|`, e.g. `AXRadio` or `Button\|Radio`. |
| `--display WHICH` | `screenshot`: `active` (default), `inner`, `outer`, or a display id. |
| `--gone` | `wait`: wait until the element is not on the screen. |
| `--no-verify` | `pose` and `rotate`: return right after pressing, without waiting for the device. |
| `--to LABEL` | `scroll`: keep scrolling until this element is on the screen. |
| `--in LABEL` | `scroll`: the list to scroll, by its label or the label of something in it. |
| `--pages N` | `scroll`: pages to scroll (default 1; with `--to`, the most to try, default 10). |
| `--into LABEL` | `type`: the text field, by label, identifier or placeholder. |
| `--append` | `type`: add to the field's text instead of replacing it. |
| `--app NAME`, `--pid PID` | `list` and `press`: the app to read, by name, bundle identifier or process id. |

## Matching

`tap`, `wait`, `press` and `control` compare LABEL with each element's title, description, identifier and help text. The comparison is exact unless you pass `--contains`.

`tap` is stricter than `press`:

- It only looks at the device's screen, so an app's **Home** tab never clashes with Device Hub's **Home** button.
- Buttons, tabs, checkboxes and links win over static text with the same label.
- If two *different* elements still match, it fails with `ambiguous` and lists both, instead of pressing the first.
- It skips disabled elements, and fails with `disabled` if the only match is disabled.

## Examples

```bash
ax tap "Sign In"
ax tap Home --role AXRadio           # pick the tab when a button is also called Home
ax tap continue --contains           # "Continue", "Continue with Apple", ... must be unique
ax wait "Loading" --gone --timeout 30
ax scroll --to "Privacy & Security"   # bring an off-screen row into the tree
ax tap Search && ax type "wifi"       # fill a text field
ax action "Groceries" Delete          # a swipe action, without swiping
ax screenshot shots/inner.png --display inner
ax --device "iPhone Duo" state
AX_DEVICE=1657320D-E2D8-437C-BD9F-661AF3FF8302 ax pose open
```
