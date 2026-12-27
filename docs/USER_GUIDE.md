# NEXUS — User guide

**Version 0.21.1 Beta · Windows 11 x64 · 2AM Tools**

NEXUS is a lightweight collection of desktop tools: a clock, weather, calendar, shortcut dock, computer and network monitor, audio controls, notes, and power controls. Choose the widgets you want, arrange them on your Windows desktop, and personalise them with themes, wallpapers and your own layout.

> **Before you start:** NEXUS is an unsigned beta created using AI, including AI-generated code and artwork. Unexpected behaviour, inaccurate readings and loss of notes or settings are possible. Keep backups. Do not disable Windows or antivirus security to run it. Do not rely on NEXUS for critical monitoring or as your only copy of important information.

## Contents

- [Install, update and start](#1-install-update-and-start)
- [Find your way around](#2-find-your-way-around)
- [Arrange your desktop](#3-arrange-your-desktop)
- [Make NEXUS yours](#4-make-nexus-yours)
- [Horizon — Time and weather](#5-horizon--time-and-weather)
- [Meridian — Time reference](#6-meridian--time-reference)
- [Almanac — Calendar](#7-almanac--calendar)
- [Launchpad — Shortcuts](#8-launchpad--shortcuts)
- [Vitals — System and network health](#9-vitals--system-and-network-health)
- [Resonance — Audio](#10-resonance--audio)
- [Memoir — Notes](#11-memoir--notes)
- [Vesper — Power controls](#12-vesper--power-controls)
- [Gaming and application rules](#13-gaming-and-application-rules)
- [Keyboard shortcuts and diagnostics](#14-keyboard-shortcuts-and-diagnostics)
- [Privacy and safety](#15-privacy-and-safety)
- [Where your data lives](#16-where-your-data-lives)
- [Back up, restore and remove](#17-back-up-restore-and-remove)
- [Troubleshooting](#18-troubleshooting)

## 1. Install, update and start

### First installation

1. Download the **full portable ZIP** and SHA-256 file from the [official releases](https://github.com/ag-sudo/NEXUS-Releases/releases). Choose the portable package under Assets, avoiding the automatic source archives.
2. In the folder containing the download, open PowerShell and run:
   ```powershell
   Get-FileHash -Algorithm SHA256 .\NEXUS_v0.21.1_public_portable.zip
   ```
   Compare the complete result to the supplied portable checksum. Stop on a mismatch. A checksum verifies integrity, not publisher identity.
3. Extract the entire archive into a folder you control, for example Documents\NEXUS-0.21.1. Keep the extracted **bin**, **assets** and **docs** folders together.
4. Run `NEXUS\bin\NEXUS.exe` as your ordinary Windows user. Do not run as administrator.
5. Find the Fold icon (the turquoise NEXUS mark) in the notification area near the Windows clock. The icon may be in the hidden-icons menu. Open **Control Centre** from the tray and confirm version **0.21.1** in **About**.

There is no installer. Closing Control Centre using its X does not close NEXUS. Use **Exit NEXUS** from the tray to stop it. Launching NEXUS again while it is already running opens its controls.

### Updating from an older version

For v0.21.1, use the full portable ZIP, including when upgrading from v0.20.2 or v0.21.0. Do not overwrite just the EXE or use an update ZIP from a different version.

1. Save your Memoir notes (Ctrl+S), record any important layout and audio preferences, and open **General → Open settings folder**.
2. Exit NEXUS from the tray; back up the entire settings folder (normally `%LOCALAPPDATA%\NEXUS`). Keep your previous program folder.
3. Extract the new ZIP into a separate folder; start the new EXE, check About and confirm your notes, shortcuts, wallpapers, layouts, application rules and audio devices.
4. If **Start with Windows** was enabled and you moved the EXE, switch it off and on again from the new installation to update the startup path.

Different copies normally share the same data folder. Never run multiple versions for comparison at the same time. Keep the matching old backup for rollback. See [backup and restore](#17-back-up-restore-and-remove).

## 2. Find your way around

| Tool | What it does | Where it appears |
|---|---|---|
| Horizon | Clock, weather, multiple locations | Desktop |
| Meridian | Compare times between cities | Horizon globe |
| Almanac | Date-only calendar | Desktop |
| Launchpad | Open apps, shortcuts and links | Desktop dock |
| Vitals | CPU, GPU, RAM, drives, network and gaming overlay | Desktop / game overlay |
| Resonance | Audio devices, volume, app mixer, media | Desktop, pull tab or full controls |
| Memoir | Local rich-text notes | Pull tab |
| Vesper | Confirmed shutdown, sleep and restart | Desktop-only pull tab |

**Control Centre** is where you customise the app. Start with **Widgets** to enable only the tools you need, **Desktop** for positions and locks, appearance/theme settings for colours and typography, **System → Application rules** for foreground-app behaviour, and **Diagnostics** for troubleshooting.

A pull tab is a small handle on a screen edge. Hover or click to reveal its panel, depending on the widget and interaction settings. A desktop widget sits on the desktop; it is not meant to cover ordinary windows. Resonance and Memoir pull tabs are different: they can appear above ordinary applications. Vesper stays on the desktop.

**A suggested first setup:** enable Horizon, Almanac and Vitals; use the Intelligent stack at the top-right; position and lock Launchpad near a screen edge; enable Memoir and Resonance if you need them. Leave Vesper off until you have read its confirmation and cancellation behaviour.

## 3. Arrange your desktop

### Move and lock widgets

Open **Desktop → Widget position locks**. Unlock the item you want to move, drag it, then lock it again to avoid accidental movement. A lock prevents manual dragging; linked layouts can still move automatically as their contents change. Resonance's desktop widget and pull tab have separate locks.

### Intelligent stack or free layout

> **Multi-monitor support — Experimental**
>
> You can move widgets between monitors, show them on all displays or assign them to selected screens. Each display supports up to five independent stacks. These features passed automated simulations. Testing on physical multi-monitor setups is still pending.
>
> If you use multiple monitors, we welcome [feedback](https://github.com/ag-sudo/NEXUS-Releases/issues/new/choose) on mixed resolutions, different scaling settings, widget placement and what happens when you disconnect or reconnect a display.

**Desktop → Layout management → Displays and assignments** controls Horizon, Launchpad, Almanac, Vitals, Resonance and the three pull tabs. Choose **Next display** to cycle through connected monitors. Display numbers are local to NEXUS and can differ from Windows numbering.

| Choice | Where the item appears |
|---|---|
| Free | One copy. Unlock it and drag between displays. When its usual monitor is missing, look on the primary display. |
| All displays | A view on every connected display. Content, widget scale settings and services are shared. |
| Assigned | Select **Here** on each desired display. Add the new destination before removing the last one. If all its assigned displays disconnect, the item waits for one to return. |

Use **Desktop → Layout management → Manage stacks** to open the expanded layout editor. On first use the existing layout is converted. Connecting multiple displays also enables this layout. Up to five stack slots are available on each display. Themes and wallpapers remain global. Each desktop widget belongs to at most one stack on each display. The three pull tabs stay independent.

1. Select a named stack or **+ New**. Type a name and press **Rename**. Set the corner, growth direction and position lock. Drag Spacing from 0 to 96 DIP or Background opacity from 0 to 100%. The selected stack updates while you drag. Release to save. Other stacks retain their own values.
2. Choose **Join** or **Move here** for each member. For a vertical rail choose **Launchpad → Appearance → Vertical orientation**, then return to **Desktop → Layout management → Manage stacks**. Both orientations can join and anchor.
3. Choose **Set anchor** on one member. **Earlier** and **Later** change the order. Starting from the selected anchor, the stack follows the list and wraps to the beginning. When the anchor is unavailable, the first visible member takes its place temporarily.
4. Select **Left**, **Centre** or **Right** to align narrower items inside the widest one. Equal widths have no visible offset. The preview highlights the anchor. Check the fit message after resizing or changing orientation.
5. Drag an unlocked member to move the group. All members must use Free to move the whole stack between screens. To move just one, detach it first. Choosing a corner clears manual placement. Removing a stack detaches its members and keeps the widgets.
6. Lock Launchpad in Desktop for launching shortcuts. Unlock both the stack and Launchpad for dragging. Hover and bounce do not change the space reserved for the dock.

A long dock can be drawn smaller to stay within the available work area. Your requested scale remains saved. Independent stacks can overlap if placed at the same corner. Use different corners or drag them apart. If a group is too tall after spacing adjustments, move a member to another stack or reduce its scale.

If a corner stack runs short of height, NEXUS reduces the vertical margin, then gaps, then visible Resonance mixer rows. Open the full mixer beside App volume for all sessions. Preferred spacing returns when room becomes available. If the Desktop page warns that the stack still does not fit, reduce a widget's scale or unlink it.

### Snap and align

| Mode | Behaviour |
|---|---|
| Off | No magnetic alignment |
| Edges | Align edges and preferred gaps |
| Edges + centres | Also align horizontal and vertical centres |
| Grid | Align to the configured grid before widget targets |

Use **Show alignment guides**, **Snap to other widgets**, **Snap distance** and **Widget spacing** to tailor dragging. Hold **Alt** while dragging to bypass magnetic snapping. Work-area and tab-collision constraints still apply.

### Pull tabs

Unlock the tab under Desktop, then drag along a screen edge or towards another edge. Tabs seek clearance from one another. The panel opens towards the available space. Drop to save the position and lock it when finished. Use Displays to position each tab independently. Each tool has one interactive panel shared across displays.

Resonance and Memoir normally remain above ordinary apps, including windowed or borderless video, unless excluded under Application rules. Exclusive fullscreen, protected video and other topmost windows can cover them. Vesper never intentionally overlays other apps. Test window placement across each of your displays before relying on replication.

## 4. Make NEXUS yours

### Themes, colours and fonts

Choose one of 15 themes: AXIOM, EDEN, NOCTURNE, ECLIPSE, MONOLITH, RETROWAVE, AETHER, KOAN, ASTRAL, VANGUARD, ERUDITE, DREAD, ANIMA, ODYSSEY and PIXEL. AXIOM was formerly named NEXUS; the original stored key `nexus` is retained.

- Choose a palette swatch or custom HEX accent, **Adaptive accent** to sample wallpaper colours, or **Windows accent** to follow the Windows system colour.
- Windows accent follows the system across themes and monitors. To make it wallpaper-driven, set Windows **Settings → Personalisation → Colours → Accent colour → Automatic**. A colour can remain unchanged if Windows does not change it. Choosing a palette swatch exits sync mode.
- Adaptive accent samples an image directly and offers monitor selection. A theme accent is used if an automatic colour is unavailable.
- Choose display and interface fonts separately, including a local font. Restore a Windows font if a custom font is missing or clips.
- Adjust widget scale, background opacity and linked-stack opacity. Opacity affects the panel background, not the values and icons. **Preserve theme artwork** retains motifs at zero fill; **Wallpaper-aware contrast** helps on busy images.

### Wallpapers and schedules

Each theme includes five QHD wallpapers (75 in total). In wallpaper settings, select a picture, browse to import more, remove entries, shuffle or enable rotation every 30 minutes, hour or 24 hours. **Restore bundled defaults** restores removed built-in choices. Imported copies are managed locally; deleting a managed entry does not delete the original. Rotation pauses during active gaming.

Choose two different themes and changeover times for a scheduled day/night setup. Save a visual setup in one of six named profile slots; load, import or export a profile as a local INI. Profiles are visual presets, not full backups of your notes or usage history.

## 5. Horizon — Time and weather

Horizon is your clock and weather dashboard. Choose **Theme panel** for themed artwork or **Compact** for a smaller display.

- Select 12- or 24-hour time and optional seconds.
- Use Windows location permission for the primary location, or review the available manual/fallback settings. Add up to **three additional locations** (four slots including the primary) via city search or advanced coordinates and time zone. Display labels can be edited without changing the underlying location.
- Enable live weather, select Celsius or Fahrenheit and choose a refresh interval from 15 to 120 minutes. Disable weather or individual locations to limit external requests.
- Use **Refresh now** if needed. An unchanged temperature can be a fresh reading. **Weather → Show diagnostics** shows successful request times, dispatch and worker starts, refresh pending, awaiting location, retry scheduled and outdated data. A scheduled time is when NEXUS handled a refresh, not necessarily a successful result.

When Windows denies location access, primary weather is suspended. A normal location recheck can overlap a weather refresh using previously usable coordinates. Cloud services, network conditions and Windows permissions can delay updates.

## 6. Meridian — Time reference

Enable Meridian in Horizon's settings. Click the globe icon on Horizon to open the companion flyout.

1. Choose a date and enter the time in the separate hour and minute fields.
2. Review the corresponding date and time for the configured locations. Daylight-saving transitions can make a chosen local time unavailable; select another time if prompted.
3. Use **Copy times** to copy the comparison, or click outside to close the flyout.

The flyout opens towards available space without rearranging your stack. It is a time conversion tool, not a meeting scheduler. Control its appearance using Meridian settings where available.

## 7. Almanac — Calendar

Enable Almanac for a compact date calendar. Browse previous or next months, return to **Today**, choose the first day of the week and optionally highlight weekends. It does not connect to a calendar account or display appointments.

## 8. Launchpad — Shortcuts

Launchpad is a desktop dock for frequently used applications, files and web links.

### Set up the dock
Under Launchpad's Appearance choose **Floating Glass**, **Pure Floating** or **Minimal Rail**, orientation, scale, icon size, spacing and applicable glass opacity. The rail follows the nearest appropriate edge. Enable subtle hover/magnification under Motion if desired. The preview never launches shortcuts.

Unlock Launchpad to reposition it; **lock it again to enable launching**. Hover over an icon to see its label.

### Add a shortcut

1. In **Launchpad → Shortcuts**, choose Add or select an existing shortcut.
2. Enter a name and choose a trusted target. Review any optional arguments (never include secrets).
3. Select **Change icon**, then **Use icon** and **Save shortcut**. Up and Down reorder entries. Up to 16 shortcuts are supported. Launchpad settings are organised into Appearance, Shortcuts and Motion.

| Icon mode | Use it for |
|---|---|
| Automatic | Offline suggestions based on executable names, local links, common app identities, URLs/domains, shell paths or file types. Unknown apps can use embedded artwork or a generic icon. |
| Library | 159 monochrome symbols. Browse categories, search within the selected category or use Recent (last six saved choices in this session). Click the category name to return to All. |
| Custom | Import a reusable local PNG, ICO or simple filled SVG. Preview before assigning. |

Automatic matching runs locally and does not download favicons. Library/custom icon choices stay assigned when a target changes; existing shortcuts do not change unless you opt in. An icon does not verify the identity of a program.

Custom icon limit: up to 2 MiB, PNG up to 2048 pixels per side, square PNG or 32-bit DIB frame in ICO, simple filled SVG with a viewBox up to 64 KiB. Complex SVG features may be rejected or simplified. Imported copies remain if you cancel an assignment; remove unused copies in Custom. Up to 64 imported/extracted icon copies are available.

If a shortcut will not open, verify the target and arguments. **Diagnostics → Launchpad** opens the folder containing the local launch errors log.

## 9. Vitals — System and network health

Vitals gives a compact view of your PC, not a replacement for manufacturer diagnostics.

### System and storage

Open **Vitals → Dashboard → Monitoring and compatibility** to choose the checks you want.

- **Automatic** prefers the Windows high-performance hardware adapter. It falls back to adapter flags, Windows enumeration order and dedicated memory. Where available, readings come from Windows or a supported vendor library matched to the selected PCI address. Missing or disabled readings may appear as unavailable.
- **Compatibility** skips vendor GPU calls, temperature and storage health. Windows GPU usage counters can still run.
- **Minimal** also skips GPU usage polling. CPU, RAM and network preferences remain independent.

Check **Local adapter status** for the chosen device, adapter count, classification and providers. Estimated classifications can be inaccurate, especially with shared memory. Windows GPU usage represents the busiest reported engine of the selected device. During hybrid laptop idle periods temperature checks can be deferred. A missing temperature does not mean GPU usage failed. Retry detection after a driver or dock change. Preferences for temperature and drive health are retained when the selected mode prevents polling. After changing modes, allow several polling intervals for readings to settle. A mode change cannot cancel a driver call already in progress.

Use **Diagnostic report** for a local preview of the values available to copy. Review it before copying to the Windows clipboard. The app does not send it.

 
Enable CPU, GPU and RAM metrics, and GPU temperature where available. Open Storage to rescan drives and view available NVMe health, endurance and temperature. A missing value is unavailable, not zero. Driver and device support vary.

Choose **Eco**, **Balanced** or **Performance** polling. Eco updates less frequently; Performance updates more often and can use more resources.

### Relay — Network metrics

Relay is integrated into Vitals, not a separate widget. Enable network telemetry and choose the displayed metrics.

| Metric | What it means |
|---|---|
| Download / upload | Recent measured traffic rate |
| Link speed | Nominal adapter speed, not your internet plan or actual throughput |
| Ping | Round-trip time to the configured probe destination, not your game server |
| Jitter / packet loss | Variation and missed replies to the selected probe |
| Daily usage | Observed traffic for the current day |
| Monthly usage | Observed received and sent traffic for the configured billing cycle |

Automatic follows the Windows IPv4 route to the probe where available. Ethernet or Wi-Fi chooses matching physical traffic counters; All physical combines them. A manual counter choice may differ from the route used by the probe. The first sample after an adapter change can be blank.

Choose a monthly reset day between 1 and 31. Short months use their last day if needed. Totals are observed while monitoring is active; restart, gaps and adapter changes can affect them. Reset monthly usage only if you want to discard the current count.

### Understand connectivity

A Wi-Fi or Ethernet icon identifies the monitored route where known; NET means another or unidentified interface. Desktop indicators follow the theme accent; a healthy overlay indicator uses green.

| Status | Meaning |
|---|---|
| No internet access | Windows reports a local link but no internet; local traffic can continue. Ping and loss become unavailable. |
| Network disconnected | No usable link or route was observed and Windows did not report internet access. |
| Connectivity unknown | No fresh usable result; wait for a new sample. |
| Weak Wi-Fi | Reported quality is below 35%, when available. |
| No IPv4 route | No route to the selected IPv4 target; IPv6 access can still exist. |
| Probe unanswered / packet loss | The target may ignore replies; these do not alone establish an outage. |

**Probe status details** controls the optional target/diagnostic line. The main indicator appears when network telemetry is visible. Disable network telemetry to stop its worker.

### VPN and tunnel status

Rest the pointer over the VPN value for a theme-aware information card. It shows recognised tunnel and monitored route information, not a VPN security guarantee.

- **Not detected:** no recognised tunnel.
- **Tunnel active:** recognised tunnel exists alongside a physical route to the probe.
- **VPN routed:** probe route uses a recognised tunnel.
- **Unknown:** missing, stale or unclassified route evidence.

The card closes on pointer departure or after about four seconds. A VPN can route different apps, destinations and IPv6 differently. Never use this indicator as proof that a particular connection is encrypted or anonymous.

## 10. Resonance — Audio

Use the full panel, desktop widget or pull tab. **Open with NEXUS** controls whether the full panel opens at startup. The Interaction page controls tab delay and idle appearance.

- Select Windows output and input devices. Adjust master volume or mute; use the mixer for per-app volume and mute. An application explicitly routed to another device may keep using that device.
- If many devices are present, additional chips wrap. Use the full mixer beside App volume for all sessions when the stack limits visible rows.
- View artwork and track information, play/pause and use available media buttons. Double-click the media area to return to a supported source. Browser/player metadata and control support vary.
- Under Appearance, choose volume gradients for the master card, pull-tab panel and desktop widget output row. The widget tint width follows volume, including during drag; intensity is independent of panel opacity. At zero volume the width is zero.

NEXUS uses device/session metadata and meter levels, not microphone recording. Volume, mute and routing changes are Windows or application settings and may remain changed after exit. Keep listening levels safe.

## 11. Memoir — Notes

Open the Memoir pull tab or its configured shortcut. Notes are saved locally and remain readable as UTF-8 text outside NEXUS. Formatting is stored separately. Do not use Memoir as a password vault.

| Action | How |
|---|---|
| New note | + or Ctrl+N |
| Switch | Click a tab, Ctrl+Tab, or choose a title from … |
| Rename | Double-click tab or F2; type name, Enter to accept, Esc to cancel |
| Duplicate | Right-click a tab → Duplicate |
| Delete | Right-click a tab → Delete, confirm the name |
| Undo delete | Footer/menu; restore last deleted note if a slot is available |
| Formatting toolbar | Aa toggles it |
| Save | Automatic after a short pause, or Ctrl+S |

Up to 12 notes; titles up to 36 UTF-16 units and bodies up to 32,767 units including line endings. The last note cannot be deleted. Undo delete is lost on another deletion, disabling Memoir or quitting; it is not a backup.

Select text or set a style before typing. Ctrl+B, Ctrl+I, Ctrl+U toggle bold, italic, underline. Ctrl+Shift+8 toggles bullets; Ctrl+Shift+7 toggles numbering. Enter on an empty list item ends the list. Ctrl+Space clears formatting; Ctrl+Z/Ctrl+Y undo/redo edits. Paste imports plain text. Hover for about 400 ms to see toolbar tips and shortcut hints.

Wait for **Saved locally**. If saving fails, keep Memoir open, copy the text privately, check space and permissions, then retry. Avoid editing note files externally while the app runs. Older versions can read plain text but may ignore or invalidate formatting.

## 12. Vesper — Power controls

Vesper is an optional desktop-only pull tab for **Shut down**, **Sleep**, and **Restart**. It does not execute a system action on the first click.

1. Enable Vesper under **Widgets → Vesper**, then expose the desktop and open the tab. Adjust scale, idle opacity (default 30%) and animation. Cancel any selected action before moving the tab.
2. Choose a power action. The panel highlights the choice. **Nothing is scheduled yet.**
3. Save your work and read the displayed action. Vesper may display Update & shut down or Update & restart if Windows reports a required reboot. If the update state cannot be read, use Windows Start → Power for shutdown/restart.
4. Press the separate **Confirm** button to start a **30-second countdown**. The tab and panel show time remaining.
5. To stop it, use **Cancel**, close the panel, or press Esc while it has focus, before Windows takes over.

The pending request clears on detected panel obstruction, session lock/suspend, disabling Vesper, quitting NEXUS or applicable exclusion. A changed Windows Update state cancels the request; review and confirm again. Coverage checks may miss brief overlaps, so cancel explicitly if you change your mind. Sleep uses the Windows sleep mode available on your system. Windows may refuse requests due to policy, hardware or unsaved work. Vesper does not force-close apps and cannot cancel an independent Windows Update restart.

For a first safety check, choose an action and cancel **before confirmation**. No real shutdown is required to try the UI.

## 13. Gaming and application rules

Open **System → Application rules** in the sidebar. Vitals has four tabs for Dashboard, Storage, Network and Polling.

Open **System → Application rules**. Choose defaults for new registrations and manual selection, then configure each registered application:

- **Hide Resonance:** hides the pull tab/flyout for that foreground app.
- **Hide Memoir:** hides its pull tab.
- **Vitals overlay:** shows a compact in-game overlay.

Highlighted actions are enabled. Explicit registrations override automatic detection; if multiple identities match, actions combine. Turn off all three for an explicit exception. Separate desktop widgets remain enabled. Vesper stays on the desktop.

Automatic discovery recognises common Steam, Epic, GOG and Xbox game locations; its default applies to Vitals only. It can misidentify applications and launchers. Use **Installed** or **Running**, review the candidate, then Add. Up to 72 registrations are supported. Existing Gaming registrations and Resonance exclusions are imported on first load; matching paths merge. Review and restart once after upgrading.

If protected app paths cannot be inspected, use **Capture foreground app · 5s**, switch to the app within five seconds, return and confirm Add. If identification fails, **Manual mode · select in 5s** applies to that window until stopped, closed or NEXUS restarts. Do not alter protected Windows folder permissions.

### Gaming overlay
Enable Vitals overlay and, optionally, network telemetry and **Show network in overlay**. The two rows show CPU, GPU, GPU temperature, RAM and selected network readings. The connection indicator follows the probe route; Wi-Fi percentage appears only when enabled and available on a wireless route. Scale is adjustable from 60% to 120%. Alt+Tab away to resume desktop behaviour.

Borderless and windowed games are intended targets; exclusive fullscreen or protected games may obscure the overlay. NEXUS does not inject into games or bypass anti-cheat. If you experience instability, exit NEXUS before resuming the game and report it privately with minimal details.

## 14. Keyboard shortcuts and diagnostics

Configure global keyboard combinations for opening Resonance/Control Centre, toggling Memoir, showing/hiding widgets, toggling position lock and changing wallpaper. Enable each action and record the combination. If Windows reports a conflict, choose another. Memoir editor shortcuts work only in the editor.

### Measure resource usage
Use Diagnostics when a widget stutters or consumes unexpected CPU/GPU. Ordinary users can leave capture off.

1. Open **Diagnostics → Enable capture → Start 30-second capture**.
2. During the three-second countdown, position the pointer or close Control Centre via X to test desktop interaction. Keep NEXUS running.
3. Perform one repeatable activity for 30 seconds (idle, Resonance hover, Horizon/Meridian, Vitals or Control Centre).
4. Return after about 34 seconds and record the report before starting another capture. Cancel, Reset, disabling capture or exiting clears results.

Move/Hover count activity; Full/Part count paints; Avg/Max are render times in microseconds; Buf tracks buffer allocations. Process CPU is an average across logical processors. Area estimates composed pixels; paint reasons may overlap, and hover fallbacks explain full paints. These are diagnostic readings, not proof of improved performance. Compare equally timed runs and Task Manager peaks separately. Layout readings are live. No automatic export or upload occurs.

## 15. Privacy and safety

NEXUS runs with ordinary user permissions. It has no dedicated analytics, crash-upload client, note synchronisation or incoming network listener identified in the reviewed code. See the [security and privacy guide](https://github.com/ag-sudo/NEXUS-Releases/blob/main/docs/PRIVACY.md) for details.

- Live weather sends coordinates and forecast requests to Open-Meteo; city search sends your search term to its geocoding service. Windows controls its own location provider. Disable live weather and review Windows location permissions if you prefer.
- Optional network probes send fixed ICMP requests to the chosen destination. Traffic counters do not inspect packet contents. Disable network telemetry to stop its worker.
- Notes, preferences and diagnostic data are local. Memoir is unencrypted; do not keep secrets in it. Profiles, backups and screenshots can expose device names, paths, coordinates and notes.
- Launchpad, attribution links and media double-click open targets through Windows or other programs, subject to their own privacy/security policies.
- Local artwork, fonts and shortcuts should come from trusted sources. Do not disable OS protections or grant elevation.

## 16. Where your data lives

Use **General → Open settings folder** to find the actual location. Normally it is `%LOCALAPPDATA%\NEXUS` (Win+R accepts this path). If Windows supplies no usable LOCALAPPDATA value, NEXUS falls back to a nested NEXUS directory beside bin and assets; a permissions error alone does not trigger fallback.

All paths below are relative to that data folder. Some appear only after use.

| File or folder | Contents |
|---|---|
| `settings.ini` | Widgets, positions, locks, theme/font/scale, wallpaper and location choices, shortcuts and arguments, application rules, key combinations, network and power preferences |
| `resonance.ini` | Audio device IDs, aliases, presentation and position preferences |
| `profile-1.ini` to `profile-6.ini` | Visual presets; may contain local paths and location details |
| `Icons\mask-0.bin` to `mask-63.bin` | Managed monochrome icon copies |
| `Memoir\index.ini` | Note IDs, order, titles and active note |
| `Memoir\note_001.txt`, etc. | Readable UTF-8 note contents |
| `Memoir\note_001.fmt`, etc. | Optional matching formatting |
| `Memoir\*.tmp.*` | Temporary save copies that may remain after interruption |
| `network-usage.ini` | Daily and monthly traffic totals, dates and reset day |
| `wallpaper-library.ini` | Imported/bundled collection membership and identifiers |
| `wallpapers\<theme ID>\<number>-<original name>` | Managed copies of imported images |
| `adaptive-cache.ini` | Rebuildable wallpaper/accent cache |
| `launch-errors.log` | Failed launch time, shortcut number and shell error code (bounded to about 1 MiB) |

Outside this folder:
- **General → Open release folder** opens the program folder. Built-in wallpapers and previews live in assets; executable in bin; guides in docs.
- Exported profiles, directly referenced programs, shortcuts, custom fonts and original images remain where you selected them; back these up separately.
- **Start with Windows** uses the current user's `NEXUSDesktop` value under `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`. Disable it via the app before removing or moving it.
- Windows remembers audio settings, wallpaper and possibly clipboard history. Live weather, temporary search results, media metadata, artwork, telemetry, latency, running-game list and interaction captures stay in NEXUS memory; Windows and other apps may have caches.

## 17. Back up, restore and remove

**Backup:** Ctrl+S in Memoir, check Saved locally, exit from the tray, copy the entire closed data folder privately (with index, text, formatting, icon and wallpaper copies). Back up external references separately. A visual profile alone is insufficient.

**Restore or migrate:** Exit NEXUS, preserve the destination/current data folder, restore the matching complete backup, restart and check notes, settings, cities, devices, game paths, startup registration, fonts and image paths.

**Rollback:** Exit the new app, make a separate backup of current data to preserve new notes, reopen the older program folder; if needed restore the backup taken with that version while both versions are closed. Older versions may ignore new settings. No automatic backward conversion is guaranteed.

**Clean reset:** Disable startup and exit, rename the data folder instead of immediately deleting it, then relaunch. **Uninstall:** disable startup, exit, delete the program folder; remove the data folder only after preserving any needed notes or settings. Choose another Windows background first if using a managed wallpaper. Review exports, temporary copies and backups separately. Ordinary deletion is not secure erasure.

If the note list fails, preserve the entire Memoir folder. Read copies of numbered text files in a UTF-8 editor. Restore the index and matching files together. Never edit live note files while Memoir is open.

## 18. Troubleshooting

| Problem | First things to check |
|---|---|
| NEXUS won't open | Complete ZIP extracted? bin and assets side by side? Review system security warnings; don't disable protection. |
| Missing widget | Enable it in Control Centre, review Desktop layout, locks, scales and application rules. |
| Stack jumps or does not fit | Check available space, margin/gap, scale, linked status and Resonance mixer size. Unlink or reduce scale if necessary. |
| Dock doesn't launch | Lock Launchpad, check target/arguments, view launch errors. |
| Weather stale or wrong city | Review enabled locations, coordinates, Windows permissions, internet and weather diagnostics; try Refresh now. |
| Device switching fails | Check whether the app has an explicit output, Windows default routing, and reconnect device if appropriate. |
| Media control/artwork stale | Try the target player directly; media-session support varies. |
| Note missing or won't save | Preserve data, copy text privately, check space/permissions, restore matching backup. |
| Network metrics confusing | Distinguish local link, counter adapter, probe route and Windows internet status. Don't treat a probe as VPN proof. |
| Overlay/pull tab missing | Check rules, foreground detection, widget enabled, borderless/windowed mode. Protected/exclusive fullscreen can cover it. |
| Vesper cancels or refuses | Expose desktop/panel, check update status and Windows policy; save work and use Windows Start → Power if needed. |
| Unexpected resource use | Compare idle/interaction captures, polling profile, motion and wallpaper rotation. Exit the app if instability occurs. |

Report bugs or feature requests on the [public issue tracker](https://github.com/ag-sudo/NEXUS-Releases/issues/new/choose) with NEXUS version, Windows version, affected widget, expected vs actual behaviour and a minimal reproduction. Redact notes, coordinates, adapter/device names, private paths, credentials and crash dumps. Report suspected vulnerabilities privately per [security reporting](https://github.com/ag-sudo/NEXUS-Releases/security). Beta support is best-effort.

NEXUS remains in beta until 2AM Tools explicitly authorises v1.0.
