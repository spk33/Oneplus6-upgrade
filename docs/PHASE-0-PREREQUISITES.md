# Phase 0 — Prerequisites, Device Prep & Pre-Flash Checklist

> **Who this is for:** Anyone upgrading a **OnePlus 6 (`enchilada`)** from stock OxygenOS to **LineageOS 22.2 (Android 15)** — written in plain, step-by-step terms for both **your phone** and **your Windows PC**.

---

## Before You Start: Important Warnings & OnePlus 6 Safety Rules

1. **Everything on the phone will be erased.** Back up photos, WhatsApp chats, downloads, and authenticator codes to your PC or Google Drive first.
2. **Stock Android 11 Firmware Required (Both A/B Slots):** Your OnePlus 6 **must** have been updated to official **OxygenOS 11 (Android 11)** before installing LineageOS 22.2. Because OnePlus 6 uses **A/B slots (`_a` / `_b`)**, if only one slot ever received OxygenOS 11 via OTA, switching slots can fail or cause broken Wi-Fi/calls/CrashDump. *(If you are unsure whether both slots have Android 11 firmware, see the [official LineageOS firmware update guide](https://wiki.lineageos.org/devices/enchilada/fw_update/) using `fastboot flash --slot=all` inside LineageOS Recovery's fastbootd mode.)*
3. **NEVER Erase `persist` or EFS (`modemst1` / `modemst2` / `fsc` / `fsg`):**
   - **`modemst1` / `modemst2` / `fsc` / `fsg` (EFS)** hold your device's **IMEI and cellular radio calibration**.
   - **`persist`** holds hardware **sensor & calibration data** (fingerprint/gyro/DRM).
   - **Rule:** Never run `fastboot erase persist` or wipe EFS partitions. (In **Phase 2**, once rooted, we also document how to back up EFS & `persist` safely to your PC, or you can temporarily `fastboot boot twrp.img` to create an EFS backup without overwriting Lineage Recovery.)
4. **Use Official Lineage Recovery (`boot.img`), NOT Permanent TWRP:** While older guides (such as XDA thread `3792643`) used TWRP, modern official LineageOS 22.2 (`enchilada`, XDA thread `4656607`) **requires official Lineage Recovery (`boot.img`)** for clean Android 15 decryption, A/B sideloading, and automatic weekly OTA updates.
5. **Emergency Safety Net (CrashDump / EDL Unbrick):** If you ever hit **Qualcomm CrashDump Mode** due to a bad flash, the OnePlus 6 is virtually unbrickable — you can restore factory OxygenOS via **MSMDownloadTool** in **EDL Mode** (power off completely, then hold **Volume Up + Volume Down** together while plugging the USB cable into the PC).
6. **Charge your phone above 60%** and use a reliable **USB data cable** (avoid loose ports or unpowered USB hubs).

**References:**
- [Official LineageOS Wiki — OnePlus 6 (`enchilada`)](https://wiki.lineageos.org/devices/enchilada/install/)
- [XDA Official LineageOS Thread (`4656607`)](https://xdaforums.com/t/rom-official-enchilada-lineageos.4656607/)
- [XDA OnePlus 6 Bootloader / TWRP / EFS Backup Guide (`3792643`)](https://xdaforums.com/t/oneplus-6-unlock-bootloader-flash-twrp-root-nandroid-efs-backup.3792643/)

---

## Part A — Steps on Your Phone (Before Connecting to PC)

*(If your phone is already wiped, unlocked, and sitting in Fastboot Mode, you have already completed Part A — verify your checklist below and skip to Part B.)*

1. **Check Android version:**
   - Open **Settings → About phone → Android version** and confirm it says **11** (OxygenOS 11).
2. **Test calls, SMS, and mobile data:**
   - Make a quick test call and confirm VoLTE/SMS work on stock OxygenOS.
3. **Remove your Google account (avoids Factory Reset Protection lock):**
   - Open **Settings → Passwords & accounts** (or **Accounts**) → tap your Google account → **Remove account**.
4. **Enable Developer Options:**
   - Open **Settings → About phone** → tap **Build number** 7 times until you see *"You are now a developer!"*.
5. **Turn on OEM Unlocking & USB Debugging:**
   - Open **Settings → System → Developer options**.
   - Turn ON **OEM unlocking**.
   - Turn ON **USB debugging**.
6. **Power off the phone and enter Fastboot Mode:**
   - Hold the **Power** button → tap **Power off** and wait 5 seconds until the screen is completely black.
   - Now hold **Volume Up + Power** together until you see the **Fastboot Mode** screen (an Android/OnePlus screen showing `START`, `DEVICE STATE - locked` or `unlocked`).

---

## Part B — Steps on Your Windows PC

### B.1 — Install `adb` and `fastboot` (Platform-Tools)

Open **Windows PowerShell** and run:

```powershell
winget install -e --id Google.PlatformTools
```

Wait until you see `Successfully installed` (tested with **v37.0.4**).

#### ⚠️ Check That Windows Isn't Running an Older `adb` / `fastboot`

If you previously installed older tools (for example in `D:\adb-fastboot\` or `C:\adb\`), Windows may still run the old version first! Check with:

```powershell
where.exe adb
where.exe fastboot
adb version
fastboot --version
```

- **What you want to see:** Version `37.0.4` from `%LOCALAPPDATA%\Microsoft\WinGet\Packages\Google.PlatformTools_...`.
- **If you see an older version (like `34.0.0`):** Either remove the old folder from Windows *Environment Variables → Path* and open a new PowerShell window, **or** paste these 2 lines into your current PowerShell window so it uses `37.0.4` right away:

```powershell
$pt = "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\Google.PlatformTools_Microsoft.Winget.Source_8wekyb3d8bbwe\platform-tools"
$env:Path = "$pt;$env:Path"
adb version; fastboot --version
```

---

### B.2 — Connect Phone & Verify Fastboot Connection

Plug your OnePlus 6 (in **Fastboot Mode**) into your PC with a USB cable and run:

```powershell
fastboot devices
```

- **Expected output:** `<serial_number>    fastboot` (example: `1234abcd    fastboot`).
- **If nothing prints:**
  1. Try a different USB port (USB 2.0 or rear motherboard ports work best) or another cable.
  2. Open **Windows Settings → Windows Update → Advanced options → Optional updates → Driver updates** and install any **Google / OnePlus / Android Bootloader Interface** driver shown, or install the official Google USB Driver via Device Manager.

---

### B.3 — Unlock the Bootloader (Skip if Already `unlocked`)

Check the phone screen — look at the line **`DEVICE STATE`**:
- If it says **`unlocked`** (verified via `fastboot getvar all` → `unlocked:yes`), **skip this step!**
- If it says **`locked`**, run:
  ```powershell
  fastboot oem unlock
  ```
  - **On your phone screen:** Press **Volume Down** to highlight **UNLOCK THE BOOTLOADER**, then press **Power** to confirm.
  - The phone will wipe all data and reboot. Once wiped, power off and hold **Volume Up + Power** to re-enter **Fastboot Mode**.

---

### B.4 — Download the Required Files

Create a folder named `LineageOS ROM` inside this project folder and download:

1. **LineageOS 22.2 (OnePlus 6 `enchilada`)** from [download.lineageos.org/devices/enchilada/builds](https://download.lineageos.org/devices/enchilada/builds) (latest verified build: `2026-12-09`):
   - `lineage-22.2-20261209-nightly-enchilada-signed.zip` (the ROM)
   - `boot.img` (Lineage Recovery)
   - `dtbo.img` (Device Tree Blob Overlay — required for recovery)
2. **MindTheGapps 15.0 (ARM64)** from [MindTheGapps 15.0.0-arm64 Releases](https://github.com/MindTheGapps/15.0.0-arm64/releases) *(needed for Play Store, Google Services & BHIM UPI)*:
   - `MindTheGapps-15.0.0-arm64-20260915_032013.zip`

#### Verify File Checksums (Recommended — Catches Corrupted Downloads)

Run in PowerShell from the repo root:

```powershell
Get-FileHash "LineageOS ROM\*" -Algorithm SHA256 | ForEach-Object {
    "$(Split-Path $_.Path -Leaf): $($_.Hash.ToLower())"
}
```

Verified SHA-256 checksums (`2026-12-09` build + MindTheGapps `20260915`):

| File | Verified SHA-256 |
| :--- | :--- |
| `lineage-22.2-20261209-nightly-enchilada-signed.zip` | `f33319f1d126f310d7fe80ca9fa99e3cf1270674ed314bb49d851a34a174939b` |
| `boot.img` | `fb8eeaa391feb592183ac4f07534a1ef21938c010e3b4d88bb06ca9f0917b10e` |
| `dtbo.img` | `8aae6d5309a5d15db1840ad7777a24d6e15a348d93ba2d7d3b6037f8111a8583` |
| `MindTheGapps-15.0.0-arm64-20260915_032013.zip` | `e979601ef70b03d9214ea24ca7a103cb408ab102718fff38ec170a6ca03e263d` |

---

## Pre-Phase 1 Readiness Checklist

- [x] `Google.PlatformTools` (`37.0.4`) installed and PATH verified
- [x] Phone detected in Fastboot Mode (`<serial_number> fastboot`)
- [x] Bootloader `unlocked:yes` & battery healthy (`4208 mV`)
- [x] Official LineageOS 22.2 files downloaded and SHA-256 verified
- [x] MindTheGapps 15.0 ARM64 downloaded and SHA-256 verified
- [ ] Confirm phone was on OxygenOS Android 11 firmware + personal data backed up

**Next:** Proceed to [Phase 1 — Installing LineageOS 22.2 & Google Apps](PHASE-1-LINEAGEOS-INSTALL.md).
