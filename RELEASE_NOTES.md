# FlexDisplay v1.7.12 Release Notes

**Release Date:** 2026-12-17  
**Versions:** Windows Host `v1.7.12` (`Build 156`) • Android APK `v1.7.12` (`versionCode 35`)  
**Official Website:** [`https://michiti.github.io/FlexDisplay-Releases/`](https://michiti.github.io/FlexDisplay-Releases/)

## Highlights in v1.7.12
- **Launch Automatically With Windows (`Updates & Settings -> Advanced Settings`):**
  - Added the **"Launch FlexDisplay automatically when Windows starts"** setting (`StartWithWindows`) so enabling it opens FlexDisplay automatically whenever you power on and sign into Windows (`HKCU\Software\Microsoft\Windows\CurrentVersion\Run`).
  - Setup `--update` automatically keeps the Windows startup path aligned with the active installation directory (`Program Files\FlexDisplay\FlexDisplay.exe`), and `--uninstall` cleans it up cleanly.
- **Modern & Minimal Midnight Slate UI + Auto-Update Ready:**
  - Carries forward the refined v1.7.11 dark-slate Windows & Android UI, 32-bit/64-bit Dual Virtual Webcams (`FlexDisplay Camera 1 — Front` & `FlexDisplay Camera 2 — Rear`), Automatic Window Recovery, Simple Speaker ON/OFF, and Ed25519-signed updates.
