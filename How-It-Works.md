# How It Works

## Device Hub's accessibility tree

Device Hub is a SwiftUI app, so its window is visible to the macOS accessibility API. The same window also carries the accessibility tree of the app running on the simulator:

```
AXWindow "iPhone Duo – iOS 27.1"
  AXOutline "Sidebar"
    AXRow (selected)  → identifier TableRow.Device.<UDID>
  AXGroup                          ← the device group
    AXButton "Home" / "Screenshot" / "Record" / "Rotate Right"
    AXButton "Closed" / "Partially Open" / "Open"
    AXGroup                        ← the device's screen
      AXButton "Start Reading"
      AXRadioButton "Home", "Activities", ...
```

`ax` finds the group that holds the **Screenshot** button. That group's buttons are Device Hub's controls (`ax controls`), and its other children are the device's screen (`ax screen`, `ax tap`). The selected sidebar row gives the window's simulator UDID, which is how `--device` picks a window.

Device Hub reports its process id as -1 to `NSWorkspace`, so `ax` finds the `DeviceHub` process in the process table instead.

## Pressing

`ax` calls `AXUIElementPerformAction(element, kAXPressAction)`, the same action VoiceOver uses. Device Hub forwards it to the element in the simulator. That is why it reaches the Duo's inner screen, where synthesized touches land on the outer one.

A press can come back with `kAXErrorCannotComplete` even though it worked, when the app starts changing screens before Device Hub answers. `ax` then compares the screen with what it was before the press, and only reports a failure if nothing changed.

## Confirming poses and rotation

After pressing a pose button, `ax` polls

```
xcrun devicectl device info displays --device <UDID> --json-output -
```

until the expected display is `active` with backlight `activeOn`: the outer (primary) display for `closed`, the inner one for `partial` and `open`. `rotate` polls the device orientation from the same call.

devicectl reports no hinge angle, so `partial` and `open` cannot be told apart.

## Screenshots

`ax screenshot` takes the active display's id from devicectl and runs `xcrun simctl io <UDID> screenshot --display=<id>`. It then redraws the image into an opaque bitmap with ImageIO, which removes the alpha channel, and writes it as JPEG or PNG.

## What it does not use

`ax` uses no private frameworks, no HID event injection, and no code running inside the simulator. Everything goes through the public accessibility API, `simctl` and `devicectl`. The trade-off is that Device Hub must be running with the device's window on screen.
