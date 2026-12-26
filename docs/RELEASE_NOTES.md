# NEXUS v0.20.2 Beta

Windows 11 x64 · Portable · Unsigned · 2AM Tools

This release brings the changes since the previous public beta (v0.18.1) together in a single full portable package.

## What's new

- **Vesper:** Desktop-only shutdown, sleep and restart pull tab with a separate confirmation and a cancellable 30-second countdown. Pending actions are cleared by session transitions and exit.
- **Launchpad:** Three settings tabs, local icon matching, 159 monochrome symbols and custom artwork imports.
- **Desktop:** Shared pull-tab snapping and position locks, stack recovery, improved panel fades and more consistent positioning.
- **Application rules:** Explicit game registrations, widget exclusions and improved handling of foreground applications.
- **Resonance:** Refined gradients, panel width and hover repaint handling.
- **Horizon:** More reliable refresh scheduling while Windows location detection is in progress.
- **Vitals:** Route-aware VPN status with a theme-aware information card. This is an interface heuristic, not proof of VPN protection.
- **Diagnostics:** Local interaction capture and paint diagnostics to help troubleshoot responsiveness.
- **Documentation:** A rewritten beginner-friendly [user guide](USER_GUIDE.md), updated [privacy guide](PRIVACY.md) and third-party artwork notices.

## Install or upgrade

Download the full portable ZIP and SHA-256 file from the official release page. No incremental ZIP is provided for v0.20.2. Save your notes, exit NEXUS, back up the entire settings folder (normally `%LOCALAPPDATA%\NEXUS`), and extract into a separate folder. Keep bin and assets side by side. Start bin/NEXUS.exe as a normal user and check About.

Read the [user guide](USER_GUIDE.md) for installation, verification, troubleshooting and rollback.

## Known limitations

NEXUS is an unsigned, AI-assisted beta. Windows security may warn about the executable. Do not disable security protections. Windows, hardware, drivers, audio providers and game compatibility vary. Exclusive fullscreen overlays and mixed-monitor/DPI layouts are not guaranteed; per-widget multi-monitor replication and assignment are not implemented. A VPN label does not verify routing or encryption. Memoir notes are not encrypted. Keep a local backup, and do not depend on the app for critical monitoring.

Please report problems without private notes, settings, crash dumps or identifiers. See [support](../SUPPORT.md) and [security reporting](../SECURITY.md).
