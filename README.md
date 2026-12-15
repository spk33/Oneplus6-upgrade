# OnePlus 6 (`enchilada`) — LineageOS Upgrade, Banking (BHIM) & Daily-Driver Guide

A complete, phased, real-world walkthrough for upgrading a **OnePlus 6 (`enchilada`)** to the latest official **LineageOS**, configuring **Magisk + Play Integrity** for Indian banking/UPI apps (**BHIM**), adding clean audio tuning (**JamesDSP / AudioFX**) without breaking device integrity, and setting up essential daily-driver features.

> **Important Version Note:** As of **December 2026**, the latest official LineageOS release for OnePlus 6 (`enchilada`) at [download.lineageos.org/devices/enchilada/builds](https://download.lineageos.org/devices/enchilada/builds) is **LineageOS 22.2 (Android 15, SDK 35)** — official LineageOS 23 (Android 16) is not available for `enchilada` (Kernel 4.9).

---

## Goals

1. **Goal 1 — Install Official LineageOS 22.2 + Google Apps** cleanly using Lineage Recovery.
2. **Goal 2 — Root + Banking / BHIM UPI Support** via Magisk + ZygiskNext (`just_umount`) + PlayIntegrityFork + TrickyStore + HMA-OSS.
3. **Goal 3 (Optional) — Best Audio Tuning** (JamesDSP / AudioFX / Dolby / ViPER4Android evaluation) without losing Play Integrity.
4. **Goal 4 — Essential Daily-Driver Features** (GCam port, battery charging control, Alert Slider, backups, etc.).

---

## Phased Execution & Documentation Index

| Phase | Scope | Status | Document |
| :--- | :--- | :--- | :--- |
| **Phase 0** | PC tools (`adb`/`fastboot`), PATH check, bootloader & device verification, ROM & GApps download + SHA-256 verification, pre-flash checklist | **Done** | [docs/PHASE-0-PREREQUISITES.md](docs/PHASE-0-PREREQUISITES.md) |
| **Phase 1** | Flash `dtbo.img`, Lineage Recovery (`boot.img`), Format Data, sideload LineageOS 22.2 + MindTheGapps 15.0, first boot | **Done** | [docs/PHASE-1-LINEAGEOS-INSTALL.md](docs/PHASE-1-LINEAGEOS-INSTALL.md) |
| **Phase 2** | Root with Magisk, EFS/`persist` backup, configure ZygiskNext, PlayIntegrityFork, TrickyStore & HMA-OSS, test BHIM UPI & Google Pay | **Partially Complete** *(Root + EFS + Mount/App hiding done; BHIM/GPay blocked pending valid OEM `keybox.xml`)* | [docs/PHASE-2-MAGISK-BANKING-BHIM.md](docs/PHASE-2-MAGISK-BANKING-BHIM.md) |
| **Phase 3** | Audio tuning (`Poweramp Equalizer` installed, stock `AudioFX` disabled, `DUMP` granted, SELinux `Enforcing` preserved) | **Done** | [docs/PHASE-3-AUDIO-TUNING.md](docs/PHASE-3-AUDIO-TUNING.md) |
| **Phase 4** | Essential OnePlus 6 features (`GCam 8.1`, `AdAway`, `BCR + BCR-GUI`, native `Charging control`, Alert Slider, OTA workflow) | **Installed & Documented** | [docs/PHASE-4-ESSENTIAL-FEATURES.md](docs/PHASE-4-ESSENTIAL-FEATURES.md) |

---

## Repository Hygiene

Large ROM zips, images, and APKs (`LineageOS ROM/`, `Modules/`, `*.zip`, `*.img`, `*.apk`) are excluded via [.gitignore](.gitignore) so documentation stays lightweight and within GitHub's 100 MB file limit.
