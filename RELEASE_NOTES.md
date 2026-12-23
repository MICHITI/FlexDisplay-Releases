# FlexDisplay v1.8.5 Release Notes

**Release Date:** 2026-12-23  
**Versions:** Windows Host `v1.8.5` (`Build 162`) • Android APK `v1.8.5` (`versionCode 41`)  
**Official Website:** [`https://michiti.github.io/FlexDisplay-Releases/`](https://michiti.github.io/FlexDisplay-Releases/)

## Highlights in v1.8.5
- **Auto-Connect for Paired / Trusted Devices on Same LAN:**
  - When Windows Host and Android viewer run on the same network, UDP (`52709`) / mDNS (`_flexdisplay._tcp.`) discovery matches previously paired devices by `machineId` or IP in `SecureTokenStore` via `TrustedAutoConnectPolicy` and connects automatically without manual taps or re-pairing.
  - Unknown or unpaired devices never auto-connect and continue through standard PIN pairing (`Require PIN`, `New PIN`, and `Clear Trusted` preserved).
- **Camera Flip (Horizontal Flip & Vertical Flip — Zero Rotation):**
  - Replaced Horizontal/Vertical orientation buttons with independent **Horizontal Flip** (left-right mirror) and **Vertical Flip** (top-bottom mirror) controls on Camera 1 and Camera 2, applying simultaneously to Live Preview and Virtual Camera output without rotating or changing aspect ratio.
- **Display Tab Modes Icons Matched to Dashboard:**
  - Unified `DisplayModeTileButton` icon triggers by tile content (`Extend Display`, `Mirror Display`, `Multi Mode`, `Restore Original`) so Control Center → Display → Modes uses the exact same icons, sizing, and selection styling as Dashboard → Display Modes.
