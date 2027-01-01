# Standalone Emulator

This guide covers building and running the standalone `playdia-emu` binary,
loading discs, keyboard controls, headless mode, frame dumps, and all
command-line options.

## Supported Platforms

Release CI builds the standalone `playdia-emu` binary for the targets below
(see [Release Process](Release-Process.md)). Android / iOS / webOS receive
libretro cores only, not standalone binaries.

| Platform | Architecture | Status |
|----------|-------------|--------|
| Windows | x86_64 | Primary development; built in release CI |
| Linux | x86_64 | Built in release CI |
| Linux | aarch64 | Built in release CI |
| macOS | x86_64 | Built in release CI |
| macOS | aarch64 | Built in release CI |
| Android / iOS / webOS | — | Libretro only (no standalone binary) |

## Installation

Build from source:

```powershell
cargo build --release -p playdiaemu
```

The binary is produced at `target/release/playdia-emu.exe` (`.exe` on Windows).

## GUI launcher

Starting `playdia-emu` with **no arguments** opens a launcher window instead of
printing a CLI error. It lets you pick a `.cue`, `.zip`, `.bin`, or `.iso` disc
image and spawns the same executable with explicit CLI arguments. Dropping a
file sets the disc. The HLE disc player needs no BIOS, firmware, or system
directory, so the launcher asks for none.

The launcher shows the equivalent command line (`playdia-emu.exe …`) live as
you edit the form, with a copy button for pasting into a terminal. An optional
extra-arguments field appends additional CLI flags (for example `--fullscreen`)
to both the preview and the launched process. The `添加参数` list is generated
from the real `playdia-emu` CLI definition, so every available option is listed
with its Chinese description, value placeholder and default; clicking an entry
inserts it. Typing `--` shows matching completions, and the field checks the
input live: unknown options, missing values, options already set by the form,
duplicates and stray positional arguments are reported and block launching
until fixed.

Passing **any** argument — including `--help`, `--version`, a disc path, or a
headless or screenshot flag — bypasses the launcher and keeps the command-line
behaviour described below. The launcher remembers the last disc image and
recent discs in the platform config directory (`%APPDATA%\playdiaemu` on
Windows, `~/Library/Application Support/playdiaemu` on macOS,
`$XDG_CONFIG_HOME/playdiaemu` or `~/.config/playdiaemu` on Linux). Child output
goes to `%TEMP%\playdiaemu-last-launch.log` and its tail is shown if the
emulator exits with an error. When started by double-click on Windows, the
short-lived console window is hidden; a terminal you opened yourself stays
open.

The launcher UI lives in the shared [`emu-shell`](https://github.com/AloysHF/emu-shell)
crate so future emulator projects can reuse the same shell instead of copying
the window code.

## Synopsis

```text
playdia-emu [OPTIONS] DISC
```

There are no subcommands. With a disc path and no `--headless`, the windowed
HLE player opens. `--headless` runs the HLE disc player without a window.
`-S/--screenshot` always runs headless for `--screenshot-frames` and exits.

## HLE disc player (recommended, no BIOS)

```powershell
cargo run --release -p playdiaemu -- path\to\game.cue --headless --frames 180
```

### HLE options

| Option | Default | Description |
|---|---|---|
| `<DISC>` | *required* | Path to `.cue` (preferred) or raw `.bin`/`.iso` |
| `--headless` | off | Run without opening a window |
| `--frames N` | `180` | Host frames to run in headless mode (30 frames advance 75 CD sectors) |
| `-S, --screenshot PATH` | — | Take a screenshot after N frames and exit (PNG); implies headless |
| `--screenshot-frames N` | `30` | Frames before the screenshot (overrides `--frames` when `-S` is set) |
| `--dump-every N` | — | Periodic PPM dumps every N decoded frames |
| `--dump-dir DIR` | `tmp/out` | Directory for periodic dumps |
| `--press-at FRAME:BUTTON` | — | Hold a button for a few frames starting at FRAME; repeat for multiple inputs. Buttons: `up`, `down`, `left`, `right`, `a`, `b`, `start` |

The HLE player follows F2 scene jumps and pauses at F2 button choices until a
mapped button is held. Selection uses the held state (not only the press edge),
so holding a key through a menu that just opened still works. Choices time out
after about 10 seconds to the F2 80 timeout destination, or the Start/default
slot when none is set. `--press-at FRAME:BUTTON` keeps the button held for a
few frames after FRAME. CUE/BIN images provide the full-disc addresses needed
for these jumps. Quiz/score semantics beyond timeout are still incomplete.
The default decoder reconstructs a native 248×216 XRGB8888 framebuffer,
retaining eight bits per color channel. The window frontend presents it at the
provisional 4:3 display aspect. It validates all 27 rows before presenting a picture. Unknown
codes or damaged packets retain the previous frame. Rare VLC entries and
hardware transform/color rounding still need validation.

Example: `playdia-emu game.cue --headless --frames 180 --press-at 122:a`.
Frame numbers start at zero. Use a frame after a choice prompt appears; the
`waiting=true` field in the progress output marks that state.

Screenshot-only (30 frames by default):

```powershell
playdia-emu game.cue -S preview.png --screenshot-frames 60
```

PNG screenshots use the same 288×216 4:3 presentation geometry as the window.
Diagnostic PPM dumps retain the native 248×216 framebuffer.

Example with a local disc path (do not commit discs):

```powershell
cargo run --release -p playdiaemu -- `
  "path\to\game.cue" `
  --headless --frames 90
```

## Window frontend

```powershell
cargo run --release -p playdiaemu -- path\to\game.cue
```

### Window options

| Option | Default | Description |
|---|---|---|
| `<DISC>` | *required* | Path to `.cue` (preferred) or raw `.bin`/`.iso` |
| `-s, --scale N` | `1` | Window scale factor (4:3 presentation is 288×216, 1–8) |
| `-f, --fullscreen` | off | Borderless fullscreen |
| `--fps N` | `30` | Target FPS |
| `-v, --volume N` | `100` | Master audio volume (0–100; `0` disables audio) |
| `--remap BUTTON:KEY` | — | Remap a button (repeatable). Buttons: `up`, `down`, `left`, `right`, `a`, `b`, `start`, `select` |
| `--swap-ab` | off | Swap emulated A and B |
| `--no-gamepad` | off | Disable physical gamepad input (keyboard remains available) |
| `--show-gamepad` | off | Draw button-state overlay on the game frame |
| `--debug-logging` | off | Enable emulator debug logging (default filter `info`) |

Window mode runs until the window is closed (or Esc / end of disc). `--frames`
and `--screenshot` apply only to the headless path.

### Key mappings

| Key | Button |
|-----|--------|
| Arrow Up/Down/Left/Right | D-pad |
| Z | A |
| X | B |
| Enter | Start |
| Right Shift | Select |
| Escape | Exit |

Use `--remap` to replace a binding (for example `--remap a:space`). Escape is reserved for exit.

## Audio Output

XA ADPCM is decoded and resampled to 44100 Hz stereo. The window frontend
plays audio through the default host sink; use `-v 0` to disable it.

## Logging

Both binaries use `env_logger`. Default filter is `info`. Pass
`--debug-logging` to use `debug` instead, or set `RUST_LOG` to override:

```powershell
playdia-emu game.cue --debug-logging
$env:RUST_LOG="debug"
cargo run --release -p playdiaemu -- path\to\game.cue --headless --frames 30
```
