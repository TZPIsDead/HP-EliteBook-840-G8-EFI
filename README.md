# HP EliteBook 840 G8 – OpenCore EFI (Tested macOS Sequoia 15 aswell as Ventura)

**Hardware:** i7-1165G7 · Iris Xe · Intel AX210 · booted from external USB SSD
**OpenCore:** 1.0.8 · **SMBIOS:** MacBookPro16,2
**Based on:** [labrouss/EliteBook840G8](https://github.com/labrouss/EliteBook840G8)

## Before use
1. Generate your own serials with GenSMBIOS/macserial and fill `PlatformInfo > Generic` (SystemSerialNumber, MLB, SystemUUID, ROM) — they are blank here.
2. BIOS: DVMT pre-alloc (Video memory) **128 MB** — 512 MB causes boot.efi STOP 0x16.
3. Install the WhateverXe pkg matching your macOS version.

## Works
Graphics accel (WhateverXe), Wi-Fi (AirportItlwm), Bluetooth, keyboard, trackpad movement, brightness, Handoff, trackpad physical click, keyboard backlight (Control issues though).

## Not working / WIP
Fingerprint, camera, trackpad physical click, mic (WIP), AirDrop.

## Files
- `config.plist` – active
- `config-fallback-no-graphics.plist` – rollback, WhateverXe off, verbose
- `.efi` files are signed with my own Secure Boot db key; re-sign with yours or keep Secure Boot off.
