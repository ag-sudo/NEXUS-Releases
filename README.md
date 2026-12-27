<p align="center"><img src="assets/NEXUS.png" width="88" alt="NEXUS Fold icon"></p>

# NEXUS ![Beta](assets/beta.svg)

**A lightweight, native Windows desktop widget suite by 2AM Tools.**

Windows 11 x64 · Portable · v0.21.1 · Unsigned beta

[Downloads](https://github.com/ag-sudo/NEXUS-Releases/releases) · [User guide](docs/USER_GUIDE.md) · [Privacy](docs/PRIVACY.md) · [Release history](CHANGELOG.md) · [Support](SUPPORT.md)

> [!WARNING]
> NEXUS was created using AI, including AI-generated code. This beta may contain defects, unexpected behaviour, inaccurate readings or failures that could result in loss of notes or settings. Use it only if you understand and accept these risks. Back up important data, read the [disclaimer](DISCLAIMER.md), and review the [security and privacy information](docs/PRIVACY.md) before downloading.
>
> The executable is unsigned. NEXUS remains in beta until 2AM Tools explicitly authorises and publishes v1.0.

> **Multi-monitor support — Experimental**
>
> You can move widgets between monitors, show them on all displays or assign them to selected screens. Each display supports up to five independent stacks. These features passed automated simulations. Testing on physical multi-monitor setups is still pending.
>
> If you use multiple monitors, we welcome [feedback](https://github.com/ag-sudo/NEXUS-Releases/issues/new/choose) on mixed resolutions, different scaling settings, widget placement and what happens when you disconnect or reconnect a display.

## A desktop that works for you

| Widget | What it does |
| --- | --- |
| Horizon | Clock and weather for a primary location and up to three additional locations |
| Meridian | Compare dates and times across time zones from Horizon |
| Almanac | A compact date calendar |
| Launchpad | Shortcut dock with reorganised settings, local icon matching and custom artwork |
| Memoir | Local scratchpad with rich-text formatting and note tabs |
| Resonance | Audio devices, per-app volume and media controls |
| Vesper | Desktop-only power controls with confirmation and a cancellable countdown |
| Vitals | System health, storage, network metrics and a compact gaming overlay |

### Make it yours

- 15 distinct themes and 75 bundled wallpapers, with configurable rotation and custom imports.
- Wallpaper-aware accents, Windows accent synchronisation, theme-aware typography and opacity controls.
- Per-widget display assignments, replication and up to five stacks per display, with flexible widget visibility and visual profiles.
- Application rules, explicit gaming exclusions and a lightweight overlay for supported windowed or borderless games.

### Theme gallery

The images below are actual bundled wallpaper previews, not screenshots of the widget interface.

| AXIOM | KOAN | PIXEL |
| :---: | :---: | :---: |
| ![AXIOM wallpaper](assets/themes/axiom.jpg) | ![KOAN wallpaper](assets/themes/koan.jpg) | ![PIXEL wallpaper](assets/themes/pixel.jpg) |
| Orbital HUD | Midnight ink | 8-bit nostalgia |

| NOCTURNE | ASTRAL | VANGUARD |
| :---: | :---: | :---: |
| ![NOCTURNE wallpaper](assets/themes/nocturne.jpg) | ![ASTRAL wallpaper](assets/themes/astral.jpg) | ![VANGUARD wallpaper](assets/themes/vanguard.jpg) |
| Rain and neon | Celestial | Tactical command |

## Download and run

1. Open [Releases](https://github.com/ag-sudo/NEXUS-Releases/releases) and select the v0.21.1 beta.
2. Download the full portable archive and the corresponding SHA-256 checksum file. Do not download GitHub's automatically generated source archives to install the app.
3. Verify the download using the [checksum instructions](SUPPORT.md#verify-a-download).
4. Extract the entire ZIP to a writable folder you control, keep `bin` and `assets` together, and launch `bin/NEXUS.exe` as a normal Windows user.
5. Open Control Centre from the tray icon and confirm version 0.21.1 in About.

Do not run with elevated privileges or disable security features to use NEXUS. If Windows or antivirus software blocks the app, review the reason before proceeding.

## Updates and local data

Existing users: save notes, exit NEXUS, and back up `%LOCALAPPDATA%\NEXUS` before upgrading. See the [user guide](docs/USER_GUIDE.md#16-where-your-data-lives) for the complete storage locations and backup/restore instructions.

Memoir notes are stored as readable local text without app-level encryption. Weather and location search contact Open-Meteo; optional network probes contact the configured destination. Read the [privacy guide](docs/PRIVACY.md) for data flows and controls.

## Feedback

[Report a bug or request a feature](https://github.com/ag-sudo/NEXUS-Releases/issues/new/choose). Do not include personal notes, credentials, full paths, device identifiers or private settings. Report vulnerabilities privately using the [security policy](SECURITY.md).

This is the official public distribution repository; it does not contain the NEXUS development source. No project-wide open-source licence is offered. Third-party notices remain applicable; see [icon credits](assets/ATTRIBUTION.txt) · [Material Design Icons licence](assets/MDI-LICENSE.txt). Artwork previews are from the bundled NEXUS theme collection.
