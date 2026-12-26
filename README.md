<img src="docs/Pluto_DAW_Icon.png" alt="Pluto DAW" width="124">

# Pluto DAW · Eclipse

**0.6.0 Alpha · Build 613**

Program a beat in the step sequencer, write a melody in the piano roll and bring the tracks together in the mixer. Pluto includes 48 effects, from vocal tuning to tape saturation.

[**Download Pluto DAW**](https://github.com/karlalex732-dotcom/PlutoDAW/releases/tag/v0.6.0-eclipse.2) · [Source archive](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.6.0-eclipse.2/Pluto-Eclipse-source.zip) · [Build guide](docs/BUILD.md)

## Get started

**English is the default on first launch.** Pluto remembers your language choice. Russian is available in Settings.

| Platform | File | Installation |
| --- | --- | --- |
| Windows 11 x64 | [Pluto-Eclipse-Windows-x64.zip](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.6.0-eclipse.2/Pluto-Eclipse-Windows-x64.zip) | Extract the whole ZIP to a writable folder and run **Pluto-Eclipse.exe**. Keep the tools folder beside it. |
| Apple Silicon | [Pluto-Eclipse-macOS-arm64.pkg](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.6.0-eclipse.2/Pluto-Eclipse-macOS-arm64.pkg) | The package installs **Pluto.app** in Applications. This build requires an M-series Mac. |

Select your audio interface in Settings → Audio & MIDI. The Windows portable Core package includes project import and audio export. It does not include the optional Nova Stems module.

The Mac app is signed locally (ad hoc). The installer has no Developer ID signature or Apple notarization. macOS may block it.

This is an alpha release. Back up important sessions before opening them. If you [report a bug](https://github.com/karlalex732-dotcom/PlutoDAW/issues/new), include your OS, audio interface and the steps to reproduce it.

## Inside the effects rack

**Polaris AutoTune** · Pick a root note and scale, then adjust retune speed and strength. Watch the detected pitch move toward the target note.

![Polaris AutoTune showing the detected note, correction and pitch target](docs/Polaris-AutoTune-EN.png)

| Orbit EQ | Voyager Tape |
| --- | --- |
| ![Orbit EQ spectrum and filter bands](docs/Orbit-EQ-EN.png) | ![Voyager Tape with input and output meters](docs/Voyager-Tape-EN.png) |
| Sweep a band to find a resonance, then narrow the cut. | Drive the tape stage and blend the result with your dry signal. |

## Source and verification

Get **[Pluto-Eclipse-source.zip](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.6.0-eclipse.2/Pluto-Eclipse-source.zip)** for the full application source, build scripts, GPLv3 license and third-party notices. GitHub’s automatic archives contain the release repository files only.

The [release page](https://github.com/karlalex732-dotcom/PlutoDAW/releases/tag/v0.6.0-eclipse.2) includes SHA-256 checksums. The [Apple Silicon workflow](https://github.com/karlalex732-dotcom/PlutoDAW/actions/workflows/eclipse-mac.yml) verifies the source archive, compiles the app and tests the native menus before packaging.
