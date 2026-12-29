# atlas-030-drowaudio

**Clockwork chain** · Sequence echo, gates and repeated slices.

![Atlas 030 Clockwork chain Factory Control CLAP editor with Throw, Gate, Repeat and Bits controls](docs/screenshot.png)

[More in Glitch and rhythm](https://github.com/offlineartisan/gedk-atlas#glitch-and-rhythm) · [Browse all 150 plugins](https://github.com/offlineartisan/gedk-atlas)

## Background

Built from [drowaudio/drowaudio](https://github.com/drowaudio/drowaudio) (MIT) as a real-time stereo CLAP plugin (Audio Effect) with an embedded software-rendered Factory Control UI, ported to pure Rust DSP using [GEDK](https://github.com/offlineartisan/gedk).

Upstream project description — dRowAudio plugin collection (distortion, filter, reverb, delay, etc.)

## Download (Linux & macOS CLAP)

Prebuilt CLAP binaries are published on the [Releases](https://github.com/offlineartisan/atlas-030-drowaudio/releases) page:

- **Linux (`x86_64`)**: `atlas-030-drowaudio-linux-x86_64.clap.tar.gz` — extract `atlas-030-drowaudio.clap` to `~/.clap/`
- **macOS (`arm64`)**: `atlas-030-drowaudio-macos-arm64.clap.tar.gz` — extract `atlas-030-drowaudio.clap` bundle to `~/Library/Audio/Plug-Ins/CLAP/`

## Editor

The **Factory Control** panel uses GEDK’s native controls. Drag vertically to adjust a macro, hold Shift for finer changes, scroll to step, or right-click to restore its default.

## Build from Source

Use Rust 1.95+ and the [Atlas build kit](https://github.com/offlineartisan/gedk-atlas/tree/6544bfecb5038a3be0ee7e4e5ea670ba800785c5/build-kit) for the matching GEDK controls, DSP and fonts. From this checkout, run

```bash
git clone --depth 1 https://github.com/offlineartisan/gedk-atlas.git ../gedk-atlas
bash ../gedk-atlas/build-kit/build.sh .
```

The native CLAP file or Apple Silicon bundle is written to `dist/`. Mac builds are ad hoc signed.

## Built With

- **[GEDK](https://github.com/offlineartisan/gedk)** — Rust audio DSP and UI toolkit
- Upstream attribution and third-party notices: [NOTICES.md](./NOTICES.md)
