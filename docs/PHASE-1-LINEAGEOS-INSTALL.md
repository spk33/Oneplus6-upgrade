# Phase 1 — Installing LineageOS 22.2 & Google Apps (OnePlus 6 `enchilada`)

> **Before starting:** Make sure every item in [Phase 0 — Prerequisites](PHASE-0-PREREQUISITES.md) is done, your phone is plugged into your PC in **Fastboot Mode**, and your PowerShell window is inside the project folder:
> ```powershell
> cd "D:\Oneplus 6  DEVICE UPGRADE\Oneplus6-upgrade"
> $pt = "$env:LOCALAPPDATA\Microsoft\WinGet\Packages\Google.PlatformTools_Microsoft.Winget.Source_8wekyb3d8bbwe\platform-tools"
> $env:Path = "$pt;$env:Path"
> fastboot devices
> ```
> You should see `<serial>    fastboot`. Do **not** unplug the USB cable until Phase 1 finishes.

---

## Step 1.1 — Flash `dtbo.img` (Required Hardware Partition)

**On PC (PowerShell):**

```powershell
fastboot flash dtbo "LineageOS ROM\dtbo.img"
fastboot reboot bootloader
```

**What happens on the phone:**
- With Platform-Tools `37.0.4`, you may see `Fetching super ... FAILED (fetch:super:...: remote: 'unknown command')` right before `Sending 'dtbo'` — **this is harmless and normal** on OnePlus 6 (it does not use dynamic `super` partitions), as long as `Sending 'dtbo' ... OKAY` and `Writing 'dtbo' ... OKAY` succeed.
- The screen flashes black for a second and boots right back into **Fastboot Mode**.
- Wait until Fastboot Mode appears again before running the next command.

---

## Step 1.2 — Flash Lineage Recovery (`boot.img`)

**On PC (PowerShell):**

```powershell
fastboot flash boot "LineageOS ROM\boot.img"
```

**On your phone (using physical buttons):**
1. Do **not** tap `Start` (that boots the old system and overwrites recovery).
2. Press **Volume Up** or **Volume Down** until the big text at the top changes to **`Recovery mode`**.
3. Press the **Power** button once to select it.
4. Wait ~10–15 seconds. You should see the **LineageOS Recovery** screen (teal/black menu with the LineageOS logo at the top).
   - *Note:* If you do NOT see the LineageOS logo, power off, hold **Volume Up + Power**, and repeat Step 1.2.

---

## Step 1.3 — Format Data (Required Clean Wipe)

> ⚠️ **This permanently erases all internal storage, apps, and encryption keys so LineageOS can boot cleanly.**

**On your phone (touchscreen or Volume + Power buttons):**
1. Tap **Factory reset**.
2. Tap **Format data / factory reset**.
3. Tap **Format data** to confirm, and wait a few seconds for *"Data wipe complete"* at the bottom.
4. Tap the **back arrow (`←`)** in the top-left corner to return to the main Recovery menu.

---

## Step 1.4 — Sideload LineageOS 22.2

**On your phone:**
1. Tap **Apply update**.
2. Tap **Apply from ADB**.
   - The screen will say *"Now send the package you want to apply to the device with `adb sideload <filename>`..."*

**On PC (PowerShell):**

First verify Windows sees the phone in sideload mode:

```powershell
adb devices
```

You should see `<serial>    sideload`. *(If nothing shows up, see the [Windows ADB Sideload Driver Fix](#troubleshooting) at the bottom of this guide.)*

Now send the LineageOS ROM zip:

```powershell
adb -d sideload "LineageOS ROM\lineage-22.2-20261209-nightly-enchilada-signed.zip"
```

**What to expect (takes ~3–5 minutes):**
- The progress percentage on PC will count up slowly (`Step 1/2`, `Step 2/2`).
- **Normal behavior:** When it finishes, PC usually prints `Total xfer: 1.00x`, **OR** it may stop at **`47%`** and print:
  - `adb: failed to read command: Success` or
  - `adb: failed to read command: No error` or `Undefined error: 0`
  - **All of those mean it SUCCEEDED!** Look at your phone screen to confirm it finished without red errors.

### ⚠️ CRITICAL ON-PHONE STEP — Do NOT Reboot to System Yet!

Right after the ROM finishes installing, Lineage Recovery will ask:
> *"To install additional packages, you need to reboot recovery first. Do you want to reboot to recovery now?"*

- Tap **Yes**!
- *(Why? A/B phones like the OnePlus 6 install the new ROM to the inactive slot. Rebooting to recovery switches to the new slot so Google Apps install into the right place.)*
- Wait ~10–15 seconds for Lineage Recovery to reload.

---

## Step 1.5 — Sideload MindTheGapps 15.0 (Google Apps)

> ⚠️ **Do not skip this or boot into Android first!** GApps must be flashed right now before the first boot, or Play Store & BHIM will crash until you factory reset again.

**On your phone (after Recovery reloads):**
1. Tap **Apply update**.
2. Tap **Apply from ADB**.

**On PC (PowerShell):**

```powershell
adb -d sideload "LineageOS ROM\MindTheGapps-15.0.0-arm64-20260915_032013.zip"
```

### ⚠️ Expected Signature Warning on Phone Screen

Partway through sideloading MindTheGapps, your phone will pause and display:
> **"Signature verification failed. Install anyway?"**

- Tap **Yes**!
- *(Why? Official Lineage Recovery only carries LineageOS's signing key, whereas MindTheGapps is signed by the MindTheGapps maintainers. This prompt is 100% expected and safe for verified MindTheGapps packages.)*

Wait until installation completes (`Install completed with status 0` on phone).

---

## Step 1.6 — First Boot Into LineageOS 22.2

**On your phone:**
1. Tap the **back arrow (`←`)** in the top-left corner to return to the main Recovery menu.
2. Tap **Reboot system now**.
3. You may now unplug the USB cable if you like (or keep it plugged in for charging).

**What happens during first boot:**
1. You will see the standard OnePlus **"The boot loader is unlocked and software integrity cannot be guaranteed"** warning screen — this is permanent on unlocked OnePlus 6 devices and completely normal. Wait ~5 seconds (do not press anything) and it continues automatically.
2. The **LineageOS animated boot logo** (curved line with a moving circle) will appear.
3. **Be patient:** First boot typically takes **3 to 8 minutes** (up to 15 minutes max).
4. When finished, the **Android 15 / LineageOS Welcome Setup** screen will appear!

---

## Step 1.7 — Quick First-Boot Setup Checklist (On Phone)

Complete the Android setup wizard:
1. Connect to **Wi-Fi** (and sign in to your Google account if prompted, or skip and sign in via Play Store later).
2. Set a **screen lock PIN / Fingerprint**.
3. Verify basic hardware works before Phase 2:
   - Wi-Fi & mobile data / calls / SMS
   - Rear & front cameras
   - Sound (speaker + headphone jack)
   - Google Play Store opens
4. Enable **Developer Options & USB Debugging** again (for Phase 2):
   - **Settings → About phone** → tap **Build number** 7 times.
   - **Settings → System → Developer options** → turn ON **USB debugging**.

---

## Troubleshooting

| Symptom | Cause | Fix |
| :--- | :--- | :--- |
| `adb devices` is empty during **Apply from ADB** (`sideload`) | Windows lacks the Android ADB Interface driver for Recovery | Open **Windows Settings → Windows Update → Advanced options → Optional updates → Driver updates** and install the Android/Google ADB driver; or open **Device Manager**, find the device with a yellow triangle (`enchilada` / `Android`), right-click **Update driver → Browse my computer → Let me pick → Android Device → Android ADB Interface**. |
| `adb sideload` stops at **47%** with `failed to read command: Success` | Normal A/B sideload completion quirk in `adb` | Check your phone screen — if it asks to reboot recovery or says install completed, it **succeeded**. |
| Phone gets stuck on LineageOS boot logo for **> 15 minutes** or lands in **Qualcomm CrashDump Mode** | Missed `Format data / factory reset`, mismatched A/B slot firmware (not OxygenOS 11 on both slots), or rebooted before flashing GApps | Hold **Volume Up + Power** to return to Fastboot → enter `Recovery mode` → run **Factory reset → Format data / factory reset** and re-flash ROM + GApps. If CrashDump persists due to old slot firmware, flash OxygenOS 11 firmware images via **Advanced → Enter fastboot** (`fastboot flash --slot=all ...` per [LineageOS fw_update](https://wiki.lineageos.org/devices/enchilada/fw_update/)), or recover to factory stock using **MSMDownloadTool** in EDL mode (**Volume Up + Volume Down** while plugging USB). |
| Play Store missing or Google Play Services crashing | Forgot to tap **Yes** on reboot-to-recovery between ROM and GApps, or booted before flashing GApps | Boot to Recovery, run **Format data / factory reset**, sideload LineageOS, tap **Yes** to reboot recovery, then sideload MindTheGapps. |

> **Tip on EFS & `persist` Backup:** Because OnePlus 6 (`enchilada`) stores IMEI/radio data in EFS (`modemst1`/`modemst2`/`fsc`/`fsg`) and sensor calibrations in `persist`, **never** erase those partitions. Once we root with Magisk in **Phase 2**, we will back them up directly to your PC without needing TWRP.

---

**Next:** Proceed to **Phase 2 — Magisk Root, Play Integrity & BHIM Banking Setup** *(documented after Phase 1 completes)*.
