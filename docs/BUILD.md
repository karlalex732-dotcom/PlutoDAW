# Building Pluto DAW Eclipse 613

[Release v0.6.0-eclipse.2](https://github.com/karlalex732-dotcom/PlutoDAW/releases/tag/v0.6.0-eclipse.2) · [Download the full source archive](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.6.0-eclipse.2/Pluto-Eclipse-source.zip)

Use **Pluto-Eclipse-source.zip** for the application code, build scripts and codec sources. GitHub’s automatically generated Source code archives contain only the release repository at the tag.

Expected SHA-256 for Pluto-Eclipse-source.zip

    f4a0f77a5989fff98d6327bc25c36bd2f4b12ff18492152bf6186a7bd35e1ff5

## Windows x64

1. Extract the archive to a short writable path and open README.txt.
2. Follow the codec instructions in the archive and place the encoder at tools/ffmpeg/bin/ffmpeg.exe.
3. Extract LLVM-MinGW UCRT 20261215 as described in README.txt and run `.\build-eclipse.ps1` from PowerShell in the extracted source tree.
4. The executable is written to build/Pluto-Eclipse.exe. Keep the tools folder with the portable application. Project import requires the Python 3.12 runtime.

## Apple Silicon

The [release workflow](../.github/workflows/eclipse-mac.yml) verifies the archive against the checksum above and builds it directly. The archive includes the app artwork, the macOS packaging files and the SWELL drawing fix.

On an Apple Silicon Mac with Xcode, CMake and Python 3, open the extracted Pluto-Eclipse-source directory. Follow the configure, build and test commands in the workflow. The native UI test checks that the Session menu opens in English on a fresh profile, switches languages and verifies that AppKit can read the application icon. Run the codec and runtime steps before packaging. The installer will appear in dist/macos-arm64.

The application uses a local ad hoc signature. The installer is not Developer ID signed or notarized by Apple.

## License

Pluto DAW is distributed under GPLv3. See LICENSE.txt and THIRD_PARTY_NOTICES.txt in the application source archive. Third-party components retain their respective licenses.
