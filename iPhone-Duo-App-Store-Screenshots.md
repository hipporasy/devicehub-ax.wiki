# iPhone Duo App Store Screenshots

App Store Connect has a display type for the iPhone Duo's inner screen, `APP_IPHONE_DUO`. It takes 2853 x 2007 (landscape) or 2007 x 2853 (portrait) images, and it rejects images with an alpha channel.

Getting those from the simulator by hand has three traps:

1. `simctl` has no command to unfold the Duo.
2. `xcrun simctl io <udid> screenshot` captures the outer display unless you name the inner one. A display that is off captures as a black image.
3. Simulator screenshots are PNGs with an alpha channel.

`ax` handles all three.

## Script

```bash
#!/bin/zsh
set -e
mkdir -p shots

ax doctor > /dev/null
xcrun simctl status_bar booted override --time 9:41 --batteryState charged --batteryLevel 100

ax pose open
ax tap Home && ax wait "THIS WEEK" && ax screenshot shots/1-home.jpg
ax tap Activities && ax wait "START A SESSION" && ax screenshot shots/2-activities.jpg
ax tap Progress && ax wait "PAST 7 DAYS" && ax screenshot shots/3-progress.jpg

ax pose closed
ax screenshot shots/cover.jpg        # the outer display, 1398 x 2034

xcrun simctl status_bar booted clear
```

Replace the labels with your app's. `ax screen` lists them.

## Notes

- `ax pose open` returns once `devicectl` reports the inner display on, and then waits one more second, because a screenshot taken straight after an unfold can come out black.
- `ax screenshot` captures whichever display is active. Pass `--display inner` or `--display outer` to choose one. If that display is off, `ax` warns that the image is probably black.
- The inner display's orientation follows the device. If your shots come out sideways, run `ax rotate` and check `ax state`.
- Upload with Xcode, Transporter, or the App Store Connect API (for example the `asc` CLI), using display type `APP_IPHONE_DUO`.
