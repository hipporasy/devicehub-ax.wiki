# Comparison

Several open-source tools script the iPhone Duo simulator. They take two approaches:

- **Accessibility:** press Device Hub's own buttons, as a person would. This uses public APIs only, but Device Hub must be running with the device's window on screen.
- **HID events:** send the simulator the same hinge and orientation events Device Hub sends, from a helper running inside the simulator. Device Hub's window is not needed, but these are private, undocumented interfaces that an Xcode update can break.

The descriptions of other tools below come from their READMEs as of October 2026. Check each project for its current state.

## ax (this project)

- **Approach:** accessibility, plus `simctl` and `devicectl` to confirm state.
- **Strengths:**
  - Every action is confirmed.
  - `--json` on every command, with an exit code for each kind of failure.
  - A failed tap suggests the closest labels.
  - It refuses ambiguous labels and ambiguous simulators instead of guessing.
  - Screenshots come out with no alpha channel, ready for App Store Connect.
- **Limits:** no swipes, scrolling or typing. It cannot tell Partially Open from Open.

## [devicehubctl](https://github.com/ChrisThoma/devicehubctl)

- **Approach:** accessibility, like `ax`.
- **Strengths:**
  - It opens a Device Hub window for a simulator when none shows it.
  - A lock file lets several agents take turns.
  - It recovers screen trees that Device Hub leaves empty.
  - It has an agent skill.
- **Limits:** its README lists no typing, no gestures and no coordinates.

## [duoctl](https://github.com/skarol/duoctl)

- **Approach:** HID events from a helper inside the simulator.
- **Strengths:**
  - It can set any hinge angle and animate the fold.
  - It can tap, long-press and swipe on the inner screen.
  - It reads state back as JSON.
  - It installs with Homebrew and has an agent skill.
- **Limits:** private interfaces. Its README says Device Hub's own hinge slider doesn't follow the changes it makes.

## [hinge](https://github.com/artemnovichkov/hinge)

- **Approach:** HID events from a helper started with `simctl spawn`.
- **Strengths:** it sets, reads back and sweeps the hinge angle.
- **Limits:** it controls the hinge only, through a private protocol.

## [duo-fold-control](https://github.com/tosbaha/duo-fold-control)

- **Approach:** sends the hinge event directly, and adds a bridge for XCTest UI tests.
- **Strengths:** it can change the fold in the middle of a UI test, and Device Hub does not need to be running.

## Which to use

- **Agents and scripts that tap through an app, on Xcode versions you don't control:** `ax` or devicehubctl. They use public APIs and need Device Hub's window on screen.
- **Swipes or exact hinge angles on the inner screen:** duoctl or hinge.
- **Folding inside XCTest:** duo-fold-control.
