# Phase 2 — Magisk Root, EFS Backup & BHIM Banking / Play Integrity *(Goal 2)*

> **Before starting:** Make sure **Phase 1** booted cleanly into LineageOS 22.2, Wi-Fi/calls/Play Store work, and **USB debugging** is enabled:  
> **Settings → About phone** (tap **Build number** 7 times) → **Settings → System → Developer options → USB debugging (ON)**.

---

## Verified Tool Stack (Links & Ratings)

| Tool / Module & Official Link | Rating / Stars | Role |
| :--- | :--- | :--- |
| **Magisk `v31.1`** ([topjohnwu/Magisk](https://github.com/topjohnwu/Magisk)) | ⭐ ★ `64,763` | Systemless root manager |
| **ZygiskNext `v1.5.3`** ([Dr-TSNG/ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext)) | ⭐ ★ `11,458` | Standalone Zygisk engine **+ built-in root/mount unmounter (`just_umount`)** *(keep Magisk's built-in Zygisk OFF)* |
| ~~**Shamiko `v1.2.5-414`**~~ | ⚠️ *Skip on Magisk `v31.1`* | **Important:** Shamiko `v1.2.5` fails to unmount on Magisk `v31.1` (`31100`) and creates `no_mount_znctl` which blocks ZygiskNext's own unmounter. Use **ZygiskNext `just_umount`** instead! |
| ~~**NoHello `v0.0.7`**~~ | ⚠️ *Incompatible with Kernel 4.9* | **Important:** `NoHello` fails on OnePlus 6's Linux `4.9` kernel with `setns(procfd_open(...), CLONE_NEWNS): Invalid argument` (requires Kernel `5.8+`), leaving `/system/etc/hosts` mounted inside BHIM. Use **ZygiskNext `just_umount`** instead! |
| **PlayIntegrityFork `v19`** ([osm0sis/PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork)) | ⭐ ★ `4,777` | Spoofs device properties/fingerprint for Play Integrity |
| **TrickyStore `1.4.1`** ([5ec1cff/TrickyStore](https://github.com/5ec1cff/TrickyStore)) | ⭐ ★ `6,553` | Keystore attestation spoofing (hides unlocked bootloader) |
| **Tricky Addon `v4.4`** ([KOWX712/Tricky-Addon-Update-Target-List](https://github.com/KOWX712/Tricky-Addon-Update-Target-List)) | 👍 ★ `3,586` | WebUI & auto-target-list manager for TrickyStore |
| **KsuWebUIStandalone `v1.0`** ([5ec1cff/KsuWebUIStandalone](https://github.com/5ec1cff/KsuWebUIStandalone)) | 👍 **Required UI** | Standalone app to open TrickyStore / HMA-OSS WebUIs on Magisk |
| **HMA-OSS `oss-179`** ([frknkrc44/HMA-OSS](https://github.com/frknkrc44/HMA-OSS)) | 👍 ★ `4,601` | Hides installed root-adjacent apps (Magisk, audio mods, AdAway) from BHIM |

---

## Step 2.1 — Install Magisk App & Patch `boot.img` (Official Safe Method)

We patch the exact `LineageOS ROM\boot.img` (`2026-12-09`) rather than sideloading a `.zip`, which avoids `preinit` errors and preserves Lineage Recovery.

**On PC (PowerShell):**

```powershell
adb devices
# Accept the "Allow USB debugging?" popup on your phone (check "Always allow from this computer")

adb install "Modules\Magisk-v31.1.apk"
adb push "LineageOS ROM\boot.img" /sdcard/Download/boot.img
```

**On your phone:**
1. Open the **Magisk** app.
2. Tap **Install** (top card next to *Magisk*).
3. Tap **Select and Patch a File**.
4. Pick **`boot.img`** inside **Downloads**.
5. Tap **LET'S GO →** and wait ~10 seconds until it prints `All done!` and saves `magisk_patched-31100_xxxxx.img` in `/sdcard/Download/`.

**On PC (PowerShell):**

Pull the patched image to your PC, reboot to Fastboot, and flash it:

```powershell
# Find the exact magisk_patched-*.img filename on phone, pull it, and reboot to bootloader:
$patched = (adb shell "ls -1 /sdcard/Download/magisk_patched-*.img" | Select-Object -First 1).Trim()
adb pull "$patched" "LineageOS ROM\patched_pull\"
adb reboot bootloader
```

Once in Fastboot Mode (`fastboot devices`):

```powershell
fastboot flash boot "LineageOS ROM\patched_pull\magisk_patched-*.img"
fastboot reboot
```

*(Note: After booting into patched `boot.img`, the Magisk top card changes from **Install** to **Reinstall** / **Installed: 31.1 (31100)** — that confirms Magisk is active. If it asks **"Requires Additional Setup"**, tap **OK** and reboot if prompted.)*

---

## Step 2.2 — Back Up EFS & `persist` Partitions *(Vital OnePlus 6 Safety Backup)*

Per [XDA Thread 3792643](https://xdaforums.com/t/oneplus-6-unlock-bootloader-flash-twrp-root-nandroid-efs-backup.3792643/), backing up your device's unique **EFS** (IMEI/radio) and **`persist`** (sensor calibration) partitions once rooted protects you against future corruption.

> **Important Magisk `v31.1` Changes (Read First!):**
> 1. **No Interactive Root Popups:** Starting in Magisk `v31.1`, reactive `su` popups were removed. You **grant root ahead of time** inside the **Superuser** tab (the shield icon at the bottom of Magisk) for apps like **Shell** (`com.android.shell`, needed for `adb shell su`) and **KsuWebUI**.
> 2. **No "Hide the Magisk app" Setting:** Package repackaging (stub APK) was removed in `v31.1`. Instead, we hide `com.topjohnwu.magisk` from BHIM via **HMA-OSS** — or after all modules and superuser toggles are configured, you can simply **uninstall the Magisk app** (your root daemon, modules, and pre-granted policies keep running normally, and you can reinstall `Magisk-v31.1.apk` anytime you need to manage modules).

**On PC (PowerShell, with phone booted into Android):**

First, on your phone: open **Magisk → Superuser (shield icon)** → tap the **3-dot menu → Show system apps** → find **Shell** (`com.android.shell`) and turn its toggle **ON**. *(You can turn Shell back OFF once the EFS backup finishes.)*

```powershell
# Stage backup in /data/local/tmp/efs_bak so Android FUSE permissions don't block adb pull:
adb shell "su -c 'mkdir -p /data/local/tmp/efs_bak && dd if=/dev/block/bootdevice/by-name/modemst1 of=/data/local/tmp/efs_bak/modemst1.img && dd if=/dev/block/bootdevice/by-name/modemst2 of=/data/local/tmp/efs_bak/modemst2.img && dd if=/dev/block/bootdevice/by-name/fsc of=/data/local/tmp/efs_bak/fsc.img && dd if=/dev/block/bootdevice/by-name/fsg of=/data/local/tmp/efs_bak/fsg.img && dd if=/dev/block/bootdevice/by-name/persist of=/data/local/tmp/efs_bak/persist.img && chown -R shell:shell /data/local/tmp/efs_bak && chmod 644 /data/local/tmp/efs_bak/*.img'"

# Pull to a drive with sufficient free space (e.g. C:\Users\<user>\Documents\OnePlus6_EFS_Backup\):
mkdir "$env:USERPROFILE\Documents\OnePlus6_EFS_Backup" -Force
adb pull /data/local/tmp/efs_bak/. "$env:USERPROFILE\Documents\OnePlus6_EFS_Backup\"
adb shell "su -c 'rm -rf /data/local/tmp/efs_bak'"
```

---

## Step 2.3 — Push & Flash the Root-Hiding + Play Integrity Modules

**On PC (PowerShell):**

```powershell
adb install "Modules\KsuWebUI-1.0-34-release.apk"
adb push "Modules\Zygisk-Next-1.5.3-880-22a1bf5-release.zip" /sdcard/Download/
adb push "Modules\PlayIntegrityFork-v19.zip" /sdcard/Download/
adb push "Modules\Tricky-Store-v1.4.1-245-72b2e84-release.zip" /sdcard/Download/
adb push "Modules\TrickyAddonModule-v4.4.zip" /sdcard/Download/
adb push "Modules\HMA-OSS-ZYGISK-oss-179-release.zip" /sdcard/Download/
```

**On your phone (before flashing modules):**
1. Open **Magisk → Superuser (shield icon)**:
   - Turn **ON** root access for **KsuWebUI** (so you can configure ZygiskNext & TrickyStore WebUIs).
2. Open **Magisk → Settings (gear icon)**:
   - **Zygisk:** Leave **OFF** *(ZygiskNext provides Zygisk externally)*.
   - **Enforce DenyList:** Leave **OFF** *(ZygiskNext's `just_umount` handles unmounting without disabling PlayIntegrityFork in GMS)*.
3. Tap **Configure DenyList** (inside Magisk Settings) → tap the **3-dot menu → Show system apps**:
   - Check **Google Play Store** (`com.android.vending`)
   - Check **Google Play Services** (`com.google.android.gms`) — expand it and check **`com.google.android.gms`** and **`com.google.android.gms.unstable`**
   - Check **Google Services Framework** (`com.google.android.gsf`)
   - Check **BHIM** (`in.org.npci.upiapp`), **Google Pay** (`com.google.android.apps.nbu.paisa.user`), and any other banking/UPI apps.

**Now install the 5 modules in Magisk (skip Shamiko on Magisk `v31.1`):**
1. Open **Magisk → Modules → Install from storage**.
2. Select and install each zip from **Downloads** (tap *Back* instead of rebooting until the last one):
   1. `Zygisk-Next-1.5.3-880-22a1bf5-release.zip`
   2. `PlayIntegrityFork-v19.zip`
   3. `Tricky-Store-v1.4.1-245-72b2e84-release.zip`
   4. `TrickyAddonModule-v4.4.zip`
   5. `HMA-OSS-ZYGISK-oss-179-release.zip`
3. After the 5th module finishes, tap **Reboot**.
   *(Note: After rebooting, **Tricky Addon** intentionally moves itself to `.TA_utl` and symlinks its `webroot` and `action.sh` into **Tricky Store**, so it won't appear as a separate entry in Magisk's Modules list—that is completely normal!)*

---

## Step 2.4 — Configure ZygiskNext (`just_umount`), PlayIntegrityFork, TrickyStore & HMA-OSS

0. **Enable ZygiskNext Unmounting (`just_umount`) & Anonymous Memory — Crucial Step!**
   - Open **KsuWebUI → Zygisk Next** → set **Enforce DenyList** to **`Unmount Only`** (`just_umount`), and set **Memory Type** to **`Use anonymous memory`** (`memory_type: 1`), then reboot once. *(Or via ADB: `adb shell su -c "/data/adb/modules/zygisksu/bin/zygiskd enforce-denylist just_umount"`.)*
   - *(Why `Unmount Only`? It cleanly unmounts `/debug_ramdisk`, `/system/product/bin/magisk`, and `hosts` inside BHIM and Google Pay while still letting `PlayIntegrityFork` run inside `com.google.android.gms.unstable`.)*

1. **Fetch a working PlayIntegrityFork fingerprint:**
   - Open **Magisk → Modules** → tap **Action** (play/run button) on **Play Integrity Fork**, and let it fetch/update `custom.pif.prop`.
   - *(If you do not yet have a valid OEM `keybox.xml`, set `spoofProvider=1` in `/data/adb/modules/playintegrityfix/custom.pif.prop` and run `killpi.sh`; note that on Android 13+, `MEETS_DEVICE_INTEGRITY` / `MEETS_STRONG_INTEGRITY` for Google Pay and strict banking apps still requires a valid non-revoked OEM `keybox.xml`.)*

2. **Configure TrickyStore (via KsuWebUI → Tricky Store):**
   - Open the **KsuWebUI** app → tap **Tricky Store** *(this WebUI IS provided by **Tricky Addon**; it does not appear as a separate module card)*.
   - Open the **☰ menu**:
     - Tap **Select All** (or select Play Services, Play Store, GSF, BHIM, Google Pay, and banking apps) → **Save**.
     - Tap **Set Security Patch** → **Get Security Patch Date** → **Save**.
     - Tap **Set Custom Keybox** and import a valid, unrevoked OEM `keybox.xml` *(TrickyStore's default bundled `DeviceID="sw"` AOSP keybox only yields `BASIC` integrity)*.
3. **Configure HMA-OSS (Hide My Applist) for BHIM:**
   - Note: `HMA-OSS-ZYGISK` automatically installs the **HMA-OSS** manager app (grant it root in **Magisk → Superuser** if needed, or open it via **KsuWebUI**).
   - Open **HMA-OSS** → **Templates** → create a **Blacklist Template** (e.g., `hiding magisk`) containing **all** root-related and systemless-mod apps:
     - `Magisk`, `KsuWebUI`, `HMA-OSS`, `AdAway`, `BCR-GUI`, `BCR` *(enable Show system apps)*, and `Key Attestation`.
   - Go to **App Manage** → tap **BHIM** → tap **Template config** (shows *"using 0 templates"*) → check **`hiding magisk`** → **OK**. Enable presets (**`Custom ROM`**, **`Detector apps`**, and **`Shizuku/Dhizuku apps`** if Poweramp Equalizer holds `DUMP`), turn **Exclude system apps** **OFF** *(so `com.chiller3.bcr` in `/system/priv-app` is hidden in blacklist mode)*, then tap **Save** (top-right). Repeat for **Google Pay** and any other banking/UPI apps.
   - *(Extra tip for Magisk `v31.1`: If any banking app still detects Magisk even with HMA-OSS, after finishing all setup you can simply **uninstall the Magisk app**—Magisk's root daemon, modules, and pre-granted permissions continue working in the background, and you can `adb install "Modules\Magisk-v31.1.apk"` anytime you want to change settings.)*
4. **Clear Play Services / Store / BHIM Cache & Reboot:**
   - **Settings → Apps → See all apps** (enable *Show system*) → clear **Cache** (and Storage/Data if needed) for:
     - **Google Play Store**
     - **Google Play Services**
     - **Google Services Framework**
     - **BHIM** (if already installed)
   - Reboot the phone once.

---

## Step 2.5 — Verify Play Integrity & Set Up BHIM UPI

1. Open **Google Play Store → Profile icon → Settings → About** → tap **Play Store version** 7 times to enable Developer options → **Settings → General → Developer options → Check integrity**.
   - Target: **`MEETS_BASIC_INTEGRITY`** + **`MEETS_DEVICE_INTEGRITY`** (and **`MEETS_STRONG_INTEGRITY`** with a valid keybox).
   - *(Avoid spamming checks repeatedly so your fingerprint/keybox isn't rate-limited.)*
2. Install **BHIM** (and your banking apps) from Google Play Store.
3. Add **BHIM** to **Magisk DenyList** (with Enforce DenyList still OFF), **TrickyStore target list**, and **HMA-OSS blacklist**.
4. Open **BHIM**, verify your SIM/mobile number, link your bank account, and confirm there are **no root / tampered device / USB debugging warnings**.
   - *(Tip: Some Indian banking apps complain if **Developer options** or **USB debugging** is left ON after setup! Once Phase 2–4 are finished, toggle **Developer options OFF** before opening strict banking apps if any still complain.)*

---

## Observed Test Results & Known Blocker *(Deep Diagnosis on 2026-12-14 / 15 on OnePlus 6)*

1. **What Worked & Leaks Closed:**
   - **Magisk `v31.1` (`31100`):** Patched `boot.img` flashed cleanly onto `boot_a`; SELinux remained `Enforcing`.
   - **EFS + `persist` Backup:** Backed up `modemst1.img`, `modemst2.img`, `fsc.img`, `fsg.img`, and `persist.img` via `/data/local/tmp/efs_bak/` (`D:\` had 0 bytes free, so backup was saved to `C:\Users\<user>\Documents\OnePlus6_EFS_Backup\`).
   - **Root & Mount Hiding (`Shamiko` & `NoHello` vs `ZygiskNext` on Kernel `4.9.337`):**
     - **Issue 1 (`Shamiko v1.2.5-414`):** Failed to load/unmount under `Magisk v31.1 (31100)` and created `/data/adb/zygisksu/no_mount_znctl`, blocking `ZygiskNext`'s own unmounter.
     - **Issue 2 (`NoHello v0.0.7`):** Tested as a Shamiko alternative, but `logcat` showed `NoHello: setns(procfd_open(...), CLONE_NEWNS): Invalid argument` because OnePlus 6 runs **Linux Kernel `4.9.337`** (`pidfd` `setns` requires Kernel `5.8+`). As a result, `/dev/block/sda17 /system/etc/hosts` (AdAway Systemless Hosts) stayed visible in BHIM's `/proc/<pid>/mounts`.
     - **Fix verified:** Disabled both `zygisk_shamiko` and `zygisk_nohello`, removed `no_mount_znctl`, and set `ZygiskNext` (`v1.5.3`) to **`just_umount` (`enforce_denylist: 2`)** + **`Use anonymous memory` (`memory_type: 1`)**. Verified inside BHIM (`in.org.npci.upiapp`) that `/proc/<pid>/mounts` and `/proc/<pid>/maps` were completely clean (neither `/system/etc/hosts` nor `/system/priv-app/com.chiller3.bcr` nor any `magisk`/`zygisk` libraries appeared).
   - **Expired TrickyStore Keybox Fixed (`CertificateExpiredException`):**
     - Checked `KeyAttestation v1.8.4`: TrickyStore's bundled `keybox.xml` had expired on **Jan 8, 2026** (`CertificateExpiredException` against Dec 2026 clock).
     - Regenerated a valid-date AOSP keybox (`Dec 14, 2026` – `Dec 11, 2036`) via `/data/adb/modules/.TA_utl/common/get_extra.sh --unknown-kb` and synced `/data/adb/tricky_store/security_patch.txt` (`all=2026-11-05`) with `PlayIntegrityFork`. `KeyAttestation` then ran without certificate expiry errors (`Bootloader is locked`, `Unknown root certificate`).
   - **App-List Hiding (`HMA-OSS`):**
     - Logcat showed BHIM (`v4.0.33`) fires `6,100+` filtered PackageManager queries, `ActivityTaskManager` component probes for 14 root/HMA apps (all returned `-92` / not found), `AssetManager2` APK scans, an isolated service (`klo.yui.bnm.IsolatedService`), and native RASP checks (`libpairipcore.so`, `libSecureComponent.so`, `libhxzimxwy.so`, `libitsobciw.so`, `libglbrsgqs.so`).
     - Expanded template `hiding magisk` to include `Magisk`, `KsuWebUI`, `HMA-OSS`, `AdAway`, `BCR-GUI`, `BCR` (`com.chiller3.bcr`), and `Key Attestation`, enabled `custom_rom`, `detector_apps`, and `shizuku_dhizuku` (`com.maxmpz.equalizer`) presets, and set `excludeSystemApps: false` for BHIM and Google Pay.
   - **PlayIntegrityFork (`v19`) & Target List Diagnosis:**
     - Ran `autopif4.sh` (`Pixel 7a`/`Pixel Fold` Android Canary `ZP11.261016.008`, patch `2026-11-05`).
     - Confirmed OnePlus 6's hardware KeyMaster HAL (`KeyMasterHalDevice`) fails attestation directly with `KeyStoreException: -10003` (`Attest key send cmd failed`) whenever `com.android.vending`, `com.google.android.gms`, or `com.google.android.apps.nbu.paisa.user` are omitted from TrickyStore's `target.txt`. Therefore, TrickyStore **must** keep `com.android.vending`, `com.google.android.gms`, `com.google.android.gsf`, and `com.google.android.apps.nbu.paisa.user` in `target.txt`.

2. **Observed Blocker (Why BHIM & Google Pay Still Fail):**
   - Even with clean mounts/maps, expanded HMA-OSS hiding, `/sdcard/Download/` cleaned of zips/APKs/logs, Magisk APK uninstalled, BHIM data cleared (`pm clear in.org.npci.upiapp`), Developer Options OFF, USB unplugged, and post-reboot `just_umount` + `memory_type: 1`:
     - **Play Store → Check Integrity** returned **`Labels: []`** (0/3 passing — tested with both `spoofVendingSdk=0` and `spoofVendingSdk=1`; kept `spoofVendingSdk=0` afterward to avoid Play Store SDK-spoof side effects).
     - **Google Pay** displayed: *"Your device may not be secure"*
     - **BHIM (`v4.0.33`)** displayed: *"Security alert: Rooting detected"* (and logs showed it calls Play Integrity `requestIntegrityToken()` on every launch, plus checks `development_settings_enabled`).
   - **Root Cause:** On OnePlus 6 (`teeBroken=true`, hardware KeyMaster returning `-10003`), `/data/adb/tricky_store/keybox.xml` currently holds a self-signed AOSP keybox (`CN=Generated` → `Unknown root certificate`). In **late 2026 on Android 15 (SDK 35)**, Google Play Integrity rejects non-OEM/self-signed attestation chains (`Labels: []`), blocking both `MEETS_BASIC_INTEGRITY` and `MEETS_DEVICE_INTEGRITY`. Additionally, unprivileged `getprop` on LineageOS 22.2 `enchilada` still exposes `userdebug` build tags (`ro.build.flavor=lineage_enchilada-userdebug`, `ro.build.display.id=lineage_enchilada-userdebug ...`, `ro.lineage.*`).
   - **To Resolve Later:** Import a valid, unrevoked OEM hardware `keybox.xml` via **KsuWebUI → Tricky Store → ☰ → Set Custom Keybox**, verify Play Integrity reaches `MEETS_DEVICE_INTEGRITY`, clear Google Play Store / Play Services / BHIM / GPay storage, turn Developer Options OFF, and re-test. *(If BHIM still flags `userdebug` after `MEETS_DEVICE_INTEGRITY` passes, `ro.build.flavor` / `ro.build.display.id` can also be spoofed to `-user` via `resetprop` in a Magisk `service.sh`.)*

---

## Important Rule for Future LineageOS Weekly OTAs While Rooted

When **Settings → System → Updater** downloads a LineageOS update:
1. Tap **Install** and wait for the OTA to finish.
2. **DO NOT tap Reboot!**
3. Open the **Magisk** app *(reinstall `Magisk-v31.1.apk` first if you uninstalled it to hide it)* → tap **Install** (top card) → choose **Install to Inactive Slot (After OTA)**.
4. Let Magisk patch the newly updated slot's `boot.img` and tap **Reboot** from inside Magisk.

---

**Next:** Proceed to [Phase 3 — Audio Tuning (Optional)](PHASE-3-AUDIO-TUNING.md) or [Phase 4 — Essential Features](PHASE-4-ESSENTIAL-FEATURES.md).
