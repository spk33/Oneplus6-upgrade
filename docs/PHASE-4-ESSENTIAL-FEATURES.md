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
  3. Place the `.xml` config in `/sdcard/Download/`, `/sdcard/Download/MGC_8.1.101_Configs/`, or `/sdcard/GCam/Configs8/`.
  4. Double-tap the dark area beside the shutter button (or open **Settings → Configs → Load**) → select `BeamingSG_final.xml` (or `OP6_6T-Balanced.xml`) → tap **Restore**. *(Verified on OnePlus 6 LineageOS 22.2: `BeamingSG_final.xml` loaded cleanly.)*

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
  2. Because root-hiding (`ZygiskNext` + `HMA-OSS`) is active for banking apps, if the BCR app isn't visible or crashes, manually extract and install the `.apk` from inside the BCR zip — and remember to add both `com.chiller3.bcr` (enable *Show system apps*, turn *Exclude system apps* OFF) and `com.github.nicorac.bcrgui` to your HMA-OSS banking blacklist.
  3. Optionally install [nicorac/bcr-gui](https://github.com/nicorac/bcr-gui) (also on IzzyOnDroid) for an easy playback, search, and filename-template UI.

---

## 5. Built-In OnePlus 6 LineageOS Essentials (No Extra Apps Needed)

Check these native LineageOS 22.2 settings right after Phase 1:
- **Alert Slider:** **Settings → System → Buttons → Additional buttons** (configure Ring / Vibrate / Silent positions).
- **Display & Notch:** **Settings → Display** (LiveDisplay / Night Light, Ambient Display, notch/status bar padding).
- **Button & Gesture Navigation:** **Settings → System → Gestures** (3-button or gesture nav, three-finger swipe screenshot, power menu torch).
- **Weekly OTA Updates:** **Settings → System → Updater** *(Note: when rooted with Magisk, follow the Phase 2 OTA procedure — install OTA, do NOT reboot yet, open Magisk → Install → Install to Inactive Slot (After OTA), then reboot)*.

---

## Observed Phase 4 Verification *(2026-12-14 / 15 on OnePlus 6)*

- **BSG GCam `8.1` (`org.codeaurora.snapcam`):** Installed `MGC_8.1.101_A9_GV2b_snap.apk` (`8.1.101.345618084`) and verified loading `BeamingSG_final.xml` (`35,114` B) in `/sdcard/GCam/Configs8/`. *(Observation: older `/op6-6t/` and `configs-bsg-01/` URLs on Celso Azevedo return 404; use `dev-bsg/f/dl88/` and `f/configs-bsg-00/`.)*
- **AdAway `v6.1.4` (`org.adaway`):** Installed alongside Magisk's built-in `hosts` module; pre-granted root (`policy=2`) in `magisk.db` (required under Magisk `v31.1` since interactive `su` popups were removed). Verified `/data/adb/modules/hosts/system/etc/hosts` populated with `90,767` lines (`2,776,165` B).
- **BCR `v3.12` + BCR-GUI `v1.16.0`:** Installed `BCR-3.12-release.zip` via `magisk --install-module` and verified active (`com.chiller3.bcr` `3.12` mounted at `/system/priv-app/com.chiller3.bcr/app-release.apk`, `com.github.nicorac.bcrgui` `1.16.0` installed).
- **Charging Control:** Verified `vendor.lineage.health.IChargingControl/default` and `ChargingControlController` (`Enabled: true`, `Limit: 80%`) active natively on `enchilada` LineageOS 22.2, avoiding the need for an extra ACC Magisk module.
- **Audio & Cleanup Wrap-Up:** Verified `SELinux: Enforcing`, `org.lineageos.audiofx` disabled, and `com.maxmpz.equalizer` (`DUMP` granted). Removed disabled `zygisk_shamiko` and `zygisk_nohello` modules cleanly, leaving a minimal module set (`.TA_utl`, `com.chiller3.bcr`, `hma_oss_zygisk`, `hosts`, `playintegrityfix`, `tricky_store`, `zygisksu`).

---

## Mods to **Skip** on OnePlus 6 (Android 15)

- **Dual / Stereo Earpiece Speaker Mods:** Old XDA `mixer_paths` mods that push media through the top call earpiece frequently break audio routing on Android 15 and risk physically damaging the earpiece speaker at high volume.
- **"Performance / Gaming / RAM Booster" Magisk Modules:** Usually tweak kernel sysctls blindly, increase Snapdragon 845 heat/battery drain, and raise bootloop risk during monthly LineageOS updates.
