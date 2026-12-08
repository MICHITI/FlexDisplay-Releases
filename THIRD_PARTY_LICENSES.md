# Third-Party Licenses and Open-Source Notices

FlexDisplay itself is **proprietary closed-source freeware** (`Copyright © 2026 Simanchala Patra. All Rights Reserved.`).  
The third-party components below are distributed with or utilized by FlexDisplay binaries in accordance with their respective permissive licenses. **Zero GPL, AGPL, or LGPL copyleft dependencies are bundled or linked.**

| Component | Version | License | Platform | Attribution / Upstream |
| --- | --- | --- | --- | --- |
| **Virtual Display Driver (`MttVDD`)** | `26.12.3` (SignPath-signed) | MIT | Windows Driver | Copyright (c) VirtualDrivers (`https://github.com/VirtualDrivers/Virtual-Display-Driver`) — unmodified signed binaries |
| **BouncyCastle.Cryptography** | `2.7.0` | MIT | Windows Host/Protocol | Legion of the Bouncy Castle Inc. (`https://www.bouncycastle.org/csharp/`) |
| **Bouncy Castle Provider (`bcprov-jdk18on`)** | `1.79` | MIT | Android Client | Legion of the Bouncy Castle Inc. (`https://www.bouncycastle.org/`) |
| **Vortice.Windows (`Vortice.Direct3D11`, `Vortice.DXGI`, `Vortice.MediaFoundation`, `Vortice.Mathematics`, `SharpGen.Runtime`)** | `3.8.3` | MIT | Windows Streaming & VirtualCamera | Amer Koleci & contributors (`https://github.com/amerkoleci/Vortice.Windows`) |
| **System.Drawing.Common** | `8.0.11` | MIT | Windows Streaming / JPEG | Microsoft / .NET Foundation (`https://github.com/dotnet/runtime`) |
| **AndroidX (`core-ktx`, `appcompat`, `constraintlayout`)** | `1.13.1` / `1.7.0` / `2.1.4` | Apache-2.0 | Android Client | The Android Open Source Project |
| **Material Components for Android** | `1.12.0` | Apache-2.0 | Android Client | Google LLC / Material Components |
| **Kotlin Standard Library (`kotlin-stdlib`)** | `1.9.x` / `2.x` | Apache-2.0 | Android Client | JetBrains s.r.o. |
| **Android `org.json` / OS Media APIs / Windows Media Foundation** | OS / SDK | Apache-2.0 / System | Platform | Built-in OS & SDK libraries |

---

## Permissive License Compliance Summary
- **MIT License (BouncyCastle, Vortice, SharpGen, System.Drawing.Common, MttVDD):** Permits closed-source proprietary binary redistribution provided copyright and MIT permission notices remain intact in `THIRD_PARTY_LICENSES.md`. `MttVDD` driver binaries are included completely unmodified with their original SignPath signature intact.
- **Apache License 2.0 (AndroidX, Material, Kotlin):** Permits closed-source proprietary binary redistribution provided attribution and Apache-2.0 notice obligations are preserved for end users.
- **Obfuscar (`2.2.50`, MIT):** Build-time tool only (installed at `D:\Software Program\Obfuscar`); not redistributed in release artifacts.
