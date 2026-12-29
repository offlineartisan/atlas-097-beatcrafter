# atlas-097-beatcrafter

**Scatter drums** · Vary beat timing, omissions and probability.

![Atlas 097 Scatter drums CLAP editor with Density, Ghost, Swing and Seed controls](docs/screenshot.png)

[More in Drums and beats](https://github.com/offlineartisan/gedk-atlas#drums-and-beats) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [innermost47/beatcrafter](https://github.com/innermost47/beatcrafter) (MIT) as a real-time stereo CLAP plugin (Sampler / MIDI / Utility) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — Live MIDI drum pattern generator

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-097-beatcrafter/releases) page:

- **Linux (`x86_64`)**: `atlas-097-beatcrafter-linux-x86_64.clap.tar.gz` — extract `atlas-097-beatcrafter.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-097-beatcrafter-macos-arm64.clap.tar.gz` — extract `atlas-097-beatcrafter.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=97 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_097_beatcrafter.so` to `atlas-097-beatcrafter.clap`.
On macOS, package `target/release/libatlas_097_beatcrafter.dylib` into `atlas-097-beatcrafter.clap/Contents/MacOS/atlas-097-beatcrafter`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
