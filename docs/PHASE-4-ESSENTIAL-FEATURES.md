# Phase 4 — Essential Features & Daily-Driver Setup *(Goal 4)*

> **Status:** **Installed & Documented** — Installed **BSG GCam (`MGC_8.1.101_A9_GV2b_snap.apk`)**, **AdAway (`v6.1.4`)** with Magisk root pre-granted (`hosts` module active), **BCR (`v3.12`) + BCR-GUI (`v1.16.0`)**, and verified native **LineageOS Charging Control** (`vendor.lineage.health.IChargingControl`) is built into `enchilada`.  
> **Guideline:** Keep your total Magisk module count as small as possible. Fewer modules = fewer detection surfaces for BHIM/banking apps and cleaner weekly LineageOS OTA updates.

---

## Recommended Mods & Tools Summary (Links & Ratings)

| Tool / Mod & Official Link | Root Needed? | Rating / GitHub Stars | Purpose |
| :--- | :---: | :--- | :--- |
| **BSG GCam `8.1`** ([Celso Azevedo BSG MGC_8.1](https://www.celsoazevedo.com/files/android/google-camera/dev-bsg/f/dl88/) · [Configs](https://www.celsoazevedo.com/files/android/google-camera/f/configs-bsg-00/)) | **No** | ⭐ **Must-Have** | Massive HDR+, dynamic range & night-photo upgrade over stock Aperture (`org.codeaurora.snapcam`) |
| **AdAway `v6.1.4`** ([AdAway/AdAway](https://github.com/AdAway/AdAway)) | **Yes** *(for Root mode)* | ⭐ **Top Pick** · ★ `9,746` | System-wide ad blocking via `/etc/hosts` without occupying the VPN slot |
| **Systemless Hosts Helper** ([symbuzzer/systemless-hosts-KernelSU-module](https://github.com/symbuzzer/systemless-hosts-KernelSU-module)) | **Yes** | 👍 **Helpful Fix** · ★ `656` (`v1.2.2`) | Only needed if Magisk's built-in `hosts` module fails to write |
| **LineageOS Charging Control** *(Built-in)* | **No** | ⭐ **Installed / Native** | Native 80% / scheduled charge cap (`vendor.lineage.health.IChargingControl`) |
| **ACC** ([VR-25/acc](https://github.com/VR-25/acc)) + **AccA GUI** ([MatteCarra/AccA](https://github.com/MatteCarra/AccA)) | **Yes** | 👍 **Optional (Thermal)** · ★ `2,493` / ★ `1,408` | Alternative charge cap + temperature-based throttling *(do not run alongside LineageOS Charging Control)* |
| **BCR `v3.12`** ([chenxiaolong/BCR](https://github.com/chenxiaolong/BCR)) + **BCR-GUI `v1.16.0`** ([nicorac/bcr-gui](https://github.com/nicorac/bcr-gui)) | **Yes** | ⭐ **Top Pick** · ★ `2,999` / ★ `390` | Silent, automatic native call recording (`OGG`/`Opus`/`FLAC`) |

*(Root & BHIM banking stack links — [Magisk](https://github.com/topjohnwu/Magisk) ★ `64,763`, [ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext) ★ `11,458` / [ReZygisk](https://github.com/PerformanC/ReZygisk) ★ `4,228`, [PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork) ★ `4,777`, [TrickyStore](https://github.com/5ec1cff/TrickyStore) ★ `6,553`, [Tricky Addon](https://github.com/KOWX712/Tricky-Addon-Update-Target-List) ★ `3,586`, [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) ★ `4,601` — will be covered in detail in **Phase 2**.)*

---

## 1. Google Camera (GCam) + OnePlus 6 XML Config *(No Root Required)*

LineageOS's built-in **Aperture** camera works reliably, but **GCam** dramatically improves HDR+, dynamic range, night sight, and detail on the OnePlus 6's Snapdragon 845.

- **Download:** [BSG `MGC_8.1.101_A9_GV2b`](https://www.celsoazevedo.com/files/android/google-camera/dev-bsg/f/dl88/) (`MGC_8.1.101_A9_GV2b_snap.apk`, package `org.codeaurora.snapcam` for Snapdragon OnePlus devices) and [OnePlus 6/6T XML configs](https://www.celsoazevedo.com/files/android/google-camera/f/configs-bsg-00/) (e.g., `⚖️_OP6&6T-Balanced.xml` or `BeamingSG_final.xml`).
- **How to load the `.xml` config:**
  1. Install the GCam APK and grant Camera/Mic/Location permissions.
  2. Grant **All files access** (`Files and media`) in App Info if loading configs fails.
  3. Place the `.xml` config in the folder expected by that GCam build (commonly `/Downloads/Configs8/` or `/GCam/Configs8/`).
  4. Double-tap the dark area beside the shutter button → select the OnePlus 6 XML → tap **Restore**.

---

## 2. AdAway in Root Mode *(System-Wide Ad Blocking Without a VPN)*

Many Indian banking & UPI apps (including BHIM) block or warn when an active **VPN** is running (which breaks VPN-based ad blockers like DNS66/Blokada/AdGuard). [AdAway](https://github.com/AdAway/AdAway) in **Root Mode** writes directly to a systemless `/etc/hosts` file instead of using the Android VPN slot.

1. In **Magisk → Settings**, enable **Systemless hosts** (and reboot).
   - *(If Magisk `v31.1` reports a read-only hosts error in AdAway, flash [symbuzzer/systemless-hosts-KernelSU-module](https://github.com/symbuzzer/systemless-hosts-KernelSU-module) `v1.2.2` in Magisk → Modules and reboot.)*
2. Install **AdAway** (from GitHub Releases or F-Droid) → choose **Root-based ad blocker** → apply hosts and reboot once if prompted.
3. Also add AdAway's package to your [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) blacklist for BHIM so BHIM cannot scan for it.

---

## 3. Battery Health Protection *(Charge Limiting)*

The OnePlus 6's 3300 mAh battery ages quickly if held at 100% overnight.

- **Option A — Built-in LineageOS Charging Control (Try This First — Zero Modules!):**
  - Go to **Settings → Battery → Charging control** on LineageOS 22.2. You can set a **target charge limit (e.g., 80%)** or scheduled charging natively without adding any Magisk module.
- **Option B — ACC ([VR-25/acc](https://github.com/VR-25/acc)) + AccA GUI ([MatteCarra/AccA](https://github.com/MatteCarra/AccA)):**
  - Use only if you want advanced **temperature-based current throttling** in addition to an 80–85% cap.
  - Flash `acc` (`v2023.10.16`) in Magisk → install the companion **AccA (ACC Settings)** app → set charge limit (e.g., pause at 80%, resume at 75%) and thermal cutoff.

---

## 4. Basic Call Recorder (`BCR`) + `BCR-GUI` *(Magisk Module)*

[chenxiaolong/BCR](https://github.com/chenxiaolong/BCR) (`v3.12`) adds silent, automatic native call recording in OGG/Opus or lossless FLAC with **zero internet permissions**.

- **Important LineageOS + Root-Hiding Tip:**
  1. Flash the `BCR` zip in Magisk.
  2. Because root-hiding (Zygisk/Shamiko/HMA-OSS) is active for banking apps, if the BCR app isn't visible or crashes, manually extract and install the `.apk` from inside the BCR zip.
  3. Optionally install [nicorac/bcr-gui](https://github.com/nicorac/bcr-gui) (also on IzzyOnDroid) for an easy playback, search, and filename-template UI.

---

## 5. Built-In OnePlus 6 LineageOS Essentials (No Extra Apps Needed)

Check these native LineageOS 22.2 settings right after Phase 1:
- **Alert Slider:** **Settings → System → Buttons → Additional buttons** (configure Ring / Vibrate / Silent positions).
- **Display & Notch:** **Settings → Display** (LiveDisplay / Night Light, Ambient Display, notch/status bar padding).
- **Button & Gesture Navigation:** **Settings → System → Gestures** (3-button or gesture nav, three-finger swipe screenshot, power menu torch).
- **Weekly OTA Updates:** **Settings → System → Updater** *(Note: when rooted with Magisk, follow the Phase 2 OTA procedure — install OTA, do NOT reboot yet, open Magisk → Install → Install to Inactive Slot (After OTA), then reboot)*.

---

## Mods to **Skip** on OnePlus 6 (Android 15)

- **Dual / Stereo Earpiece Speaker Mods:** Old XDA `mixer_paths` mods that push media through the top call earpiece frequently break audio routing on Android 15 and risk physically damaging the earpiece speaker at high volume.
- **"Performance / Gaming / RAM Booster" Magisk Modules:** Usually tweak kernel sysctls blindly, increase Snapdragon 845 heat/battery drain, and raise bootloop risk during monthly LineageOS updates.
