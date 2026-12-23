# FlexDisplay v1.9.0 Release Notes

**Release Date:** 2026-12-23  
**Versions:** Windows Host `v1.9.0` (`Build 163`) • Android APK `v1.9.0` (`versionCode 42`)  
**Official Website:** [`https://michiti.github.io/FlexDisplay-Releases/`](https://michiti.github.io/FlexDisplay-Releases/)

## Highlights in v1.9.0
- **Audio Model & Per-Application Speaker Routing (Control Center → Audio):**
  - **Connected Output Device Check:** Lists only actually connected speakers/headsets/HDMI/DisplayPort monitors and connected FlexDisplay tablet sessions, classified into **Directly connected**, **Via laptop/desktop monitor (display audio)**, **Via connected tablet / FlexDisplay session**, or **Other connected source**, refreshing automatically on connect/disconnect/hot-plug.
  - **Per-App Speaker Routing:** Assign any active playing application to **Tablet Speaker Only**, **Separate PC / Monitor Only**, or **Both Speakers** during live playback using Windows 10/11 WASAPI Process Loopback (`VAD\Process_Loopback`) + per-session `ISimpleAudioVolume` isolation.
  - **Auto Follow-the-App & Manual Pin Priority:** Unpinned apps moved onto the Tablet extended display automatically route to the Tablet Speaker and return to the PC speaker when moved back; manual pins always win over Auto Follow until cleared. Preserves the existing **Speaker ON/OFF** control.
- **Direct In-App Update Fix:**
  - Enabled in-app **Check for Updates** directly inside Android's active viewer **Updates & About** menu (in addition to `MainActivity` and Desktop's `Settings > Update > Devices & Multi-Monitor > Request Update`), added cross-host HTTPS CDN redirect chasing for GitHub Releases APK downloads, added Windows `Setup --update` file-lock retry stability, and excluded update manifest DTOs from Obfuscar property renaming.
