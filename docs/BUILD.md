# Building Pluto DAW Eclipse 612

[Release v0.6.0-eclipse.1](https://github.com/karlalex732-dotcom/PlutoDAW/releases/tag/v0.6.0-eclipse.1) · [Download the full source archive](https://github.com/karlalex732-dotcom/PlutoDAW/releases/download/v0.6.0-eclipse.1/Pluto-Eclipse-source.zip)

Use **Pluto-Eclipse-source.zip** for the application code, build scripts and codec sources. GitHub’s automatically generated Source code archives contain only the release repository at the tag.

Expected SHA-256 for Pluto-Eclipse-source.zip

    378da357a9fedc5cf38ff9e6002723103b41a19f10c94ba900edc8acd75f2c50

## Windows x64

1. Extract the archive to a short writable path and open README.txt.
2. Follow the codec instructions in the archive and place the encoder at tools/ffmpeg/bin/ffmpeg.exe.
3. Extract LLVM-MinGW UCRT 20261215 as described in README.txt and run `.\build-eclipse.ps1` from PowerShell in the extracted source tree.
4. The executable is written to build/Pluto-Eclipse.exe. Keep the tools folder with the portable application. Project import requires the Python 3.12 runtime.

## Apple Silicon

The [release workflow](../.github/workflows/eclipse-mac.yml) verifies the same source archive. It also contains the macOS packaging version update, the SWELL drawing compatibility adjustment and the resource and English first-launch checks.

On an Apple Silicon Mac with Xcode, CMake and Python 3, apply the macOS changes in the first workflow step. From the extracted Pluto-Eclipse-source directory, run the configure, build and test commands. The native UI test checks the initial Session menu, switches language and switches back. Run the codec and runtime steps before packaging. The installer will appear in dist/macos-arm64.

The application uses a local ad hoc signature. The installer is not Developer ID signed or notarized by Apple.

## License

Pluto DAW is distributed under GPLv3. See LICENSE.txt and THIRD_PARTY_NOTICES.txt in the application source archive. Third-party components retain their respective licenses.
