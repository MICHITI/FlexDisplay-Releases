# FlexDisplay v1.8.4 Release Notes

**Release Date:** 2026-12-23  
**Versions:** Windows Host `v1.8.4` (`Build 161`) • Android APK `v1.8.4` (`versionCode 40`)  
**Official Website:** [`https://michiti.github.io/FlexDisplay-Releases/`](https://michiti.github.io/FlexDisplay-Releases/)

## Highlights in v1.8.4
- **Header, Sidebar & Window Sizing:**
  - Compact blue WiFi + live Pairing PIN pill placed beside `FlexDisplay` in the header (removing the old Dashboard Wireless Connection card).
  - Replaced `"Check for Updates"` and `"CONNECTED"`/`"LISTENING ON LAN"` header text with round update-icon and round green/red connection indicator buttons.
  - Added live **Connected Devices** list in the left sidebar showing connected devices with green checkmarks and one-click disconnect buttons.
  - Responsive layout supporting both maximized displays without card squeezing and restored minimum window sizes (`820×560`) with page scrolling so bottom controls are never clipped.
- **Control Center (`Display` | `Camera` | `Audio`) & Settings Sync:**
  - **Display Tab:** **Monitor & Stream** at top with live desktop wallpaper monitor tiles (`DesktopWallpaperHelper`) + Resolution, Frame Rate, and Codec dropdowns; matching **Modes** 4-tile bar in middle; **Input & Interaction** in side-by-side boxes at bottom; manual Rotation controls removed.
  - **Camera Tab:** Defaulted FPS to **Auto** (dynamic & Ultra pacing up to 60 FPS, keeping High Res active) and unlocked direct **60 FPS** selection; replaced Flip/Rotation buttons with simultaneous **Horizontal** (landscape) & **Vertical** (portrait) orientation buttons driving both Live Preview and Virtual Camera output; completed all 11 **Lighting & Colour** controls including live **Gain** and **Color Enable**.
  - **Audio Tab:** Added **Screen-Placement Audio Routing** switch (`AudioPlacementRoutingSwitch`) isolating audio from applications placed on the Tablet extended monitor to the Tablet Speaker while keeping PC monitor applications on the PC speaker.
  - **Settings > General:** Added bidirectional theme selector synchronized with Dashboard **Themes** and **Settings > Update**.
- **Single-File Windows Setup & GitHub Automation:**
  - Signed single-file `FlexDisplay-Setup.exe` (Version 2 icon, Desktop & Start Menu shortcuts) + signed Android APK (`v1.8.4`, `versionCode 40`).
