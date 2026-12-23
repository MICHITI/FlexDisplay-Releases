# FlexDisplay v1.8.2 Release Notes

**Release Date:** 2026-12-23  
**Versions:** Windows Host `v1.8.2` (`Build 159`) • Android APK `v1.8.2` (`versionCode 38`)  
**Official Website:** [`https://michiti.github.io/FlexDisplay-Releases/`](https://michiti.github.io/FlexDisplay-Releases/)

## Highlights in v1.8.2
- **Android Tablet/Mobile Viewer Overlay Overhaul:**
  - **Transparent & Frameless Right Panel:** Removed thick opaque dark card framing so the streamed Windows desktop stays clearly visible behind the panel while maintaining crisp text contrast.
  - **Smaller, Simpler Compact Layout:** Narrowed the panel footprint (`244dp` wide) with compact spacing and 2-column secondary control rows so every control (`Extend`, `Mirror`, `Multi`, `Restore`, `30/60 FPS`, `Resolution`, `Speaker`, `Wireless Camera`, `Input`, `Keyboard`, `JPEG`, `HUD`, `Diagnostics`, `Updates & About`, `Disconnect`) stays reachable without clutter.
  - **Interactive Green-ON / Red-OFF Panel Switch:** Added `PanelToggleSwitchView` with sliding left/right knob matching actual panel control visibility.
  - **High-Contrast Remote Cursor:** Enlarged cursor geometry (`1.45x`) with bright cyan outer halo, dark outline, crisp white fill, and locator ring for instant cursor visibility across light, dark, and busy wallpapers.
- **Preserved Features & Auto-Update:**
  - All Windows Host UI, Fluent Glass Light / 6 live themes, Dual Virtual Webcams, Simple Speaker ON/OFF, Automatic Window Recovery, and Ed25519-signed updates preserved.
