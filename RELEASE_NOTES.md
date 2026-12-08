# FlexDisplay v1.5.0 Release Notes

**Release Date:** 2026-12-08  
**Versions:** Windows Host v1.5.0 (`build 140`) • Android APK v1.5.0 (`versionCode 19`)  
**Developer:** Simanchala Patra | **Copyright:** © 2026 Simanchala Patra. All Rights Reserved.  

---

## What's New in v1.5.0

### 1. Virtual Webcam Pipe Security, Multi-Format Output & True Webcam Only Mode
- Added `ALL APPLICATION PACKAGES` (`S-1-15-2-1`) and `LOCAL SYSTEM` (`S-1-5-18`) ACLs alongside `LOCAL SERVICE` (`S-1-5-19`) on the camera IPC pipe (`CameraIpcProtocol.CreateServerPipe`) so FrameServer, UWP (`Windows Camera`), and sandboxed browsers can read live decoded video without `ACCESS_DENIED`.
- Fixed **Webcam Only** mode (`FlexDisplayServer`) to skip activating `MttVDD` virtual displays and cleanly restore desktop monitor topology when switching to Webcam Only.
- Preserved v1.3/v1.4 Media Foundation + DirectShow `NV12 / YUY2 / RGB32` + aspect-preserving portrait scaling, Auto quality, `15 / 24 / 30 / 60 FPS`, real-time Flip H/V + Rotation (`Both / PreviewOnly / VirtualWebcamOnly`), and 9-state external consumer monitoring (`InUse`, `Streaming`, etc.).

### 2. Automatic Follow Display ON & Same-Browser Two-Window Chrome Audio Isolation
- **Automatic Follow Display** is now enabled by default for extended displays while preserving native V1.2.4 lossless PCM16 clarity whenever apps play on the PC monitor or routing is disabled via **Remove Routing** / **Reset to Windows Default**.
- Added authenticated loopback **Browser Tab Audio Router** (`127.0.0.1:52715`) + optional user-consented MV3 extension (`Extensions\FlexDisplay.ChromeTabAudioRouter` packaged as `ChromeTabAudioExtension`) and **Launch Isolated Browser Window** helper so two Chrome YouTube windows playing across PC and Tablet monitors isolate audio with zero leakage and automatically switch destinations when exchanged.
- Preserved dynamic `IMMDeviceEnumerator` endpoint discovery, per-display Speaker Manager assignments (`Tablet / Mobile / Android TV / Google TV / PC / Multiple / Mute`), individual app mixer overrides, and crash-safe `audio_recovery_journal.json` restoration.

### 3. Android TV & Operator Box Refinements
- Camera controls are completely hidden (`View.GONE`) on camera-less Android TV / Google TV / Airtel Xstream boxes (`!hasAnyCamera`) for clean 5-way D-Pad remote navigation, while preserving single universal signed APK compatibility across Mobile, Tablet, and TV.
