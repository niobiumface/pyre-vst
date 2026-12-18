# Pyre

Saturator with a burning pyre as its interface: the flames are how hard you hit the curve, the wind is the bias, the colour of the fire is the tone. Tube, tape, fuzz and wavefolder in one plugin, 12 factory presets from EMBERS to WITCH HOWL.

<img src="docs/screenshot.png" alt="Pyre plugin window" width="720">

Free VST3 effect for Windows by [n-f.pro](https://n-f.pro/tools/pyre/). Requirements: Windows 10/11 x64; 64-bit DAW with VST3 support or the Standalone x64 executable; Built with C++20 & JUCE · DSP unit test (dsp_test) in the repository.

## Download

| Version | Date | Files |
|---|---|---|
| [0.1.0](https://github.com/niobiumface/pyre-vst/releases/tag/v0.1.0) (latest) | 2026-11-13 | [Pyre-0.1.0-VST3.zip](https://github.com/niobiumface/pyre-vst/releases/download/v0.1.0/Pyre-0.1.0-VST3.zip) · [Pyre-0.1.0-Standalone.exe](https://github.com/niobiumface/pyre-vst/releases/download/v0.1.0/Pyre-0.1.0-Standalone.exe) |

Every version stays available: older builds are kept as releases here and under **Older versions** on the [n-f.pro page](https://n-f.pro/tools/pyre/). All downloads of n-f.pro are also collected in [nf-vst-downloads](https://github.com/niobiumface/nf-vst-downloads). Watch this repository (“Releases only”) to get notified about new versions.

## Install

```powershell
Expand-Archive .\Pyre-0.1.0-VST3.zip -DestinationPath .
Copy-Item ".\Pyre.vst3" "C:\Program Files\Common Files\VST3\" -Recurse
```

PowerShell as administrator, in the folder with the downloaded ZIP. Then rescan plugins in your DAW.

Before installing, compare the SHA-256 checksum from the release notes: `Get-FileHash .\<file>` in PowerShell. Guide for all common DAWs: [Installing VST3 plugins on Windows](https://n-f.pro/blog/vst3-plugins-installieren/).

## Source code

[niobiumface/nf-vst-plugins/tree/main/plugins/Pyre](https://github.com/niobiumface/nf-vst-plugins/tree/main/plugins/Pyre)

## License

GNU AGPL-3.0 – see [LICENSE](LICENSE).
