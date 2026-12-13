# FlexDisplay v1.7.1 User Manual Summary

1. **Wireless Display Modes (`Extend / Mirror / Multi / Restore`):**
   - **Extend:** Creates an independent Windows virtual extended monitor for your Android tablet, phone, or Android TV.
   - **Mirror:** Duplicates a selected Windows monitor onto your connected Android device.
   - **Multi Display:** Connects multiple Android devices together using Extend or Mirror layouts.
   - **Restore Display:** Restores your saved Windows desktop layout and removes session virtual monitors.
2. **Automatic Window Recovery:**
   - Enabled permanently by default. When a connected virtual display disconnects (normal disconnect, Wi-Fi loss, power off, or exit), open windows on that virtual monitor automatically return to an active physical monitor without closing apps or losing unsaved text.
3. **Simple Speaker (`Control Center -> SPEAKER`):**
   - Shows `🔊 SPEAKER` and one **ON / OFF** toggle button (plus simple per-device ON/OFF toggles when multiple devices are connected).
   - **ON:** Streams normal PC Windows playback audio cleanly to your connected Android device while keeping PC speakers active.
   - **OFF:** Immediately stops remote speaker playback without interrupting your display or camera.
4. **Virtual Webcams (`FlexDisplay Camera 1 — Front` & `FlexDisplay Camera 2 — Rear`):**
   - One-time setup: click **Repair Cams (Admin)** and approve UAC so `C:\ProgramData\FlexDisplay\VirtualCamera\` registers system-wide.
   - Select **FlexDisplay Camera 1 — Front** or **FlexDisplay Camera 2 — Rear** in Windows Camera, Zoom, Google Meet, Microsoft Teams, OBS Studio, Chrome, Edge, Discord, or WhatsApp Desktop.
   - Simultaneous Front + Rear streaming depends on whether your Android device Camera HAL supports concurrent camera sessions; single-camera mode remains available on all camera-equipped devices.
   - Use **Webcam Only** mode when you want wireless webcam streaming without extending your display.
5. **About & Updates:**
   - Open the **About** tab on Windows (or **About** on Android) offline to inspect installed version, build number, OS/architecture, developer attribution (**Simanchala Patra**), story, vision, official links, release notes, and third-party license notices.
   - Manual **Check for Updates** verifies Ed25519 signatures and SHA-256 checksums before downloading.
