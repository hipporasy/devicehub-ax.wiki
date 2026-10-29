# Troubleshooting

Start with `ax doctor`. It prints a `fix:` for every failing check.

## "This terminal needs Accessibility access." (exit 3)

Open System Settings > Privacy & Security > Accessibility and turn on the app that runs `ax`. If it is already on but still fails after an update, turn it off and on again, or remove the app with **–** and add it back.

## "Device Hub has no visible device window." (exit 4)

Device Hub hides a window from the accessibility API when:

- the window is minimised,
- it is on another Space,
- the Mac is locked.

Run `open -a DeviceHub`, select the simulator in the sidebar, and keep the window on screen.

## "No Device Hub window shows iPhone Duo (UDID)." (exit 4)

`ax` finds the window for a simulator by the device selected in the window's sidebar. Select the simulator there. If the sidebar is hidden, `ax` falls back to matching the window title against the simulator's name.

## "DeviceHub is not answering accessibility requests." (exit 4)

Device Hub's accessibility interface sometimes stops answering, even while the app is idle. Quit Device Hub, reopen it, and boot the simulator again.

## "Nothing on the screen matched …" (exit 1)

- Read the `hint`: it lists the closest labels on the screen.
- Run `ax screen`. The label may be in the description rather than the title, or it may include more words ("Reading, 5 of 8 points").
- Use `--contains` for part of a label.
- Elements of a lazy list that are off screen are not in the tree until they scroll into view. `ax` cannot scroll.
- The screen may still be loading. Raise `--timeout`, or `ax wait` for something on it first.

## Elements missing right after a fold or unfold

Device Hub sometimes leaves part of the app out of its accessibility tree after the pose changes. In testing, the app's tab bar was missing after an unfold even though it was on screen. `ax tap` then reports `not_found`. Fold and unfold again (`ax pose closed && ax pose open`), and check with `ax screen` that the element is back.

## "N different elements match …" (exit 2)

Use the exact label, or add `--role`: `--role AXRadio` for a tab bar item, `--role AXButton` for a button.

## "Pressing … failed with AXError -25204." (exit 5)

-25204 is `kAXErrorCannotComplete`: Device Hub did not answer in time. When this happens and the screen changes anyway, `ax` counts the press as done (`"confirmed": "screen changed"`). If you still see this error, nothing changed, so it is safe to retry. Check with `ax screen` first.

## "Pressed Open, but the inner display did not turn on" (exit 5)

Run `ax state` to see which display is on. Make sure the Device Hub window is on screen and the device isn't busy booting.

## Black screenshots

The display you captured is off. `ax screenshot` warns about this. Use the default `--display active`, or change the pose first.

## "N simulators are booted." (exit 2)

Pass `--device <UDID>` or set `AX_DEVICE`. `ax state` and `xcrun simctl list devices booted` show the UDIDs.

## Labels changed after an Xcode update

`ax` presses Device Hub's buttons by their labels: Closed, Partially Open, Open, Rotate Right, Home. If an update renames them, `ax controls` shows the new names. Please open an issue.
