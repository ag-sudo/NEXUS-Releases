# NEXUS 0.18.1 user guide

Windows 11 x64 · Portable, unsigned preview

## Start here

For a first install, extract the complete portable ZIP to a writable folder you control. Keep **bin** beside **assets**. Start `NEXUS\bin\NEXUS.exe` as your normal Windows user. Open Control Centre from the tray. Launching the same app again opens its controls. Use **About** to confirm the version.

To upgrade from 0.18.0, save any open notes, exit through the tray and back up the data folder below. Copy the entire previous installation, then merge the update's NEXUS folder into that copy, replacing matching files. Keep the existing assets. Alternatively, extract the portable release separately. All copies normally use the same data. If you move the executable, turn Start with Windows off and back on from the new location.

## Changes in 0.18.1

The turquoise Fold icon identifies NEXUS. The same icon appears across themes. Windows shortcuts that use the executable icon can retain a cached image. If a shortcut still shows the old icon after relaunch, check its target and re-pin it if necessary. Custom shortcut icons are left alone.

**AXIOM** is the first theme, previously called NEXUS. Your palette, wallpapers, profile choices and schedules use the same stored keys. Keep folders and catalog entries named `nexus` as they are.

## Where your data lives

Press **Win + R**, enter `%LOCALAPPDATA%\NEXUS` and press Enter. You can also use **General → Open settings folder**. This second method shows the folder actually in use. The usual path is `C:\Users\<your Windows name>\AppData\Local\NEXUS`. If Windows supplies no usable LOCALAPPDATA value at launch, the app uses a nested `NEXUS` folder under the release root, beside bin and assets. A permissions error alone does not trigger that fallback.

Every path in this table starts in that data folder. Some files appear only after the feature has been used.

| File or folder | What it contains |
|---|---|
| `settings.ini` | Main preferences, layout, widget positions and locks, scales, stack, theme colours, fonts and file references, wallpaper preferences, rotation, schedules, shortcuts, city names, coordinates, time zones, weather preferences, network options, gaming and Memoir controls. |
| `settings.ini` under Shortcut sections | Launchpad labels, paths or URLs, arguments and icon choices. Removing an item can leave older keys in the file. Keep credentials out of arguments. |
| `settings.ini` under Gaming, General and Keyboard | Saved game paths or identifiers and labels, detection options, overlay choices and key combinations. A manually selected game window lasts only for the session. |
| `profile-1.ini` through `profile-6.ini` | Named visual presets. These can include local font and wallpaper references and additional location details. Profiles exclude note bodies and usage history. |
| `resonance.ini` | Audio presentation, window and tab positions, audio shortcut enablement, exclusions, endpoint IDs, aliases, device flags and other Resonance preferences. |
| `Memoir\index.ini` | Active note number, tab order, IDs and titles. Keep this with the note files. |
| `Memoir\note_001.txt`, `note_002.txt`, etc. | Individual UTF-8 plain-text notes. File numbers identify notes even after a rename. These files have no app-level encryption. |
| `Memoir\note_001.fmt`, etc. | Optional formatting for the matching text file. Back up both files with the index. The toolbar preference is in settings.ini under General, memoCollapsed. |
| `Memoir\*.tmp.*` | Short-lived copies during a save. An interrupted save may leave readable data here. |
| `network-usage.ini` | Daily total, date, monthly billing cycle, reset day and separate received and sent totals. This is a counter snapshot. It contains no browsing history. |
| `wallpaper-library.ini` | Theme collection membership, imported names, next IDs and removed entries. |
| `wallpapers\<theme ID>\<number>-<original name>` | Copies of images added to a theme. Removing an imported entry attempts to delete its managed copy. The original remains in its source folder. |
| `adaptive-cache.ini` | Wallpaper fingerprints and calculated accent colours. The cache can be rebuilt. |
| `launch-errors.log` | Failed shortcut launches, with local minute, shortcut number and shell error code. Logging stops when the file reaches about 1 MiB. |

### Outside the data folder

- **General → Open release folder** opens the installation. Bundled images live in `assets\wallpapers` and previews in `assets\thumbnails`. The executable and public documentation live under `bin` and `docs`. Public distribution packages do not include the development source tree.
- Exported profiles stay at the location you select. Fonts, directly referenced images, programs and Windows shortcuts may point elsewhere. Keep those originals when moving PCs.
- **Start with Windows** creates the current user's `NEXUSDesktop` value under `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`. Turning the option off removes that value.
- Windows retains its own desktop background and sound device settings. Copied times or note text may remain in the Windows clipboard or clipboard history.
- Live weather readings, search results, media details, artwork, hardware readings, latency samples and the running-game list are held in memory. NEXUS has no separate on-disk history for them. Windows and other apps can maintain their own caches.

## Back up, restore or remove

1. In Memoir press **Ctrl+S** and check for **Saved locally**. Resolve any save error before exiting. Exit NEXUS from the tray.
2. Copy the entire data folder to a private backup, including the Memoir directory and wallpaper copies. Back up external references separately. A visual profile alone is insufficient.
3. To restore or migrate, close NEXUS, move the destination data folder aside and restore the complete backup in its place. Start NEXUS, check notes and city settings, then verify game paths, audio devices, fonts, wallpaper paths and startup. For rollback use the previous executable and its matching backup.
4. For a clean reset, disable startup and exit, then rename the data folder before launching again. To remove the app, leave it closed and delete the release and data folders after saving anything needed. Check exported profiles, backups, temporary copies, clipboard history and the Recycle Bin separately. Choose another Windows background before deleting the active wallpaper. Ordinary deletion cannot guarantee secure erasure.

If the note list fails to load, preserve the entire Memoir folder before attempting repairs. Read copies of the numbered text files in a UTF-8 editor. Restore the index with its matching files. Never edit live note files while Memoir is open.

## Personalise the desktop

Open Control Centre and choose a widget to enable it. Unlock a widget before dragging it. Locking prevents manual moves. **Desktop → Intelligent stack** keeps linked panels aligned with Horizon and reflows when their size changes. Free positioning restores individual control. Use snapping and guides for manual layouts.

- Choose one of 15 themes. Under Horizon choose **Theme panel** or **Compact**. Adjust **Stack background opacity** for linked widgets. **Preserve theme artwork** keeps motifs visible at zero fill. **Wallpaper-aware contrast** improves legibility over rotating pictures. Try a higher opacity on very busy pictures.
- Select an accent, adaptive colour or custom HEX values. Choose separate display and interface fonts. Revert to a Windows font if a private font is missing or clips at your chosen scale.
- Each theme includes five bundled wallpapers. Browse to add images, select the active wallpaper, shuffle the collection or rotate every 30 minutes, hour or 24 hours. **Restore bundled defaults** restores removed bundled choices. Rotation pauses during active gaming. For scheduled themes choose two different themes and changeover times.
- Save the current visual setup to one of six profile slots, load a slot or import and export a local INI. Review a profile before sharing it.

### Sync your accent with Windows

Open the **Accent palette** in Control Centre and select **Windows accent** below Adaptive accent. The swatch and HEX code show the system colour. Dark colours can appear lighter on widget labels and controls to keep them legible. The desktop connectivity icon uses this same adjusted accent.

For wallpaper-driven changes choose **Settings → Personalisation → Colours → Accent colour → Automatic** in Windows. With Manual selected, NEXUS follows the chosen colour until you change it in Windows. A wallpaper change can leave the colour unchanged. Windows controls that choice.

Windows accent follows one system-wide colour across all monitors and themes. Adaptive accent continues to sample a wallpaper directly and offers the existing monitor selector on multi-monitor setups. These two modes stay active across theme changes. Selecting a palette swatch exits the sync mode. A saved visual profile records the mode, so a restored profile follows the current PC. If the system colour is unavailable the app uses the theme accent. Re-select Windows accent to retry.

## Widgets and everyday controls

**Horizon and Meridian.** Choose 12 or 24 hours and optional seconds. Windows location permission supports primary location detection. Add up to three other locations by city search or enter coordinates and time zone in advanced settings. A display name only changes the label. Enable live weather, choose Celsius or Fahrenheit and set a 15–120 minute refresh interval. Use Refresh now and weather diagnostics for stale data. Enable Meridian and click the globe to compare a date and time across locations. If a daylight-saving transition skips that time, choose another. Copy times sends the comparison to the clipboard.

**Almanac.** Browse months, return to Today, choose the week start and highlight weekends. This is a date calendar without event accounts.

**Launchpad.** Add up to 16 shortcuts. Verify each target and optional arguments, choose its icon, then save. Reorder entries, choose horizontal or vertical orientation, label visibility, one of two icon packs and Floating Glass, Pure Floating or Minimal Rail. Lock Launchpad for launch mode. Check launch diagnostics if a target fails.

**Resonance.** Choose a desktop widget, pull tab or full controls. Use Open with NEXUS to control the full window at startup. Select input and output devices, adjust volume or mute, and use the app mixer for individual sessions. An app with an explicit output may keep using that device. Media controls depend on what each player exposes. Double-click the media area to return to a supported source. Configure tab delay, idle appearance and fullscreen exclusions separately.

### Memoir

Hover for 400 ms over a header button, note tab, Aa, +, formatting control or Undo delete to see its action. Available keyboard shortcuts appear alongside the formatting actions. Pin and Aa describe what the next click does.

Open Memoir from its pull tab or shortcut. Your existing UTF-8 notes open directly. You can still read them outside NEXUS. Formatting appears inside Memoir. Avoid external edits while the app is running. A different text file can cause its formatting to be ignored.

- **Rename** by double-clicking a tab or pressing F2. Edit the name on the tab while the note stays visible. Enter accepts and Esc cancels.
- **Switch** by clicking a tab, using Ctrl+Tab or choosing a title under … . Use + or Ctrl+N for a new note. Titles allow 36 UTF-16 units and notes allow 32,767 including Windows line endings.
- **Duplicate** from a tab’s right-click menu for a separate editable copy. There are 12 slots. The final remaining note cannot be deleted.
- **Delete** by right-clicking the tab and confirming its name. **Undo delete** in the footer or menu restores the last deletion while a slot is free. Undo is lost on another deletion, disabling Memoir or exiting NEXUS. It is not a backup.
- **Aa** shows or hides the formatting row. It starts expanded and remembers your choice. Select text or set a style before typing. Use Ctrl+B, Ctrl+I and Ctrl+U for bold, italics and underline. Ctrl+Shift+8 toggles bullets and Ctrl+Shift+7 toggles numbering. Enter on an empty item ends a list. Ctrl+Space clears character and list formatting. Use Ctrl+Z and Ctrl+Y for editor undo and redo. Pasting imports plain text.
- Changes save after a short pause or with Ctrl+S. If saving fails, keep the editor open, copy the text somewhere safe and check space and permissions before retrying. For rollback, exit NEXUS first. The older build reads the text and ignores formatting. Editing there may invalidate styles.

### Shortcuts

**Keyboard shortcuts.** Configure Open Resonance, Toggle Memoir, Open Control Centre, Show / hide widgets, Toggle position lock and next or previous wallpaper. Enable the desired action and record a combination. Try another combination if Windows reports a conflict.

## Vitals and networking

Enable Vitals for CPU, GPU, RAM and available GPU temperature. Open Storage to rescan drives and review available NVMe endurance, health and temperature. Missing driver readings appear as unavailable. Choose Eco, Balanced or Performance polling to trade update frequency against activity.

Enable network telemetry and select your metrics. Automatic follows the Windows IPv4 route to the selected probe target where available. Ethernet and Wi-Fi constrain throughput to a matching physical adapter. All physical combines active physical adapters. Link speed is a nominal rate. Throughput measures recent traffic. The first interval after an adapter change may be blank. A VPN may change the chosen route.

Choose a monthly reset day from 1 to 31. Shorter months use their last day if needed. Usage covers observed traffic while monitoring is active. Gaps, restart and adapter changes can affect totals. Reset monthly usage only if you want to discard the current count.

### Reading the network indicator

The symbol under NETWORK reflects internet connectivity for the PC. A Wi-Fi fan or Ethernet port uses your active theme accent. In the gaming overlay, a healthy connection uses green. NET means a different or unidentified interface. The desktop heading describes the monitored adapter. If you select an adapter manually, its counters and the route used for the symbol can differ. Automatic is the simplest choice for switching between cable and Wi-Fi.

- **No internet access** in amber means Windows reports local connectivity only. You can still have strong Wi-Fi, a fast link and traffic between local devices. Ping and loss display a dash during this state. Daily and monthly totals still count measured adapter traffic.
- **Network disconnected** in red means no physical link or usable route was seen and Windows did not report internet access.
- **Connectivity unknown** means the app lacks a fresh result. If the Windows service is unavailable a successful probe can provide a fallback. A missed reply alone triggers a probe warning.
- The existing **Connection status** switch is now **Probe status details**. It controls the optional destination and diagnostic line below the metrics. The main indicator appears whenever the network metrics panel is visible. Turn off network telemetry to hide it.
- **VPN / tunnel status** checks for an active tunnel or recognised virtual interface, including Tailscale and WireGuard. Detection does not tell you which traffic uses a tunnel. A custom adapter name may go unrecognised.

## Gaming and the compact overlay

Open **System → Gaming**. Enable Vitals and **Show Vitals overlay**. The two hide-pull-tab controls operate independently. If a tab remains hidden outside a game, check its separate fullscreen and exclusion settings.

- Automatic detection recognises common or discovered Steam, Epic, GOG and Xbox game folders. Launchers and protected titles can be misidentified. Use Installed or Running, review the candidate and choose Add. Up to 64 registrations are saved. Removing a registration leaves automatic matching available.
- If Windows denies access to an executable, start the game and use **Capture foreground game · 5s**. Switch to it within five seconds, return and confirm Add. If identification fails, use **Manual mode · select in 5s** for that window until stopped, closed or NEXUS restarts. Leave Windows folder permissions intact.
- Borderless and windowed games are the intended targets. Exclusive fullscreen and protected games may obscure the overlay. Alt+Tab away to resume desktop behaviour. Adjust scale from 60% to 120%.

The first row shows CPU, GPU and GPU temperature. The second shows RAM and optional ping and connection details. Enable both network telemetry and **Show network in overlay**. **Connection indicator** follows the route to the probe target even when desktop traffic counters use another adapter. Wi-Fi percentage appears only on a wireless route with that option enabled.

| What you see | Meaning and action |
|---|---|
| No internet access | Windows reports no internet despite a local link. Check another device on the router. |
| Wi-Fi or Ethernet icon | Current route uses that physical link. Idle Wi-Fi does not trigger a warning on Ethernet. |
| NET or ? | Other or unidentified route, or no fresh sample yet. Wait for the next update. |
| Weak Wi-Fi signal | Available quality is below 35%. Enable signal percentage to request quality if it is otherwise unavailable. |
| Packet loss | Some recent probe replies were missed. The optional row clears when loss drops to zero. |
| Network disconnected | No active physical link or IPv4 route was observed. Check the cable or join Wi-Fi. |
| No IPv4 route | A link is up but no route was found for the target. Check routing or VPN settings. |
| Latency probe unanswered | A reply was missed. The target may filter probes. This alone does not establish an outage. |
| Dash for ping | No current latency measurement. This probe measures the selected destination, not the game server. |

See [PRIVACY.md](PRIVACY.md) for data flows and limitations, and [SUPPORT.md](../SUPPORT.md) for reporting problems.

