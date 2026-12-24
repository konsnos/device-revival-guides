# Installing LineageOS on a Samsung Galaxy A21s (SM-A217F) in 2026

> 🤖 This guide was written with Claude Opus 5.6, based on a real install session.

A step-by-step log of replacing Samsung's Android 12 on a **Galaxy A21s (SM-A217F)** with **official LineageOS 24.0 (Android 17)**, without Google apps. Everything was done from a Windows 11 PC with `adb` and [`samloader-rs`](https://github.com/topjohnwu/samloader-rs). The guide also covers the problems I hit and how each one was fixed.

The aim was to be **as safe as possible**: keep a way back to Samsung's software, and check every file before flashing it. The result: Wi-Fi, cameras and sound work, with a slight lag in the interface.

The three biggest gotchas:

- **Go straight into recovery after flashing it.** If Samsung's Android starts first, it overwrites the new recovery. See [Step 7](#step-7--start-the-recovery-straight-away).
- **Don't restart Download mode between commands.** It hung the phone's USB connection. See [Step 6](#step-6--flash-the-lineageos-recovery).
- **No Zadig needed.** The normal Samsung USB driver is enough with `samloader-rs` 3.0.0.

> ⚠️ **At your own risk.** Unlocking the bootloader **erases the phone**. Flashing a custom recovery **permanently** trips Samsung's Knox flag: Samsung Pay and Secure Folder stop working for good, even if you go back to Samsung's software. Some banking apps may also refuse to run.

## At a glance

| | Before | After |
|---|---|---|
| OS | Android 12, One UI 4.1 (`A217FXXSCDXE2`) | LineageOS 24.0 (Android 17), official nightly `20261222` |
| Security patch | 1 May 2024 | 1 December 2026 |
| Bootloader | Locked | Unlocked (must **stay** unlocked) |
| Recovery | Samsung | LineageOS Recovery |
| Knox flag (`ro.boot.warranty_bit`) | `0` | `1` (permanent) |
| Google apps | Yes | None (F-Droid instead) |

## Contents

1. [Identify the phone](#step-1--identify-the-phone)
2. [Check the known bugs](#step-2--check-the-known-bugs)
3. [Download and verify the files](#step-3--download-and-verify-the-files)
4. [Save a rescue copy of the stock firmware](#step-4--save-a-rescue-copy-of-the-stock-firmware)
5. [Unlock the bootloader](#step-5--unlock-the-bootloader)
6. [Flash the LineageOS recovery](#step-6--flash-the-lineageos-recovery)
7. [Start the recovery straight away](#step-7--start-the-recovery-straight-away)
8. [Format data and install LineageOS](#step-8--format-data-and-install-lineageos)
9. [First boot and checks](#step-9--first-boot-and-checks)
10. [Install F-Droid](#step-10--install-f-droid)
11. [After the install](#step-11--after-the-install)
12. [Going back to stock](#going-back-to-stock)
13. [Troubleshooting summary](#troubleshooting-summary)
14. [Credits and links](#credits-and-links)

**What you need**

- A Windows PC with `adb` ([Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)) and Samsung's USB driver.
- A USB cable that carries data, not just charge.
- About **7 GB** of free disk space: the stock firmware (5.5 GB) and LineageOS (1.2 GB).
- The phone charged above 50%, with **USB debugging** on.

The commands below are for PowerShell. Run them from the folder that holds the downloaded files.

---

## Step 1 — Identify the phone

Official builds support **SM-A217F, SM-A217M, SM-A217F/DS, SM-A217F/DSN and SM-A217M/DS**. The match must be exact. The **SM-A217N** isn't on the list.

These commands only **read** information:

```powershell
adb devices -l
foreach ($k in 'ro.product.model','ro.product.device','ro.build.version.release',
               'ro.boot.bootloader','ro.csc.sales_code','ro.boot.flash.locked',
               'sys.oem_unlock_allowed','ro.boot.warranty_bit') {
  "$k = $(adb shell getprop $k)"
}
```

| Property | Value | Meaning |
|---|---|---|
| `ro.product.model` | `SM-A217F` | Supported model |
| `ro.product.device` | `a21s` | The codename used on every LineageOS page |
| `ro.build.version.release` | `12` | LineageOS **requires** the latest stock Android 12 first |
| `ro.boot.bootloader` | `A217FXXSCDXE2` | Samsung's newest firmware for this phone in December 2026 |
| `ro.csc.sales_code` | `EUR` | Region code, needed for the stock firmware in Step 4 |
| `ro.boot.flash.locked` | `1` | Currently locked |
| `sys.oem_unlock_allowed` | `0` | The OEM unlocking switch is still off |
| `ro.boot.warranty_bit` | `0` | Knox intact |

If yours is on older firmware, install Samsung's updates first.

Back up anything you want to keep. My phone's shared storage was empty, so there was nothing to copy.

---

## Step 2 — Check the known bugs

Unlike many old devices, this one has **official** LineageOS support, with weekly builds and automatic updates. These bugs were open for the A21s on 24.0 on 24 December 2026. Each was a single report:

| Bug | Matters if | On my phone |
|---|---|---|
| [Laggy lock screen and system interface](https://github.com/LineageOS/issues/issues/1418) | Always | Slight lag, easy to live with |
| [GPU capped at 377 MHz after boot](https://github.com/LineageOS/issues/issues/1417) | Always | Not confirmed: reading the value needs root |
| [Mobile data not working](https://github.com/LineageOS/issues/issues/1395) (worked on 23.2) | You use a SIM | Not tested: no SIM |
| [Can't hear the other person on VoLTE calls](https://github.com/LineageOS/issues/issues/1165) | You make calls | Not tested: no SIM |

Only 24.0 builds were offered for download, so going back to 23.2 wasn't an easy way out. If you need the phone for calls, check these first.

---

## Step 3 — Download and verify the files

| File | From | Size |
|---|---|---|
| `lineage-24.0-20261222-nightly-a21s-signed.zip` | [LineageOS builds for a21s](https://download.lineageos.org/devices/a21s) | 1.16 GB |
| `recovery.img` | Same page, **same build date** | 55.6 MB |
| `samloader-v3.0.0-windows-x86_64.zip` | [samloader-rs releases](https://github.com/topjohnwu/samloader-rs/releases/latest) | 1.8 MB |

The other images on the LineageOS page (`boot`, `dtbo`, `vbmeta`, `super_empty`) aren't needed.

LineageOS publishes a SHA-256 for every file. Compare it with yours:

```powershell
Get-FileHash recovery.img, lineage-24.0-20261222-nightly-a21s-signed.zip -Algorithm SHA256
```

For the 22 December 2026 build:

```text
f492e41e421cff36d5181e3d861d70d7dee8cc525976ccba8314c8ef1cb6997f  lineage-24.0-20261222-nightly-a21s-signed.zip
4892737a330214b5aa946a98cbdbb6bd9b0857d65e3462bfacd8545b6c241ff6  recovery.img
```

---

## Step 4 — Save a rescue copy of the stock firmware

**This is the most important safety step.** `samloader-rs` downloads the firmware straight from Samsung's servers. Use your own model and region code from Step 1:

```powershell
.\samloader.exe check-update -m SM-A217F -r EUR
# A217FXXSCDXE2/A217FOXMCDXE2/A217FXXSCDXE1/A217FXXSCDXE2

.\samloader.exe download -m SM-A217F -r EUR -d stock-firmware
```

It downloads and unpacks five packages, 5.5 GB in total:

| Package | Contents |
|---|---|
| `BL_…` | Bootloader |
| `AP_…` | Android system |
| `CP_…` | Modem |
| `CSC_…` | Region settings, **wipes** the phone |
| `HOME_CSC_…` | Region settings, keeps data |

Check that every package is intact:

```powershell
Get-ChildItem stock-firmware\*.tar.md5 | ForEach-Object {
  .\samloader.exe verify-md5 $_.FullName
  "exit $LASTEXITCODE  $($_.Name)"       # 0 = intact
}
```

---

## Step 5 — Unlock the bootloader

### Prepare

1. **Remove the Samsung and Google accounts:** Settings → Accounts and backup → Manage accounts. Otherwise Factory Reset Protection can lock you out after the wipe.
2. Turn on **OEM unlocking** in Settings → Developer options.

   If the option is missing, LineageOS's guide has a trick: turn off the automatic date, set the date **two years back**, restart, and look again.

Check both from the PC:

```powershell
adb shell getprop sys.oem_unlock_allowed           # 1
adb shell dumpsys account | Select-String 'Account \{'   # nothing listed
```

### Unlock

> ⚠️ **This erases everything on the phone.** Make sure the stock firmware from Step 4 is downloaded and checked.

1. Unplug the cable and turn the phone off.
2. Hold **Volume Up + Volume Down**, and plug in the cable while holding them.
3. On the warning screen, **hold Volume Up** for several seconds. A short press only continues to Download mode.
4. Confirm with **Volume Up**. The phone wipes itself and restarts, with an unlocked bootloader warning from now on.

### Set it up again, just the minimum

1. **Connect to Wi-Fi** during setup. LineageOS's guide calls this crucial. Skip the accounts and the screen lock.
2. Tap **Build number** 7 times (Settings → About phone → Software information).
3. In Developer options, check that **OEM unlocking** is still on, then turn on **USB debugging** and allow the PC.

```powershell
adb shell getprop ro.boot.flash.locked          # 0        (was: 1)
adb shell getprop ro.boot.verifiedbootstate     # orange   (was: green)
adb shell getprop ro.boot.warranty_bit          # 0
```

Knox still reported `0` here, so unlocking alone didn't trip it. **Flashing is what does.** This is the last point where you can turn back with Knox intact.

---

## Step 6 — Flash the LineageOS recovery

```powershell
adb reboot download
.\samloader.exe detect
# Device detected (Download mode)
#   Model:               SM-A217F
#   Bootloader Version:  A217FXXSCDXE2

.\samloader.exe flash --partition RECOVERY recovery.img --no-reboot
```

This writes only the `RECOVERY` partition. The phone **keeps showing "Downloading…"** when it's done, which is normal.

> **If you redirect or pipe the output**, the progress bar is hidden, and success is just a blank line before `Ending session...`. I checked the tool's source to be sure: a failed write prints an error.

### What went wrong the first time

I first saved the partition table with `dump-pit --redownload`, which restarts the phone back into Download mode. After that, its USB connection hung:

- `samloader detect` failed with `Failed to open port COM7: A device attached to the system is not functioning`.
- After replugging, Windows showed **Unknown USB Device (Device Descriptor Request Failed)**.

Nothing had been written, so the fix was simple: hold **Volume Down + Power** for about 10 seconds, let Samsung's Android start, plug the cable back in, and run `adb reboot download` followed **directly** by the flash.

---

## Step 7 — Start the recovery straight away

Read this first, because the timing matters. Keep the USB cable plugged in: the button combination needs it.

1. Hold **Volume Down + Power** for 8–10 seconds, until the screen goes black.
2. **The moment it goes black**, switch to **Volume Up + Power**.
3. Keep holding through the bootloader warning, until the LineageOS logo appears.

<img src="images/01-lineage-recovery.jpg" width="360" alt="LineageOS Recovery 24.0 (20261222) on a Galaxy A21s with a cracked screen, showing Reboot system now, Apply update, Factory reset and Advanced">

If Samsung's Android starts instead, nothing is broken. It has put its own recovery back, so repeat Step 6.

---

## Step 8 — Format data and install LineageOS

Use touch, or the volume buttons to move and Power to select.

1. **Factory reset → Format data/factory reset → Format data**. This removes Samsung's encryption.
2. Go back to the main menu. **Don't** choose *Reboot system now* yet.
3. **Apply update → Apply from ADB**.
4. On the PC:

   ```powershell
   adb -d sideload lineage-24.0-20261222-nightly-a21s-signed.zip
   ```

It took about 3 minutes. The PC stops at around **47%** and then prints `Total xfer: 1.00x`. That's success, not a failure.

> `adb devices` shows the phone as `unauthorized` in recovery. That's fine: sideloading worked anyway.

If you **do** want Google apps, install them now, before the first boot. I didn't.

5. Go back to the main menu and choose **Reboot system now**.

---

## Step 9 — First boot and checks

LineageOS's guide allows up to 15 minutes for the first start.

<img src="images/02-lineage-home-screen.jpg" width="280" alt="LineageOS 24.0 home screen on the Galaxy A21s, in Greek">

A fresh system has USB debugging off, so turn it on again (Settings → About phone → tap **Build number** 7 times, then Settings → System → Developer options). During the setup wizard, `adb` briefly listed the phone, but every command failed with `error: closed`. Finish the setup first.

| Feature | Result |
|---|---|
| Wi-Fi | ✅ Works |
| Cameras | ✅ Work |
| Sound | ✅ Works |
| Stability | ✅ No app crashes logged (checked about 7 minutes after boot) |
| Encryption | ✅ On (`ro.crypto.state = encrypted`) |
| Free storage | 22 GB of 23 GB |
| Interface | ⚠️ Slight lag. About 12% of interface frames were slow (`dumpsys gfxinfo com.android.systemui`) |
| Fingerprint, GPS, NFC, Bluetooth | Not specifically tested |
| Calls and mobile data | **Not tested**: no SIM |

### Are there Google apps left?

No. Two packages still have Google-style names, but both come from LineageOS's own source code:

| Package | What it really is |
|---|---|
| `com.google.android.iwlan` | Android's open-source [Wi-Fi calling service](https://github.com/LineageOS/android_packages_services_Iwlan) |
| `com.google.android.apps.googlecamera.fishfood` | A small helper in LineageOS's [Aperture camera](https://github.com/LineageOS/android_packages_apps_Aperture) that opens Google Lens, **if** it's installed |

---

## Step 10 — Install F-Droid

Download [`F-Droid.apk`](https://f-droid.org/F-Droid.apk) and check who signed it. `apksigner` is part of the Android SDK build tools:

```powershell
apksigner verify --print-certs F-Droid.apk
# Signer #1 certificate SHA-256 digest:
#   43238d512c1e5eb2d6569f4a3afbf5523418b82e0a3ed1552770abb9a9c9ccab

adb install F-Droid.apk
```

I also checked the [PGP signature](https://f-droid.org/F-Droid.apk.asc) against F-Droid's key, `37D2 C987 89D8 3119 4839 4E3E 41E7 044E 1DBA 2E89`.

---

## Step 11 — After the install

- **Never relock the bootloader**, and leave **OEM unlocking** on. Relocking with a custom ROM installed can stop the phone from starting.
- **Updates:** Settings → System → Updater, about weekly. They keep your data.
- **Turn USB debugging off** when you're finished.
- **Using it as a phone?** Test a call and mobile data before you rely on it (see Step 2).

---

## Going back to stock

*I haven't tried this.* The firmware from Step 4 can be flashed in Download mode. The `CSC` package erases the phone, and moving from LineageOS back to Samsung's Android needs that:

```powershell
adb reboot download
.\samloader.exe flash --BL (Get-Item stock-firmware\BL_*) --AP (Get-Item stock-firmware\AP_*) `
                      --CP (Get-Item stock-firmware\CP_*) --CSC (Get-Item stock-firmware\CSC_*)
```

Knox stays tripped. Only relock the bootloader once Samsung's Android is back and starts normally.

---

## Troubleshooting summary

| Problem | Cause | Fix |
|---|---|---|
| **OEM unlocking** is missing | Samsung hides it for a while | Set the date two years back, restart, look again |
| `Failed to open port COM7` or *Unknown USB Device* in Download mode | USB hung after `--redownload` | Restart to Android, then `adb reboot download` and flash directly |
| `samloader flash` shows no progress | The output was redirected | Exit code 0 and no error means it worked |
| Samsung's Android starts instead of the new recovery | The stock system restored its own recovery | Flash again, then go straight into recovery |
| Sideload stops at 47% | Normal | `Total xfer: 1.00x` means success |
| `adb` says `error: closed`, then the phone disappears | Setup isn't finished, USB debugging is off | Finish the setup and turn on USB debugging |

---

## Credits and links

- **DaemonMCR:** LineageOS maintainer for the A21s
- **LineageOS:** [A21s page](https://wiki.lineageos.org/devices/a21s/) · [official install guide](https://wiki.lineageos.org/devices/a21s/install/) · [builds](https://download.lineageos.org/devices/a21s)
- **topjohnwu:** [samloader-rs](https://github.com/topjohnwu/samloader-rs)
- **F-Droid:** <https://f-droid.org/>
- Alternative: [/e/OS](https://doc.e.foundation/devices/a21s) has a community build for this phone (not tried)

Samsung, Galaxy and Knox are trademarks of Samsung. LineageOS is a trademark of LineageOS LLC. This guide is not affiliated with or endorsed by either.
