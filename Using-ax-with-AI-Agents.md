# Using ax with AI Agents

`ax` is built for coding agents such as Claude Code and Codex:

- **One JSON object per command** (`--json`), with `ok`, `error`, `message` and `hint`.
- **Exit codes that say what went wrong** (see [[JSON Output and Exit Codes]]).
- **No guessing.** If a label matches two different elements, or several simulators could be meant, `ax` stops and says so instead of picking one.
- **Self-correcting failures.** A failed `tap` lists the closest labels on the screen, so the agent's next try is usually right.
- **Confirmed actions.** A `0` exit means the device changed, not just that a button was pressed.

## Install the skill

```bash
npx skills add hipporasy/devicehub-ax
```

This installs `skills/ax/SKILL.md`, which tells the agent when to use `ax`, how to install it, and what to do with each failure. The repo's `AGENTS.md` has the full guide.

## The loop

```bash
ax screen                     # 1. read the screen
ax tap "Continue"             # 2. act
ax wait "Welcome"             # 3. wait for the result
ax screenshot step.png        # 4. look at it
```

Tell the agent to read labels from `ax screen` rather than guess them.

## Accessibility access

An agent cannot grant Accessibility access to itself. When `ax` exits with code 3 (`accessibility_denied`), the agent should stop and ask the user to enable their terminal in System Settings > Privacy & Security > Accessibility. It should not try to get around the permission.

## Several simulators

Agents often boot more than one simulator. `ax` picks one in this order:

1. `--device`
2. `AX_DEVICE`
3. the only booted simulator
4. the simulator in Device Hub's only device window

Otherwise it fails with `ambiguous_device` and lists the booted simulators. Running `export AX_DEVICE=<UDID>` once at the start of a session avoids passing `--device` to every command.

## What agents should not use ax for

- **Swipes, scrolling, long presses and typing.** `ax tap` performs the accessibility press; it does not inject touches. Use a launch argument or test fixture to put the app in the right state, or a touch-injection tool on the folded (outer) screen.
- **Apps on real devices.** `ax` works with simulators shown in Device Hub only.
