# atlas-030-drowaudio

dRowAudio plugin collection (distortion, filter, reverb, delay, etc.)

## Background

Built from [drowaudio/drowaudio](https://github.com/drowaudio/drowaudio) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Arcade Phosphor UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-030-drowaudio/releases) page:

- **Linux (`x86_64`)**: `atlas-030-drowaudio-linux-x86_64.clap.tar.gz` — extract `atlas-030-drowaudio.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-030-drowaudio-macos-arm64.clap.tar.gz` — extract `atlas-030-drowaudio.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Build from Source

Requires Rust (edition 2024) and [GEDK](https://github.com/offlineartisan/gedk):

```bash
ATLAS_DEVICE_ID=30 cargo build --release --no-default-features --features clap
```

On Linux, copy `target/release/libatlas_030_drowaudio.so` to `atlas-030-drowaudio.clap`.
On macOS, package `target/release/libatlas_030_drowaudio.dylib` into `atlas-030-drowaudio.clap/Contents/MacOS/atlas-030-drowaudio`.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
