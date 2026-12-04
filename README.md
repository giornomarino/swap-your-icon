# Swap Your Icon

English · [中文](README.zh-CN.md)

Change the icons of apps on macOS and Windows: pick an app → drop in an image → click **Apply**.

## Download & Install

Download the installer for your system from [Releases](../../releases):

| System | File |
|---|---|
| Mac (Intel & Apple Silicon) | `Swap.Your.Icon_<version>_universal.dmg` |
| Windows | `Swap.Your.Icon_<version>_x64-setup.exe` |

Mac: Open the `.dmg` and drag **Swap Your Icon** into **Applications**. The app is not signed with an Apple Developer certificate, so macOS will block it on first launch:

- If it says **"cannot be verified"**: open **System Settings → Privacy & Security** and click **Open Anyway**.
- If it says **"is damaged"**: run `xattr -dr com.apple.quarantine "/Applications/Swap Your Icon.app"` in Terminal.

Windows: Run the installer. If Windows SmartScreen appears, click **More info → Run anyway**.

## Features

- **Drop an image to swap**: PNG / JPG / WebP / BMP / GIF / ICO / TIFF. Choose *Original*, *Rounded* or *Circle* — *Rounded* crops to Apple's icon grid automatically.
- **One-click restore**: the original state is recorded before every change (existing custom icons are backed up too).
- **Auto-reapply after updates**: app updates wipe custom icons; Swap Your Icon checks in the background and puts them back (every 10 min by default; can launch at login and stay in the menu bar / tray).
- **Batch & themes**: pick a folder of images named after apps (`Google Chrome.png`) and they're matched and applied in one go. Save all your current custom icons as a theme — a theme is just such a folder, so you can share it or import it on another computer.
- Multi-select with ⌘/Ctrl-click, Shift-click, ⌘/Ctrl+A to apply one image to several apps.
- Interface language: follow the system, English or 中文 (Settings → Language).
- Built-in macOS apps that can't be changed are tucked into a collapsible “System apps” group.
- One-click updates: new releases are detected at launch and installed from Settings (downloaded from GitHub Releases and verified with SHA-256).

## How it works

| | What changes | Limits |
|---|---|---|
| macOS | Sets a custom icon on the `.app` (the same mechanism as pasting an icon in Finder's Get Info) | Built-in apps (Safari, anything in `/System/Applications`) are SIP-protected; root-owned apps (e.g. App Store apps) ask for your admin password; macOS may require allowing Swap Your Icon under **Privacy & Security → App Management** |
| Windows | Every `.lnk` in the Start menu, desktop and pinned taskbar items pointing at the program, plus `.url` shortcuts (e.g. Steam games) | The exe is never modified (signatures stay intact); shortcuts shared by all users trigger UAC; the taskbar sometimes needs “Restart Explorer” to refresh |
