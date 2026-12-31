# PlaydiaEmu — A Bandai Playdia emulator written in Rust

<p align="center">
  <img src="res/logo-banner.png" alt="PlaydiaEmu" width="600">
</p>

<p align="center">
  <a href="https://aloysHF.github.io/PlaydiaEmu/"><img src="https://img.shields.io/badge/Website-PlaydiaEmu-E8553A?logo=githubpages&logoColor=white" alt="Website"></a>
  <a href="https://github.com/AloysHF/PlaydiaEmu/actions/workflows/ci.yml"><img src="https://github.com/AloysHF/PlaydiaEmu/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://git.libretro.com/libretro/playdiaemu/-/pipelines"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fgit.libretro.com%2Fapi%2Fv4%2Fprojects%2Flibretro%252Fplaydiaemu%2Fpipelines%3Fref%3Dmaster%26per_page%3D1&query=%24%5B0%5D.status&label=Pipeline%20Status&logo=gitlab&cacheSeconds=300" alt="Gitlab Pipeline Status" ></a>
  <a href="https://github.com/AloysHF/PlaydiaEmu/releases/latest"><img src="https://img.shields.io/github/v/release/AloysHF/PlaydiaEmu" alt="Release"></a>
  <a href="https://github.com/AloysHF/PlaydiaEmu/releases"><img src="https://img.shields.io/github/downloads/AloysHF/PlaydiaEmu/total" alt="Downloads"></a>
  <a href="https://sonarcloud.io/dashboard?id=AloysHF_PlaydiaEmu"><img src="https://sonarcloud.io/api/project_badges/measure?project=AloysHF_PlaydiaEmu&metric=alert_status" alt="Quality Gate Status"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-BSD%203--Clause-blue.svg" alt="License: BSD 3-Clause"></a>
  <a href="https://discord.gg/E4SQjXUkZy"><img src="https://img.shields.io/badge/Discord-Join%20Us-5865F2?logo=discord&logoColor=white" alt="Discord"></a>
  <a href="https://qm.qq.com/q/LAO7DKAWUC"><img src="https://img.shields.io/badge/QQ%E7%BE%A4-Join%20Us-12B7F5?logo=tencent-qq&logoColor=white" alt="QQ Group"></a>
</p>

Playdia is a 1990s Japanese interactive CD console from Bandai. Titles are
largely full-motion video driven by a CD-XA disc stream, with audio and video
decoded on a co-processor board. PlaydiaEmu is a Rust workspace that plays real
CDS-XA content through an HLE disc player with no BIOS required.

## Features

- **HLE disc player** — dual-track MODE2 CUE/BIN streaming (including Redump-style ZIP), F1/F2/F3 routing with F2 overflow and padding, and Green Book XA ADPCM audio (37800/18900 Hz → 44100 Hz stereo)
- **Interactive stream control** — finish embedded video before F2 jumps or button choices; held buttons select immediately, and choices time out to an F2 80 fallback (or default slot) after ~10 s
- **Native game video** — recovered AK8000 row/VLC decoding (27 rows of 4×4 transform blocks, run/level coefficients, macroblock DC prediction, separate Y/C quantizers) producing 248×216 XRGB8888 pictures at 4:3; invalid pictures preserve the previous frame
- **Save states** — disc identity + CRC envelope; version 6 stores the complete HLE playback state
- **Headless / inspect tooling** — deterministic `run_frame`, save states, sector/packet diagnostics, and PPM/PNG dumps without a window
- **Three frontends** — standalone `playdia-emu` window/CLI, libretro core for RetroArch, and a WebAssembly [EmulatorJS core](https://AloysHF.github.io/PlaydiaEmu/play.html) that runs disc images without uploading them
- **Cross-crate core** — platform-independent `playdiaemu-core` with no host I/O

## Quick Start

Requires [Rust](https://www.rust-lang.org/tools/install) (stable). Disc images are not included; supply legally obtained content separately.

```bash
cargo run --release -p playdiaemu -- path/to/game.cue --headless --frames 180
```

- **Desktop**: [Standalone Emulator](docs/Standalone-Emulator.md) — window and headless playback, keyboard controls, screenshots/PPM dumps, and all CLI options
- **RetroArch**: [RetroArch Core](docs/RetroArch-Core.md) — build, install, RetroPad mapping, features, and limitations
- **Browser**: [EmulatorJS Core](docs/EmulatorJS-Core.md) — online player, bundle contents, and self-hosting

## Documentation

- [Architecture](docs/Architecture.md) — crate structure
- [Game File Formats](docs/Game-File-Formats.md) — CDS-XA, F1/F2/F3 markers, and XA ADPCM
- [Game Compatibility](docs/Game-Compatibility.md) — detailed compatibility matrix
- [AK8000 Research](docs/AK8000-Research.md) and [AK8000 Corpus Validation](docs/AK8000-Corpus-Validation.md) — codec findings and validation
- [Standalone Emulator](docs/Standalone-Emulator.md), [RetroArch Core](docs/RetroArch-Core.md), [Tools](docs/Tools.md)
- Libretro cores: [Android](docs/Android-Libretro-Core.md), [iOS](docs/iOS-Libretro-Core.md), [PS Vita](docs/PSV-Libretro-Core.md), [Switch](docs/Switch-Libretro-Core.md), [EmulatorJS](docs/EmulatorJS-Core.md)
- [Release Process](docs/Release-Process.md) and [Contributing](docs/CONTRIBUTING.md)

## License

This project is licensed under the [BSD 3-Clause License](LICENSE).
