# devicehub-ax

`ax` folds, rotates and taps the **iPhone Duo simulator** from the command line. It drives Xcode 27's **Device Hub**, and the app running on the simulator, through the macOS accessibility API.

```bash
ax doctor                    # check access, Device Hub and the booted simulator
ax pose open                 # unfold the Duo; returns once the inner display is on
ax tap Progress              # press an element of the app by its label
ax wait "PAST 7 DAYS"        # wait for the next screen
ax screenshot progress.jpg   # the active display, ready for App Store Connect
```

## Why it exists

Xcode 27 replaced Simulator.app with Device Hub. Some simulator controls exist only as buttons in Device Hub's window:

- `simctl` and `devicectl` have no command for the iPhone Duo's poses (Closed, Partially Open, Open).
- Tools that inject touches, such as AXe and idb, land on the Duo's outer screen, even when the device is open.

`ax` presses those buttons, and the app's own elements, the same way VoiceOver does. It then checks with `devicectl` that the device really changed.

## What makes it different

- **No private frameworks.** It uses only the accessibility API, `simctl` and `devicectl`, so an Xcode update is less likely to break it.
- **Confirmed actions.** `pose` and `rotate` wait until the device reports the new state. A tap that Device Hub leaves unanswered is checked against the screen.
- **Made for agents.** Every command takes `--json`. Each kind of failure has its own exit code and hint, and a failed `tap` lists the closest labels on the screen.

## Pages

- [[Installation]]
- [[Commands]]
- [[JSON Output and Exit Codes]]
- [[iPhone Duo App Store Screenshots]]
- [[Using ax with AI Agents]]
- [[Troubleshooting]]
- [[How It Works]]
- [[Comparison]]
