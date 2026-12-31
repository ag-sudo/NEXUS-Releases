# NEXUS v0.24.2 Beta

Windows 11 x64 · Portable · Unsigned · 2AM Tools

> **Dark mode recommended**  
> NEXUS is designed for Windows 11 Dark Mode. In Light Mode, some widgets and controls may be harder to read. To switch, open **Settings → Personalisation → Colours → Choose your mode** and select **Dark**.

**Upgrading from v0.21.1?** This version converts saved stack layouts. Open **General → Open settings folder**, save your notes and exit NEXUS from the tray. Back up the entire folder (usually `%LOCALAPPDATA%\NEXUS`) and keep the old program folder. Extract v0.24.2 separately. Both versions normally share the same data.

## What changed since v0.21.1

- **Place the anchor anywhere in a stack.** Set the order with Earlier and Later, then choose the widget you want to hold in place. Changing the anchor now preserves that order.
- **Lock the desktop in one click.** Lock all applies immediately to eight items. Mixed means some are locked. Each stack also has its own lock.
- **Start with Windows Default.** A fresh setup uses a dark theme with blue accents and keeps your wallpaper. Try Blue Hour from the wallpaper library. Upgrades retain existing choices.
- **Save a schedule with a profile.** Local slots remember both themes, switch times, pause state and overrides. Older slots leave your current schedule alone until resaved. Imported profiles still apply visual settings only.
- **Find controls faster.** The redesigned Control Centre groups settings into cards, adds a dedicated Shortcuts page and offers quick access to selected actions.
- **Use the edges of the desktop.** Memoir, Vesper and Resonance have coordinated pull-tab animations. Adjust Vesper’s opening and collapse delays independently of its power countdown.
- **Read storage details more reliably.** Vitals only assigns a drive letter to a physical disk when it can verify the mapping. Some volumes may be omitted.

> **Experimental multi-monitor support**  
> Display assignments and replication have been tested in simulations. Physical multi-monitor testing remains open. [Tell us](https://github.com/ag-sudo/NEXUS-Releases/issues/new/choose) how widgets behave with different resolutions, scaling, screen positions and reconnects.

## Install and recover

Verify the full ZIP against the supplied SHA-256 file. Extract it and launch `NEXUS\bin\NEXUS.exe` as a normal user. Check About, the stack order and any scheduled themes. This unsigned, AI-assisted beta may contain errors. Keep independent backups.

**To roll back**, exit NEXUS and make a separate copy of the latest data to preserve new notes. Restore the complete pre-upgrade data folder while both versions are closed, then launch the older executable.

[User guide](https://github.com/ag-sudo/NEXUS-Releases/blob/main/docs/USER_GUIDE.md) · [Support](https://github.com/ag-sudo/NEXUS-Releases/blob/main/SUPPORT.md) · [Privacy](https://github.com/ag-sudo/NEXUS-Releases/blob/main/docs/PRIVACY.md)
