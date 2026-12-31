# Architecture

PlaydiaEmu drives a single platform-independent HLE `DiscPlayer` from the
standalone frontend and the libretro core (no BIOS). Sector layout, video
markers, and codec notes live in [Game File Formats](Game-File-Formats.md).

## Crate Structure

```
crates/
├── playdiaemu-core/            # Platform-independent HLE engine (library)
│   └── src/
│       ├── lib.rs              # Crate root
│       ├── player.rs           # HLE DiscPlayer (Track 2 stream)
│       ├── cd.rs               # Disc image / CUE/BIN helpers
│       ├── content.rs          # Disc load (CUE/BIN, ZIP, raw/cooked) + demux types
│       ├── audio.rs            # XA ADPCM decode + resample
│       ├── video.rs            # F1 packet assembly / presentation path
│       ├── video/
│       │   ├── ak8000.rs       # Native AK8000 entropy / pixel decode
│       │   └── structure.rs    # Picture header, row markers, F1/F2 fragments
│       ├── bitstream.rs        # Bit reader
│       ├── ac_tables.rs        # Coefficient / VLC tables
│       ├── input.rs            # Button state
│       └── state.rs            # Save-state envelope
├── playdiaemu/                 # Standalone binary (→ playdia-emu)
│   └── src/
│       ├── main.rs             # Window + CLI (window / --headless)
│       ├── keyboard.rs         # Default keys + --remap
│       ├── gamepad.rs          # Physical gamepad (gilrs)
│       └── gamepad_overlay.rs  # On-screen button overlay
├── playdiaemu-libretro/        # libretro cdylib (→ playdiaemu_libretro.{dll,so,dylib})
│   ├── playdiaemu_libretro.info
│   └── src/
│       ├── lib.rs              # C ABI entry + core state
│       ├── api.rs              # retro_* implementation
│       ├── callbacks.rs        # Frontend callback storage
│       ├── constants.rs        # Timing, device IDs, performance level
│       ├── logger.rs           # log → RetroArch log bridge
│       └── types.rs            # libretro C types
└── playdiaemu-tools/           # Inspector and research utilities
    └── src/bin/
        ├── playdia_inspect.rs  # Sector / F1–F3 / audio counts
        ├── playdia_scan.rs     # Research scan helper
        └── playdia_frame.rs    # Decode one packet or --check-all
```
