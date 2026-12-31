# NEXUS 0.24.2 security and privacy

## Trust boundary

NEXUS is an unsigned Windows desktop program running with the current user's permissions. Keep the release and user data in private folders. A checksum confirms a match to an expected file only when you trust the reference. It does not verify publisher identity. The application requests ordinary user execution. There is no requirement to take ownership of protected game folders or install a service.

The main risks are untrusted files and shell targets, other processes under the same account, unintended disclosure of private backups, and assumptions about what connectivity indicators establish. Windows, drivers, audio providers, image decoders, fonts and the programs launched from shortcuts are separate trust dependencies.

## Information that can leave the PC

| Trigger | Destination and content | How to control it |
|---|---|---|
| Live weather and Refresh now | HTTPS GET to api.open-meteo.com on port 443 with latitude, longitude and weather variables. Each enabled location can generate requests. | Disable live weather or individual additional locations. Normal refresh is 15–120 minutes. Failures may retry after 1 and 5 minutes. |
| Location search | HTTPS GET to geocoding-api.open-meteo.com on port 443 with the entered search term and query options. | Use advanced manual location fields to avoid a search. Enabling weather still sends coordinates. |
| Windows location | Windows geolocation supplies the primary position subject to Windows permissions. Windows controls provider activity. | Review Windows location permissions. An automatic detection attempt is scheduled about every 30 minutes while eligible. Permission denial suspends primary weather. |
| Network latency, loss, jitter or status | IPv4 ICMP echo to the selected 1.1.1.1, 8.8.8.8 or 9.9.9.9 with a fixed NEXUS payload. The normal minimum interval is 2 or 5 seconds by profile. | Disable network telemetry to stop this worker. A hidden ping field alone may leave other probe-dependent metrics active. |
| Opening a shortcut, media source or attribution link | Windows and the chosen handler receive the target and applicable arguments. URLs can lead to external services. | Review targets and arguments before opening. Browser history and launched applications have separate policies. |

Remote hosts can observe source IP and timing. WinHTTP requests use HTTPS with bounded response handling and automatic redirects disabled. The network counter reads interface statistics without inspecting traffic contents. No dedicated analytics, note synchronisation, crash-upload client or incoming network listener was identified in the application code reviewed.

## Local information and actions

- **Memoir** stores readable UTF-8 note text and titles without application encryption. It bounds input, checks the note folder and files for reparse points and uses create-new temporary files and per-file replacement. A crash can leave temporary text. The index and bodies are separate writes. These checks do not prevent all races or access from the same account.
- **Memoir formatting** uses the Windows System32 RichEdit control. Stored text enters through a Unicode text stream. Paste requests target Unicode text and OLE drag-and-drop is disabled. No external RTF or HTML parser is added. Optional .fmt files contain a text consistency checksum and per-position style codes. They reveal text length and formatting patterns. The checksum detects accidental mismatches and does not authenticate content. A malformed or mismatched file falls back to unformatted text. The most recently deleted note is retained in process memory for Undo until replaced, restored, Memoir is disabled or NEXUS exits. Deletion is not secure erasure. No new network destination or elevated permission is introduced.
- **Settings and profiles** can expose location coordinates, paths, game identities, shortcuts, arguments and device names. Do not use shortcut arguments for secrets. Removing an entry may leave old keys or backups. Inspect exported INIs before sharing. Keep sensitive notes in a store designed for secrets.
- **Resonance** reads audio device and session information, meter levels, media metadata and thumbnails. The reviewed microphone meter uses a scalar peak reading. No microphone recording or audio upload path was found. Audio actions can change Windows or per-app routing, volume and mute state. These changes may survive exit.
- **Vitals** reads processor, memory, graphics, storage and network statistics. Driver access may fail. The usage file contains aggregates. No per-site or packet history is recorded by the counter. Wi-Fi quality uses Windows WLAN information when requested. The overlay consumes the existing sample. A missing reply cannot prove loss of internet service.
- **Application rules** uses foreground windows, limited process queries, local game library metadata, registry information and packaged app identities. Saved rules are local and can identify installed games. Discovery can include ordinary applications. Manual mode is tied to a window. Automatic discovery affects the Vitals overlay. Tab suppression uses explicit game registrations or manual selection. Resonance retains its own application list. No injection, process-memory reading, anti-cheat bypass or elevation is needed.
- **Desktop** reads local images, derives colours, caches fingerprints and can change the Windows wallpaper. Imported files may include identifying names and metadata. Review fonts, images, profiles and executable targets before using them. File checks cannot establish that a file or shell handler is safe.
- **Keyboard and clipboard** use registered combinations and user-directed actions such as copying Meridian times. NEXUS does not install a general keyboard hook for shortcut recording. Clipboard history, cloud sync, screen capture, paging, backups and system crash dumps may retain content outside the app.
- **Launchpad** opens configured targets through Windows Shell. Local validation and warnings cannot guarantee trusted execution. Keep the installation and referenced targets out of folders writable by untrusted users. Failed launches log the time, shortcut number and error code.

## Launchpad artwork

NEXUS does not request online favicons or contact domains during matching. A match is cosmetic. Inspect the actual target and arguments before saving or launching. Local version metadata and icons can be misleading. Use trusted inputs. The system file picker and Windows shell have their own behaviour.

Direct file inspection is limited to fixed-drive paths with checks for reparse points, offline files and device syntax. Local shortcut inspection reads the LinkInfo block without asking the shell to execute or resolve the target. Image imports use a 2 MiB byte limit, PNG dimensions up to 2048 × 2048 and a limited ICO frame reader. The SVG subset allows a root, filled paths with M/L/H/V/C/Q/Z commands, rectangles and circles with up to 64 shapes. It uses a bounded geometry reader without a browser, network resolver or scripting engine. General SVG features such as text, strokes, transforms, image links, arcs and scripting are unsupported. Windows GDI+ decodes PNG and draws the coverage masks. Unsupported artwork may be rejected or simplified. Keep Windows updated.

The app stores unencrypted masks locally. They can reveal which software you use. Removing a shortcut does not delete a shared mask. Delete unused masks in Custom. Never send an entire settings backup as a bug report. See [backup and restore](USER_GUIDE.md#17-back-up-restore-and-remove).

## Vesper power actions

Vesper checks visible window rectangles and asks Windows which window is at several points on the panel. This does not capture screen pixels or application content. The checks can miss brief or narrow overlaps. Use Cancel explicitly to stop a pending request.

Power actions can interrupt work. Save changes before confirming. The confirmation step protects against accidental clicks. Another process running under the same account may still simulate input. Vesper exposes no new command-line operation, network endpoint or persistent scheduled task.

The widget uses a transient read-only Windows Update status query. It sends no update search or download request. Windows handles any update installation after a confirmed handoff. No action or countdown survives exit. A session notification subscription must succeed before an action can be armed. A lock, session transition or system suspend notification clears the request. OS-initiated restarts are independent.

The app runs as the caller. When the timer expires and checks pass, Vesper temporarily enables the caller’s existing SeShutdownPrivilege on a thread token, then reverts. It never requests elevation or force-closes applications. A failed request has no alternate action or automatic retry. Session monitoring and sleep libraries load from System32. Windows policy and hardware determine the outcome. Cancel is available only before handoff.

## Controls and limitations

The build uses stack protection, address randomisation and non-executable data protections. System library search is restricted at startup, with explicit optional driver lookup paths. These measures do not cover every startup dependency or protect a compromised Windows account. The app has no independent vault or secure deletion mechanism.

**System colour and connectivity.** Windows accent reads the system UI colour through WinRT. It does not write Windows personalisation preferences. A short notification timer batches colour changes. NEXUS saves the palette choice in the existing visual settings. The swatch value stays in memory. Wallpaper-aware contrast can still read the local image independently.

The network worker queries Windows Network List Manager through COM. Windows controls its own connectivity assessment and may perform checks independently of NEXUS. This release adds no application probe endpoints or HTTP connectivity requests. The VPN heuristic examines adapter descriptions and aliases already present in the local interface table. It stores no adapter names in the usage snapshot. Never rely on this indicator to establish that a VPN protects a particular connection.

Active routes can differ from a game's own path, especially with VPNs or IPv6. Additional signal quality is displayed only if already obtained. Security review here covers source, binary structure and simulations. It does not certify actual Windows traffic, third-party components or absence of vulnerabilities.

The Memoir tooltip uses fixed action descriptions. It does not copy note text, tab titles or clipboard data. Its popup does not activate or register a global input hook. The Fold icon is embedded during compilation. AXIOM uses the existing settings and asset paths.

For every storage location, see **Where your data lives** in USER_GUIDE.md. Back up the closed data folder privately. Disable startup before removal, restore Windows device and wallpaper preferences if desired, and remove private exports and backup copies separately. When reporting a problem, redact paths, usernames, coordinates, game identities and note contents. Share only the minimum relevant error message.

## Interaction data in 0.20.1

Timed capture starts disabled. Aggregates remain in process memory. The capture path records no pointer coordinates, keys, window titles, screenshots, note content or application identities. It creates no files or network requests. The existing launch error log is separate. A locally displayed VPN tooltip can contain a truncated adapter alias or description. Crop it out of shared screenshots if sensitive. A route label cannot certify encryption, anonymity or a particular application's routing.

## Changes in 0.20.2

During an ordinary Windows location recheck, Horizon may send the previous detected city-scale coordinates to its existing forecast endpoint. It defers when awaiting permission. Windows denial clears primary weather and prevents further primary lookups while denied. Previously sent requests cannot be recalled. Refresh timestamps, deferral reasons and paint totals stay in memory. The new tooltip uses the existing adapter sample and performs no additional connection test.

## Display and monitoring data in 0.21.1

The local settings and saved visual profiles can contain display keys, assignments, offsets and custom stack names. Treat them as private. The copyable report is built from selected fields including version, screen dimensions, DPI, monitoring flags, provider status and counters. It excludes notes, process lists, device names, file paths and custom stack names. Selecting Copy replaces the Windows clipboard contents. Windows clipboard history or sync may retain the text. No automatic submission is implemented.

Automatic GPU polling can query Windows adapter performance data and use an installed NVML provider on eligible desktops when the PCI address is available. The selected adapter name and estimated type appear locally. The copyable report omits names and device addresses. Compatibility avoids this library. Minimal skips GPU probing. Both limit drive health queries. This build has no hardware certification.

## Keyboard actions in 0.23.0

The existing RegisterHotKey mechanism registers only assigned and enabled combinations. The focused Control Centre reads candidate combinations while recording. There is no keyboard hook, keystroke log or shortcut telemetry. Chords and mode flags are stored locally in settings.ini. Registration can conflict with other programs. Pause or clear bindings before using overlapping shortcuts in a DAW or game. Vesper quick access can open or dismiss the panel only. Its separate confirmation, countdown and cancellation logic remains in place.

The shortcut editor tests a candidate with a temporary Windows registration and releases that test registration. Drafts are held in memory until Save or dismissal. Windows can still refuse a binding at save time. Cancelling a draft leaves the saved combination unchanged.

## Windows Default

The bundled Blue Hour wallpaper and preview are local image files. Selecting this theme requires no new permission, download, network endpoint or startup task. New installations keep the current desktop background. Existing wallpaper preferences, including automatic theme following, remain effective. Back up the entire NEXUS data folder before changing versions.

## Pull tab visuals

The tab icon and hover changes use local drawing and window messages. They add no network requests, permissions or stored settings. Vesper retains its existing confirmation and cancellation checks.

## Profile schedules and layout migration

Exported local profiles may reveal theme preferences and scheduled times. Import ignores scheduling and retains its existing visual-only restrictions. Layout migration and position locks use the existing local files. No new network endpoints, background services or privileges are required.


**Upgrading from v0.21.1?** This version converts saved stack layouts. Open **General → Open settings folder**, save your notes and exit NEXUS from the tray. Back up the entire folder (usually `%LOCALAPPDATA%\NEXUS`) and keep the old program folder. Extract v0.24.2 separately. Both versions normally share the same data.

**To roll back**, exit NEXUS and make a separate copy of the latest data to preserve new notes. Restore the complete pre-upgrade data folder while both versions are closed, then launch the older executable.
