# FlexDisplay v1.5.0 User Manual

**Extend Your Screen. Expand Your Workspace.**  
**Developer:** Simanchala Patra | **License:** Proprietary Closed-Source Freeware  

---

## 1. Installation & Desktop Folder
- **Windows Host:** Run `C:\Users\JMC PC\Desktop\FlexDisplay Setup\FlexDisplay-Setup.exe` (self-contained Windows 10/11 x64 installer). Approve Administrator UAC elevation so **MttVDD** virtual display driver, Firewall rules, and **FlexDisplay Camera** (`HKLM`) COM registration install cleanly.
- **Android Mobile / Tablet / TV (`FlexDisplay.apk`):** Install `FlexDisplay.apk` from the Desktop folder or via LAN HTTP URL (`http://<PC-IP>:8088/FlexDisplay.apk`).

## 2. Operating Modes (Display / Webcam)
From **Control Center**:
- **Display Only:** Wireless monitor streaming only; tablet camera stays OFF.
- **Display + Webcam:** Simultaneous wireless extended/mirrored display and **FlexDisplay Camera**.
- **Webcam Only (Pause Screen):** Streams Android camera to Windows **FlexDisplay Camera** (Zoom, Google Meet, Microsoft Teams, OBS, Windows Camera, Chrome, Edge, Discord, WhatsApp) **without activating the virtual display**.

## 3. Desktop Camera Controls
- Toggle **Virtual Webcam ON/OFF** and **Camera ON/OFF** (always requires Android consent).
- Use **Flip Horizontal**, **Flip Vertical**, **Rotate 0° / 90° / 180° / 270° / Auto**, **Reset Orientation**, and choose **Preview Only**, **Virtual Webcam Output Only**, or **Both**.
- If external apps cannot start **FlexDisplay Camera**, click **Repair Virtual Cam (Admin)** once and approve the Windows UAC prompt, then click **Test Virtual Cam**.

## 4. Speaker Manager (Follow Display & Chrome Tab Router)
- **Follow Display (Default ON):** Moving an app (e.g., VLC, KMPlayer) between PC Monitor (`Display 1`) and Tablet/TV Extended Monitor (`Display 2+`) automatically switches its audio route.
- **Per-Display & Per-App Controls:** Choose `Windows Default`, `PC Speaker`, `Tablet Speaker`, `Mobile Speaker`, `Android TV Speaker`, `Google TV Speaker`, `Both Speakers`, `Multiple Speakers`, or `Mute`, adjust per-display/per-app volume sliders, click **Test**, **Apply Routing**, **Remove Routing**, or **Reset to Windows Default**.
- **Two Chrome Windows YouTube Isolation:** Click **Chrome Tab Audio Extension Folder** to load the optional consented MV3 extension on `chrome://extensions` (connect with your Pairing PIN on `127.0.0.1:52715`), or click **Launch Isolated Browser Window**.
