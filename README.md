# atlas-024-kontra

**Layer bank** · Layer samples across key and velocity ranges.

![Atlas 024 Layer bank CLAP editor with Velocity, Tune, Stack and Decay controls](docs/screenshot.png)

[More in Samplers and loops](https://github.com/offlineartisan/gedk-atlas#samplers-and-loops) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [DerpcatMusic/KONTRA](https://github.com/DerpcatMusic/KONTRA) (Apache-2.0) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Open-source Rust sampler aiming to load Kontakt & UVI/Falcon libraries

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-024-kontra/releases) page:

- **Linux (`x86_64`)**: `atlas-024-kontra-linux-x86_64.clap.tar.gz` — extract `atlas-024-kontra.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-024-kontra-macos-arm64.clap.tar.gz` — extract `atlas-024-kontra.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=24 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_024_kontra.so` to `atlas-024-kontra.clap`.
On macOS, package `target/release/libatlas_024_kontra.dylib` into `atlas-024-kontra.clap/Contents/MacOS/atlas-024-kontra`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
