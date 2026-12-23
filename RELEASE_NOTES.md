# FlexDisplay v1.8.3 Release Notes

**Release Date:** 2026-12-23  
**Versions:** Windows Host `v1.8.3` (`Build 160`) • Android APK `v1.8.3` (`versionCode 39`)  
**Official Website:** [`https://michiti.github.io/FlexDisplay-Releases/`](https://michiti.github.io/FlexDisplay-Releases/)

## Highlights in v1.8.3
- **Desktop Restructure & Sidebar Cleanup:**
  - Sidebar updated to **Dashboard**, **Control Center**, **Settings**, and **About** (with official Version 2 logo in header, sidebar, About tab, and app icons).
  - **Dashboard** matches exact Version 1 row arrangement (`Wireless Connection & Pairing` + `Display Modes`, `Dual Webcams` + `Connected Device`, and bottom `Themes` 6-tile bar) without Operating Mode, Network, or Driver cards.
  - **Settings** organized into **General | Update** tabs, with **Network**, **Driver**, **Devices & Multi-Monitor**, and synced theme indicator inside **Settings > Update**.
- **Control Center (`Display` | `Camera` | `Audio`):**
  - **Display Tab:** Clean 3-card layout (`Modes`, `Monitor & Stream`, `Input & Interaction`), Operating Mode removed.
  - **Camera Tab:** Top summary box showing total available cameras, independent per-camera ON/OFF switches, conditional per-camera **Virtual Camera** ON/OFF switches (visible only when that camera is ON), vertically stacked per-camera sections with aspect-adaptive previews (landscape/portrait), Resolution/Orientation/Quality controls, and real live **Lighting & Colour** NV12 adjustments (Brightness, Contrast, Hue, Saturation, Sharpness, Gamma, White Balance, Backlight Compensation; unsupported PowerLine Frequency marked unavailable).
  - **Audio Tab:** Simplified to existing Speaker ON/OFF control (speaker routing untouched).
- **Android Tablet Viewer Fix:**
  - Eliminated the ~1-second FPS label jump/ghosting by enforcing a single unified format (`FPS: %d (%.1f live)`), a fixed single-line height (`15dp`) on `fpsSectionLabel`, and in-place text updates without lower-panel rebuilds, while preserving the transparent `244dp` frameless panel, green/red ON/OFF switch, and high-contrast remote cursor.
