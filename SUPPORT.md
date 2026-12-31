# NEXUS support

## Installation and updates

See the [user guide](docs/USER_GUIDE.md) and [release notes](docs/RELEASE_NOTES.md). Windows 11 x64 is the intended platform. Use the full portable archive for first installation and upgrades. There is no incremental package for v0.24.2. Extract into a separate folder and back up data before updating.

The default data location is `%LOCALAPPDATA%\NEXUS`; General → Open settings folder shows the actual location. Back up the entire closed data folder, including Memoir, before changing versions. See the user guide for fallback locations, registry entries, exports, restore and removal.

## Verify a download

Open PowerShell in the directory containing the downloaded ZIP and use:

```powershell
Get-FileHash -Algorithm SHA256 -Path .\NEXUS_v0.24.2_public_portable.zip
```

Compare the complete hash (case-insensitive) to the matching entry in the checksum file supplied with the **public** release. If it differs, do not extract or run the file. Redownload from the official repository.

The executable is unsigned. SHA-256 confirms integrity against a trusted reference, not publisher identity. Do not disable antivirus or other security controls.

## Layout and profile recovery

**Upgrading from v0.21.1?** This version converts saved stack layouts. Open **General → Open settings folder**, save your notes and exit NEXUS from the tray. Back up the entire folder (usually `%LOCALAPPDATA%\NEXUS`) and keep the old program folder. Extract v0.24.2 separately. Both versions normally share the same data.

**To roll back**, exit NEXUS and make a separate copy of the latest data to preserve new notes. Restore the complete pre-upgrade data folder while both versions are closed, then launch the older executable.

- **A stack will not move** — Check its own lock and the lock on the widget you are dragging. The anchor controls reflow.
- **A profile changed my theme** — Check the local time, schedule and pause setting. Imported visual settings do not restore schedules.
- **A volume is missing** — Vitals omits unverified mappings. Check the drive in Windows before assuming data loss.

## Troubleshooting

- **App does not start:** extract the full archive, keep bin and assets beside each other, run as an ordinary user, and review any Windows or antivirus message.
- **Widgets not visible:** open Control Centre via the tray, confirm widget visibility, scale and layout. Review gaming and fullscreen exclusions.
- **Notes not saving:** keep Memoir open, save a private copy of the text, check disk space and permissions, then retry. Never share the note directory publicly.
- **Network metrics appear inconsistent:** local link speed and signal strength do not prove internet connectivity. See the user guide for the distinction between interface traffic, Windows connectivity and probe latency.
- **Overlay not visible in a game:** try supported borderless/windowed mode, review detection and exclusions, and leave protected game directories unchanged.
- **High resource usage:** check polling profile, wallpaper rotation and motion settings. Record the circumstances and resource measurements without personal content.

## Testing multiple monitors

Multi-monitor support is experimental. Before changing your layout, back up your settings. In **Desktop → Layout management**, try one widget in Free, All displays and Assigned modes. Check its position after reconnecting a monitor and restarting NEXUS. An assigned widget waits if all its selected displays are disconnected.

When reporting a problem, include each screen’s resolution and Windows scaling percentage, which screen is primary, the placement mode, and what moved or disappeared. Omit monitor serial numbers and crop private content from screenshots.

## Report a problem

Use the [issue tracker](https://github.com/ag-sudo/NEXUS-Releases/issues/new/choose) for bugs and feature requests. Include NEXUS version, Windows version, affected widget, expected and actual behaviour, and minimal reproduction steps.

Use synthetic text and redact screenshots. Do not upload settings files, Memoir notes, personal paths, IP addresses, SSIDs, location coordinates, device identifiers, tokens or full crash dumps. Use the [private security process](SECURITY.md) for suspected vulnerabilities.

This is a beta maintained on a best-effort basis; there is no guaranteed response or resolution timeline.
