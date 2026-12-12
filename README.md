# Sonic DNA updates

Public downloads and update feed for **Sonic DNA**, the free proof-of-creation app and plug-in by ACAS Tools.
Sonic DNA timestamps your files with OpenTimestamps, anchored in Bitcoin. It proves when exact files existed,
not who made them or who owns the copyright.

- Installers and the user guide are attached to each [release](https://github.com/Autonomous-Capital-Allocation-System/SONIC-DNA-Updates/releases).
  - Windows: `SonicDNA_Windows_<version>_Setup.exe` (app + VST3), signed.
  - macOS: `SonicDNA_Mac_<version>.pkg` (app for Apple silicon, macOS 15+; VST3 + AU universal, macOS 11+), notarized.
- The app reads `v1/latest.json` from this repository only when it checks for updates. The request carries no
  account, file, receipt or device information. The feed is signed; the app refuses anything that doesn't verify.

Version history: [CHANGELOG.md](CHANGELOG.md)

Copyright 2026 ACAS Tools.
