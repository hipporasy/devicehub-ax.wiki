# Installation

`ax` needs macOS 13 or later and Xcode 27.1 or later with Device Hub. It is tested with Xcode 27.1 on macOS 27.

## Download the binary

The release zip holds one universal binary (Apple silicon and Intel):

```bash
curl -fL -o ax.zip https://github.com/hipporasy/devicehub-ax/releases/latest/download/ax-macos-universal.zip
unzip -o ax.zip
mkdir -p ~/.local/bin && mv ax ~/.local/bin/   # or /usr/local/bin, or anywhere on PATH
ax --version
```

The binary is ad-hoc signed, not notarized. A download made with `curl` is not quarantined. A copy saved from a browser is, so clear the flag once:

```bash
xattr -d com.apple.quarantine ax
```

## Build from source

You need Swift 5.9 or later; Xcode's toolchain is fine.

```bash
git clone https://github.com/hipporasy/devicehub-ax.git
cd devicehub-ax
swift build -c release
cp .build/release/ax ~/.local/bin/
```

## Give your terminal Accessibility access

`ax` reads and presses other apps' controls, so macOS asks for permission. Open System Settings > Privacy & Security > Accessibility and turn on the app you run `ax` from: Terminal, iTerm, Ghostty, or your editor. `ax` asks for it the first time it runs.

## Check the setup

```bash
ax doctor
```

```
ok   xcode: Xcode 27.1 Build version 27A9275
ok   accessibility: granted
ok   devicehub: running, pid 37072
ok   windows: iPhone Duo – iOS 27.1 [1657320D-E2D8-437C-BD9F-661AF3FF8302]
ok   simulators: iPhone Duo iOS 27.1 1657320D-E2D8-437C-BD9F-661AF3FF8302
```

Each failing check prints a `fix:` line. See [[Troubleshooting]].

## Agent skill

For Claude Code, Codex and other agents that read skills:

```bash
npx skills add hipporasy/devicehub-ax
```

See [[Using ax with AI Agents]].
