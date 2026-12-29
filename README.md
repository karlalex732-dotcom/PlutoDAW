<img src="docs/Pluto_DAW_Icon.png" alt="Pluto DAW" width="124">

# Pluto DAW · PULSAR 707 Volt

**0.7.0 Alpha · Build 707 · Apple Silicon and Windows x64**

Write a beat, record guitar and mix your tracks in one project. Pluto includes 15 instruments and 48 built-in effects. The new **Volt Guitar** gives you 12 amp models, 120 presets and A/B controls to compare two tones on the same take.

[Download the latest release](https://github.com/karlalex732-dotcom/PlutoDAW/releases/latest) · [Watch the guitar demo](https://youtube.com/shorts/DvmxQV06MDk) · [Hear a house track made in Pluto](https://youtu.be/nWMl1_xEE8Y)

## Get started

| Platform | Download | Installation |
| --- | --- | --- |
| macOS 12+ on Apple Silicon | [Pluto-707-Volt-macOS-arm64.pkg](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.7.0-pulsar.707-volt/Pluto-707-Volt-macOS-arm64.pkg) | Install **Pluto DAW PULSAR 707 Volt** in Applications. |
| Windows 11 x64 | [Pluto-707-Volt-Windows-x64.zip](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.7.0-pulsar.707-volt/Pluto-707-Volt-Windows-x64.zip) | Extract the whole ZIP to a writable folder. Keep the tools and sample bank beside **Pluto-PULSAR-707-Volt.exe**. |

Select your interface in **Settings → Audio & MIDI**. To record your first guitar part, choose **Sources → + Guitar track · Volt Guitar**. Select your mono input and lower the listening volume before enabling monitoring. Try Silk Road, Live Wire and Seven Teeth. On an existing track, open **Pluto Tools → Volt Guitar · Selected track**.

English is the default on first launch. Russian is available in Settings. Quasar supports local project commands on both platforms. The optional MLX model runner requires macOS. Model weights are separate.

These are alpha builds. The Mac app is ad hoc signed. The installer has no Developer ID signature or Apple notarization. The Windows executable is unsigned and was cross-compiled on macOS. Native Windows playback and hardware testing are pending. Back up important sessions before opening them. If you [report a bug](https://github.com/karlalex732-dotcom/PlutoDAW/issues/new), include your OS, audio interface and the steps to reproduce it.

## Inside the effects rack

**Polaris AutoTune** · Pick a root note and scale, then adjust retune speed and strength. Watch the detected pitch move toward the target note.

![Polaris AutoTune showing the detected note, correction and pitch target](docs/Polaris-AutoTune-EN.png)

| Orbit EQ | Voyager Tape |
| --- | --- |
| ![Orbit EQ spectrum and filter bands](docs/Orbit-EQ-EN.png) | ![Voyager Tape with input and output meters](docs/Voyager-Tape-EN.png) |
| Sweep a band to find a resonance, then narrow the cut. | Drive the tape stage and blend the result with your dry signal. |

## Source and verification

The [707 release](https://github.com/karlalex732-dotcom/PlutoDAW/releases/tag/v0.7.0-pulsar.707-volt) includes [SHA-256 checksums](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.7.0-pulsar.707-volt/SHA256SUMS.txt) and the corresponding GPLv3 sources with build scripts, licensing information and third-party notices.

- [macOS source](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.7.0-pulsar.707-volt/Pluto-707-Volt-macOS-source.tar.gz) includes `BUILD-707.md`.
- [Windows source](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.7.0-pulsar.707-volt/Pluto-707-Volt-Windows-source.zip) includes `BUILD-WIN707.md`.

GitHub’s automatic source archives contain only the release repository files.
