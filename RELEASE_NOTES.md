# FlexDisplay v1.10.1 Release Notes

**Release Date:** 2026-12-28  
**Versions:** Windows Host `v1.10.1` (`Build 167`) • Android APK `v1.10.1` (`versionCode 46`)  
**Official Website:** [`https://michiti.github.io/FlexDisplay-Releases/`](https://michiti.github.io/FlexDisplay-Releases/)

## Highlights in v1.10.1
- **No Repeated PIN Prompt After Disconnect:** Keeps the paired device token stable across reconnects, returns `HostMachineId` in `AuthResultResponse`, and writes tokens synchronously (`SecureTokenStore`) across both IP and `MachineId`.
- **Reliable Same-Network Auto-Connect:** Refreshes Host UDP broadcast endpoints dynamically after Windows boot/Wi-Fi changes, sends Android active UDP discovery probes from the bound socket (`52709`) including direct unicast to the last known PC IP, preserves `MachineId` across mDNS/manual connect, and re-arms auto-connect on background resume or host return.

## Highlights in v1.10.0
- **Windows Start-in-Tray & Single-Instance Mode:**
  - Starts directly in the system tray (`FlexDisplay - Running in background`) with zero taskbar button and zero window flash.
  - Closing the main window hides it cleanly to the tray without interrupting active sessions; use **Open FlexDisplay** (or double-click the tray icon) to reopen and **Exit** in the tray menu to quit. Single-instance coordination prevents duplicate processes and duplicate tray icons.
- **Android Mini-Screen Viewer (Picture-in-Picture):**
  - Automatically enters a small floating PiP window when pressing Home, Recents, or opening other apps (with **Auto Mini: ON/OFF** and **Mini Screen** buttons in the tablet panel), keeping the live desktop stream running while the rest of the Android device remains usable, plus a PiP Speaker toggle and Settings permission guidance when disabled.
- **Connected-State Host Freeze Fix & Simple Speaker ON/OFF Audio Revert:**
  - Preserves all v1.9.2 connected-state responsiveness fixes (`<1 ms` steady-state snapshot updates, non-blocking disconnect/close, Mirror mouse-hook Host window exemption) and the clean simple `Speaker ON/OFF` Audio tab.

## Highlights in v1.9.2
- **Connected-State Desktop Host Responsiveness Fix:**
  - Removed 1+ second UI-thread freezes caused by repeated display enumeration, `.comhost.dll`/registry probing, and redundant UI rebuilds during active connections (`UpdateSnapshotUi` connected steady-state reduced from ~1,011–1,431 ms to <1 ms).
  - Moved `Disconnect`, `DisconnectAll`, and application exit (`Close` / tray quit) teardown off the WPF UI thread so the window responds and closes immediately even while streaming.
  - Prevented `MouseHookInterceptor` from intercepting mouse clicks over FlexDisplay Host's own window in Mirror mode.
- **Audio Reverted to Simple Speaker ON/OFF:**
  - Removed per-app routing, `Auto Follow-the-App`, manual pins, connected audio device listing/classification, and the Audio Diagnostic Trail. `Control Center → Audio` now presents only the simple **Speaker ON/OFF** toggle backed by standard WASAPI endpoint loopback, and cleans up any leftover per-session mute journal on startup.

## Highlights in v1.9.1
- **Sole-Connected-Device & Live Speaker Switching Audio Fix (`Control Center → Audio`):**
  - Automatically routes sound to the Tablet Speaker with zero manual pins required whenever only the Tablet Speaker is attached.
  - Fixes silent audio during `Tablet Speaker Only` switching by removing `ISimpleAudioVolume.SetMute` on tablet-routed sessions (which silenced Windows `VAD\Process_Loopback` upstream) and using hardware endpoint mute where supported.
  - Eliminates silent packet discard in `perAppIsolationMode`, adds immediate pin-change capture wakeup & Android queue flush on `Separate PC / Monitor Only` switch, and restores stale session mutes cleanly.
  - Adds a real-time **Live Audio Diagnostic Trail** card showing active connected/default output, capture engine state (`Process Loopback` / `Endpoint Loopback` / errors & HRESULT), Host captured/sent counters, and Android-side live `AudioManager` focus/volume/muted/frames stats.

## Highlights in v1.9.0
- **Audio Model & Per-Application Speaker Routing (Control Center → Audio):**
  - **Connected Output Device Check:** Lists only actually connected speakers/headsets/HDMI/DisplayPort monitors and connected FlexDisplay tablet sessions, classified into **Directly connected**, **Via laptop/desktop monitor (display audio)**, **Via connected tablet / FlexDisplay session**, or **Other connected source**, refreshing automatically on connect/disconnect/hot-plug.
  - **Per-App Speaker Routing:** Assign any active playing application to **Tablet Speaker Only**, **Separate PC / Monitor Only**, or **Both Speakers** during live playback using Windows 10/11 WASAPI Process Loopback (`VAD\Process_Loopback`) + per-session `ISimpleAudioVolume` isolation.
  - **Auto Follow-the-App & Manual Pin Priority:** Unpinned apps moved onto the Tablet extended display automatically route to the Tablet Speaker and return to the PC speaker when moved back; manual pins always win over Auto Follow until cleared. Preserves the existing **Speaker ON/OFF** control.
- **Direct In-App Update Fix:**
  - Enabled in-app **Check for Updates** directly inside Android's active viewer **Updates & About** menu (in addition to `MainActivity` and Desktop's `Settings > Update > Devices & Multi-Monitor > Request Update`), added cross-host HTTPS CDN redirect chasing for GitHub Releases APK downloads, added Windows `Setup --update` file-lock retry stability, and excluded update manifest DTOs from Obfuscar property renaming.
