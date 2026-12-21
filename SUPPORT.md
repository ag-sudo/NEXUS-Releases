# NEXUS support

## Installation and updates

See the [user guide](docs/USER_GUIDE.md) and [release notes](docs/RELEASE_NOTES.md). Windows 11 x64 is the intended platform. Use the full portable archive for first installation and upgrades. The incremental package, if offered, is only for v0.18.0. Keep the existing assets and back up data before updating.

The default data location is `%LOCALAPPDATA%\NEXUS`; General → Open settings folder shows the actual location. Back up the entire closed data folder, including Memoir, before changing versions. See the user guide for fallback locations, registry entries, exports, restore and removal.

## Verify a download

Open PowerShell in the directory containing the downloaded ZIP and use:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\NEXUS_v0.18.1_public_portable.zip
```

Compare the complete hash (case-insensitive) to the matching entry in the checksum file supplied with the **public** release. If it differs, do not extract or run the file. Redownload from the official repository. Use the matching incremental ZIP file name if checking an incremental package.

The executable is unsigned. SHA-256 confirms integrity against a trusted reference, not publisher identity. Do not disable antivirus or other security controls.

## Troubleshooting

- **App does not start:** extract the full archive, keep bin and assets beside each other, run as an ordinary user, and review any Windows or antivirus message.
- **Widgets not visible:** open Control Centre via the tray, confirm widget visibility, scale and layout. Review gaming and fullscreen exclusions.
- **Notes not saving:** keep Memoir open, save a private copy of the text, check disk space and permissions, then retry. Never share the note directory publicly.
- **Network metrics appear inconsistent:** local link speed and signal strength do not prove internet connectivity. See the user guide for the distinction between interface traffic, Windows connectivity and probe latency.
- **Overlay not visible in a game:** try supported borderless/windowed mode, review detection and exclusions, and leave protected game directories unchanged.
- **High resource usage:** check polling profile, wallpaper rotation and motion settings. Record the circumstances and resource measurements without personal content.

## Report a problem

Use the [issue tracker](https://github.com/ag-sudo/NEXUS-Releases/issues/new/choose) for bugs and feature requests. Include NEXUS version, Windows version, affected widget, expected and actual behaviour, and minimal reproduction steps.

Use synthetic text and redact screenshots. Do not upload settings files, Memoir notes, personal paths, IP addresses, SSIDs, location coordinates, device identifiers, tokens or full crash dumps. Use the [private security process](SECURITY.md) for suspected vulnerabilities.

This is a beta maintained on a best-effort basis; there is no guaranteed response or resolution timeline.
