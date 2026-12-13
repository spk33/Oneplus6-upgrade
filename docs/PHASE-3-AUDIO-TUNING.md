# Phase 3 — Audio Tuning & Equalizer Without Losing Play Integrity *(Goal 3 — Optional)*

> **Status:** **Done** — Installed **Poweramp Equalizer** (`com.maxmpz.equalizer`), disabled stock `AudioFX` (`org.lineageos.audiofx`), granted `DUMP` permission for Advanced Player Tracking, and verified **SELinux remains `Enforcing`**.  
> **Golden Rule:** **Always keep SELinux `Enforcing`.** Never flash any "SELinux Permissive" module — doing so immediately breaks Android sandbox security and triggers root/tampering flags in BHIM and banking apps.

---

## Does Audio Tuning Affect Play Integrity?

- **Non-root EQ apps (Wavelet / Poweramp Equalizer):** **Zero impact** on Play Integrity, SELinux, or BHIM.
- **Root audio Magisk modules (JamesDSP / ViPER4Android / Dolby):** The audio HAL hooks themselves do **not** fail Play Integrity, *however* adding extra user apps (like ViPER4Android Manager) can be detected by strict banking apps' package scanners unless hidden via **HMA-OSS** (configured in Phase 2).

---

## Comparison: Best Audio Options for OnePlus 6 (`enchilada`, Android 15)

The OnePlus 6 uses Qualcomm's **32-bit HIDL audio stack** and includes a dedicated **3.5 mm headphone jack**, so both modern non-root EQs and classic root DSPs work well on Official LineageOS 22.2.

| Audio Mod & Official Link | Root Needed? | Rating / GitHub Stars | Best For | LineageOS 22.2 (Android 15) Notes |
| :--- | :---: | :--- | :--- | :--- |
| **Poweramp Equalizer** ([Play Store](https://play.google.com/store/apps/details?id=com.maxmpz.equalizer)) | **No** | ⭐ **Top Pick (Non-Root Fidelity)** | Overall fidelity & precision (parametric EQ, AutoEQ profiles, limiter, per-device presets) | Works globally via Android's **Global Mix** with zero Magisk modules, zero SELinux risk, and zero banking interference. |
| **Wavelet** ([Play Store](https://play.google.com/store/apps/details?id=com.pittvandewitt.wavelet)) | **No** | ⭐ **Top Pick (Non-Root AutoEQ)** | Lightweight AutoEQ for wired headphones/IEMs & Bluetooth (Harman target, ISO 226 loudness) | Minimal battery overhead, ideal for the OP6's 3.5 mm jack. No root or module maintenance needed. |
| **JamesDSP** ([james34602/JamesDSPManager](https://github.com/james34602/JamesDSPManager)) | **Yes** | ⭐ **Top Pick (Root DSP)** · ★ `1,022` | Clean audiophile root DSP (32-bit float processing, FIR/IIR EQ, convolver, BS2B crossfeed, `.vdc`) | Works under **SELinux Enforcing**. Avoid [RootlessJamesDSP](https://github.com/timschneeb/RootlessJamesDSP) (★ `1,774`) if you already have Magisk root. |
| **ViPER4Android Repackaged** ([programminghoch10/ViPER4AndroidRepackaged](https://github.com/programminghoch10/ViPER4AndroidRepackaged)) | **Yes** | 👍 **Recommended (Bass / IRS)** · ★ `1,073` (`v87`) | Punchy, colored sound (ViPER Bass, AnalogX, Differential Surround, IRS convolver) | Works on OP6's legacy HIDL audio stack under **SELinux Enforcing**. Skip ancient 2019 XHiFi builds. |
| **ViPER4Android RE** ([WSTxda/ViperFX-RE-Releases](https://github.com/WSTxda/ViperFX-RE-Releases) / [AndroidAudioMods/ViPER4Android](https://github.com/AndroidAudioMods/ViPER4Android)) | **Yes** | 👍 **Alternative V4A** · ★ `1,282` / ★ `829` | Modern Material Design ViPER4Android builds | `ViperFX-RE` (`8.0`) and `AndroidAudioMods` (`v0.6.2`) are active modern alternatives to Repackaged. |
| **Dolby Atmos** ([reiryuki/Dolby-Atmos-Material-Design-Magisk-Module](https://github.com/reiryuki/Dolby-Atmos-Material-Design-Magisk-Module)) | **Yes** | ⚖️ **Situational** · ★ `196` | Speaker loudness & movie surround | Compresses dynamic range; best avoided for critical IEM/headphone listening unless stacked strictly for speakers. |

### Recommendation
1. **Wired headphones / IEMs / USB DACs (Cleanest & Safest):** Start with **Wavelet** or **Poweramp Equalizer** (enable Global Mix / Legacy Mode). Zero root modules, zero OTA breakage, zero banking app friction. *(Note: bit-perfect USB DAC apps like UAPP bypass system DSPs anyway.)*
2. **System-wide Root DSP:** Choose **one** — **JamesDSP** for clean, transparent EQ/crossfeed/convolution, or **ViPER4AndroidRepackaged** (`v87`) / **ViPER4Android** (`v0.6.2`) for ViPER Bass and IRS profiles.

---

## Procedure A (Executed) — Non-Root Poweramp Equalizer Setup *(Zero Integrity Risk)*

1. **Install Poweramp Equalizer** from Google Play Store (`com.maxmpz.equalizer`).
2. **Disable Built-In LineageOS AudioFX** (prevents DSP conflicts):
   ```powershell
   adb shell su -c "pm disable-user --user 0 org.lineageos.audiofx"
   ```
   *(Or via phone UI: **Settings → Apps → See all apps → AudioFX → Disable**.)*
3. **Enable Global Equalizer / Advanced Player Tracking:**
   - Grant `DUMP` permission so Poweramp Equalizer can track apps like Spotify/YouTube Music cleanly without root hooks:
     ```powershell
     adb shell su -c "pm grant com.maxmpz.equalizer android.permission.DUMP"
     ```
   - Open **Poweramp Equalizer → Settings (☰) → Equalizer** → enable **Equalizer**, **Global Equalizer / Global Mix** (and/or **Advanced Player Tracking**), and load an **AutoEQ** preset for your headphones/IEMs.
4. **Verify SELinux:** Confirmed `getenforce` → `Enforcing` with zero extra Magisk modules added.

---

## Procedure B (Alternative) — If Installing a Root Audio Module Instead

1. **Disable Built-In LineageOS AudioFX (prevents DSP conflicts):**
   - On phone: **Settings → Apps → See all apps → AudioFX → Disable** (or turn it off inside AudioFX).
2. **Flash Only One Audio Module in Magisk:**
   - Download the single `.zip` for your chosen module (**JamesDSP** or **ViPER4Android**).
   - Open **Magisk → Modules → Install from storage** → select the `.zip` → **Reboot**.
   - *(Only install Audio Modification Library / AML if stacking two root audio mods together, which is not recommended unless necessary.)*
3. **Configure Driver (ViPER4Android only):**
   - Open ViPER4Android → grant root access.
   - If audio isn't processing across all apps, enable **Legacy Mode** in V4A settings (and keep Bluetooth sample rate at 48 kHz if driver errors occur).
   - Play audio in YouTube/Spotify → open **Driver Status** in V4A and verify `Enabled: Yes` and `Processing: Yes`.
4. **Hide the Audio Companion App from BHIM (if installed):**
   - Add the ViPER4Android / JamesDSP app package to your [HMA-OSS](https://github.com/frknkrc44/HMA-OSS) (★ `4,601`) hide template applied to BHIM and banking apps.
5. **Re-Verify:**
   - Launch **BHIM** and confirm it opens cleanly with no root/tampering warning and Play Integrity remains intact.
