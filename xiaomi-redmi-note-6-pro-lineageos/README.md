# Installing LineageOS on a Xiaomi Redmi Note 6 Pro (tulip) in 2026

> 🤖 This guide was written with Claude Opus 5.6, based on a real install session.

A step-by-step log of replacing MIUI 12 (Android 9) on a **Redmi Note 6 Pro (`tulip`)** with **unofficial LineageOS 22.1 (Android 15)**, without Google apps. Everything was done from a Windows 11 PC with `adb` and `fastboot`. The guide also covers the problems I hit and how each one was fixed.

The result: Wi-Fi, cameras and video sound work. The built-in browser doesn't, and has to be replaced. The built-in 80% charging limit doesn't work properly either.

The three biggest gotchas:

- **Fastboot disconnected at once on an AMD PC.** Two registry values fixed it. See [Step 5](#step-5--start-fastboot-and-fix-the-disconnects).
- **Read the `cust` partition size from your own phone.** The size reported online for this model was wrong for mine. See [Step 6](#step-6--check-the-cust-partition-size).
- **The built-in browser crashes on every page.** It's a fault in this build, so install another one. See [Step 10](#step-10--install-f-droid-and-a-working-browser).

> ⚠️ **At your own risk.** Installing this **erases the phone**. It's one developer's unofficial build, its security patches stop at February 2025, and it includes root support (KernelSU), which can stop banking apps from working.

## At a glance

| | Before | After |
|---|---|---|
| OS | Android 9, MIUI Global `V12.0.1.0.PEKMIXM` | LineageOS 22.1 (Android 15), unofficial build `20250331` |
| Security patch | 5 November 2020 | 5 February 2025 |
| Bootloader | Already unlocked | Unlocked (must **stay** unlocked) |
| Recovery | Not checked | LineageOS Recovery |
| Google apps | Yes | None (F-Droid instead) |

## Contents

1. [Identify the phone](#step-1--identify-the-phone)
2. [About this LineageOS build](#step-2--about-this-lineageos-build)
3. [Download and check the files](#step-3--download-and-check-the-files)
4. [Prepare the phone](#step-4--prepare-the-phone)
5. [Start fastboot, and fix the disconnects](#step-5--start-fastboot-and-fix-the-disconnects)
6. [Check the cust partition size](#step-6--check-the-cust-partition-size)
7. [Flash and start the recovery](#step-7--flash-and-start-the-recovery)
8. [Install LineageOS and format data](#step-8--install-lineageos-and-format-data)
9. [First boot and checks](#step-9--first-boot-and-checks)
10. [Install F-Droid and a working browser](#step-10--install-f-droid-and-a-working-browser)
11. [After the install](#step-11--after-the-install)
12. [Known problem: the 80% charging limit](#known-problem-the-80-charging-limit)
13. [Going back to stock](#going-back-to-stock)
14. [Troubleshooting summary](#troubleshooting-summary)
15. [Credits and links](#credits-and-links)

**What you need**

- A Windows PC with `adb` and `fastboot` ([Android SDK Platform-Tools](https://developer.android.com/tools/releases/platform-tools)) and a fastboot driver. Xiaomi's, which comes with the Mi Unlock tool, worked here.
- A USB cable that carries data, not just charge.
- About **1.1 GB** of free disk space, plus 2.6 GB for the rescue firmware.
- The phone charged above 50%, with **USB debugging** on.
- An **unlocked bootloader**. Mine already was, so this guide doesn't cover unlocking. Xiaomi's own process needs a Mi account and usually a waiting period.

The commands below are for PowerShell. Run them from the folder that holds the downloaded files.

---

## Step 1 — Identify the phone

These commands only **read** information:

```powershell
adb devices -l
foreach ($k in 'ro.product.model','ro.product.device','ro.board.platform',
               'ro.build.version.incremental','ro.boot.flash.locked',
               'ro.boot.verifiedbootstate') {
  "$k = $(adb shell getprop $k)"
}
```

| Property | Value | Meaning |
|---|---|---|
| `ro.product.model` | `Redmi Note 6 Pro` | The right model |
| `ro.product.device` | `tulip` | Xiaomi's codename |
| `ro.board.platform` | `sdm660` | Snapdragon 636 belongs to this family |
| `ro.build.version.incremental` | `V12.0.1.0.PEKMIXM` | The newest global MIUI for this phone |
| `ro.boot.flash.locked` | `0` | Bootloader unlocked |
| `ro.boot.verifiedbootstate` | `orange` | Also means unlocked |

### One phone, three codenames

| Name | What it means |
|---|---|
| `tulip` | Xiaomi's name for this phone. **On LineageOS's own site, `tulip` is a different phone, the ZTE Axon 7 Mini.** |
| `twolip` | LineageOS's name for this phone |
| `bouquet` | One build shared by this phone and the Redmi Note 5 Pro (`whyred`) |

---

## Step 2 — About this LineageOS build

[Official LineageOS](https://wiki.lineageos.org/devices/twolip/) for this phone ended at 18.1 (Android 11). It has no maintainer, and there are no official builds left to download.

This guide uses the newest **unofficial** build I found: [LineageOS 22.1 by NopeNopeGuy](https://github.com/Bouquet-Dynamic-Development/Rom-Releases/releases/tag/lineageos-2025-03-31-final).

| | |
|---|---|
| Android version | 15 |
| Build date | 31 March 2025, labelled "final" |
| Phones | Redmi Note 6 Pro and Redmi Note 5 Pro, from the same file |
| Downloads | About 3,900 by December 2026 |
| Reported problems | [Browser crashes, and touch not working for two people](https://github.com/Bouquet-Dynamic-Development/Rom-Releases/issues), one of them after fitting a replacement screen |

---

## Step 3 — Download and check the files

| File | From | Size |
|---|---|---|
| `lineage-22.1-20250331-UNOFFICIAL-bouquet.zip` | [GitHub release](https://github.com/Bouquet-Dynamic-Development/Rom-Releases/releases/tag/lineageos-2025-03-31-final) | 1.08 GB |
| `recovery.img` | **Inside that zip** | 37.5 MB |

Use only the recovery from inside the zip. The developer says others won't work.

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
$zip = [IO.Compression.ZipFile]::OpenRead("$PWD\lineage-22.1-20250331-UNOFFICIAL-bouquet.zip")
[IO.Compression.ZipFileExtensions]::ExtractToFile($zip.GetEntry('recovery.img'), "$PWD\recovery.img")
$zip.Dispose()

Get-FileHash *.zip, recovery.img -Algorithm SHA256
```

I found no published checksum for this build. These are the hashes of the files I installed, after checking that the zip was the size GitHub lists and that everything inside it was intact:

```text
b1c2cc61e96d9502ce09cf896354833ada3854c0a751edb003271ec0383e3afd  lineage-22.1-20250331-UNOFFICIAL-bouquet.zip
6e61f65dba2b7ae9fc258a26724af15835eaceb9863685b7e3bf55f48430cef5  recovery.img
```

### Rescue firmware

I had nothing to keep on this phone and **skipped this step. I don't recommend that.** Xiaomi still offered the matching stock firmware in December 2026:

- [`tulip_global_images_V12.0.1.0.PEKMIXM_…tgz`](https://cdnorg.d.miui.com/V12.0.1.0.PEKMIXM/tulip_global_images_V12.0.1.0.PEKMIXM_20201229.0000.00_9.0_global_ac26982758.tgz) (2.6 GB)
- MD5 listed by [Xiaomi Firmware Updater](https://github.com/XiaomiFirmwareUpdater/miui-updates-tracker): `ac2698275889d996a038311917b789c0`

---

## Step 4 — Prepare the phone

1. Copy anything you want to keep to the PC. **Everything on the phone will be erased.**
2. Remove the Google and Xiaomi accounts in Settings, so neither can lock you out after the wipe.
3. Check from the PC that they're gone:

```powershell
adb shell dumpsys account | Select-String 'Account \{'   # nothing listed
```

---

## Step 5 — Start fastboot, and fix the disconnects

```powershell
adb reboot bootloader
fastboot devices
```

The buttons work too: with the phone off, hold **Volume Down + Power** until "FASTBOOT" appears.

### What went wrong

On my laptop (AMD Ryzen, USB 3 ports), Windows recognised the phone in fastboot and lost it within a second. Every command then stopped at `< waiting for any device >`. Changing ports didn't help. Many Xiaomi owners with AMD PCs report the same, often with **"Press any key to shutdown"** on the phone's screen.

Mine showed it too, in tiny letters in the top left corner. It's easy to miss, because the big FASTBOOT logo stays on:

<img src="images/01-fastboot-press-any-key.jpg" width="300" alt="FASTBOOT screen on the Redmi Note 6 Pro, with the tiny text 'Press any key to shutdown' partly visible in the top left corner">

### The fix

These two values tell Windows to skip two questions it asks a device in fastboot. They only affect devices with this fastboot USB ID. Run this in PowerShell **as administrator**:

```powershell
$k = 'HKLM\SYSTEM\CurrentControlSet\Control\usbflags\18D1D00D0100'
reg add $k /v SkipBOSDescriptorQuery /t REG_BINARY /d 01000000 /f
reg add $k /v SkipContainerIdQuery   /t REG_BINARY /d 01000000 /f
```

Unplug the phone, start fastboot again with the buttons, and plug it back in. It stayed connected from then on, with no PC restart.

This is a community fix, and it hasn't worked for everyone. If it doesn't help, restart the PC, or connect the phone through a **USB 2.0 hub**.

To undo it:

```powershell
reg delete $k /v SkipBOSDescriptorQuery /f
reg delete $k /v SkipContainerIdQuery /f
```

---

## Step 6 — Check the cust partition size

This ROM changes the partition layout and uses the old `system`, `vendor` and `cust` partitions together. It expects `cust` to be **832 MiB**, as on the Redmi Note 5 Pro.

[Other owners report](https://github.com/Vektor010/bouquet-dynamic-partitions-fix) that `cust` is 1 MiB smaller on the Redmi Note 6 Pro, and that ROMs like this one then stop with `Error 1`. So check yours:

```powershell
fastboot getvar partition-size:cust
```

| Result | Size | What to do |
|---|---|---|
| `0x34000000` | 832 MiB | The ROM fits as it is. **This is what mine reported.** |
| `0x33F00000` | 831 MiB | Expect `Error 1`. The [project above](https://github.com/Vektor010/bouquet-dynamic-partitions-fix) has a tool that corrects the zip (not tried here) |

Because of those reports, I had already built a corrected zip before checking the phone. It turned out I didn't need it.

---

## Step 7 — Flash and start the recovery

```powershell
fastboot flash recovery recovery.img
fastboot boot recovery.img
```

The second command starts the recovery straight away, so MIUI never gets the chance to start and put its own recovery back.

<img src="images/02-lineage-recovery.jpg" width="300" alt="LineageOS Recovery 22.1 (20250331), product name bouquet, showing Reboot system now, Apply update, Factory reset and Advanced">

> `adb devices` shows the phone as `unauthorized` in recovery. That's fine: sideloading works anyway.

---

## Step 8 — Install LineageOS and format data

Use touch, or the volume buttons to move and Power to select.

1. **Apply update → Apply from ADB**.

   <img src="images/03-apply-from-adb.jpg" width="300" alt="LineageOS Recovery, Apply update menu with Apply from ADB highlighted">

2. On the PC:

   ```powershell
   adb sideload lineage-22.1-20250331-UNOFFICIAL-bouquet.zip
   ```

   The PC stops at around **47%** and then prints `Total xfer: 1.00x`. That's success, not a failure.

3. Check the log on the phone. The last line should be **`Install completed with status 0`**:

   <img src="images/04-install-completed.jpg" width="420" alt="Recovery log after the install, with a few ERROR lines, then 'script succeeded' and 'Install completed with status 0'">

4. **Don't** restart yet. Choose **Factory reset → Format data/factory reset → Format data**. This erases the phone.

### Errors that are safe to ignore

My install succeeded with these in the log. The [developer's guide](https://github.com/Bouquet-Dynamic-Development/Rom-Releases/blob/main/README.md) also says errors are normal on a first install, as long as the installation doesn't stop with one.

| Message | Why it appears |
|---|---|
| `Logical partition metadata has invalid geometry magic signature` | The phone doesn't have the new partition layout yet |
| `Could not read partition table` | Same reason |
| `Failed to mount /cache: File exists` | Didn't affect the install |

### Before the first start

If you **do** want Google apps, install them before the first boot. The developer recommends MindTheGapps for arm64. I didn't install any.

Then go back to the main menu and choose **Reboot system now**.

---

## Step 9 — First boot and checks

Allow up to 15 minutes for the first start. The developer suggests giving the system about two hours before judging its speed.

<img src="images/05-lineage-home-screen.jpg" width="280" alt="Part of the LineageOS 22.1 home screen on the Redmi Note 6 Pro, in Greek">

A fresh system has USB debugging off, so turn it on again (Settings → About phone → tap **Build number** 7 times, then Settings → System → Developer options).

| Feature | Result |
|---|---|
| Touch | ✅ Works (original screen) |
| Wi-Fi | ✅ Works |
| Cameras | ✅ Work |
| Video recording and playback, with sound | ✅ Work |
| Encryption | ✅ On (`ro.crypto.state = encrypted`) |
| Free storage | About 50 GB of 51 GB |
| Built-in browser | ❌ Crashes on every page (see Step 10) |
| 80% charging limit | ❌ Gets stuck in a loop ([details](#known-problem-the-80-charging-limit)) |
| Voice recorder | ❌ Runs, but saved no recording. Not investigated further |
| Interface | About 16% of interface frames were slow in the first half hour (`dumpsys gfxinfo com.android.systemui`) |
| Bluetooth, fingerprint reader, motion sensors | Detected, not tested |
| GPS, infrared remote | Not tested |
| Calls and mobile data | **Not tested**: no SIM |

---

## Step 10 — Install F-Droid and a working browser

### F-Droid

Download [`F-Droid.apk`](https://f-droid.org/F-Droid.apk) and check who signed it. `apksigner` is part of the Android SDK build tools:

```powershell
apksigner verify --print-certs F-Droid.apk
# Signer #1 certificate SHA-256 digest:
#   43238d512c1e5eb2d6569f4a3afbf5523418b82e0a3ed1552770abb9a9c9ccab

adb install F-Droid.apk
```

### Why the built-in browser crashes

```powershell
adb logcat -b crash -d
# Process: org.lineageos.jelly
# Caused by: java.io.FileNotFoundException: MediaSessionAPI.js
```

The browser tries to load that file on every page, and it's missing from this build. Clearing its data or changing its settings can't fix that. A Redmi Note 5 Pro owner [reported a crashing browser](https://github.com/Bouquet-Dynamic-Development/Rom-Releases/issues) on the same build.

### The replacement

Install [**Fennec**](https://f-droid.org/packages/org.mozilla.fennec_fdroid/) from F-Droid. It's Firefox, packaged by F-Droid. It also has its own web engine, so it doesn't depend on the phone's built-in one, which dates from early 2025.

Then make it the default (**Settings → Apps → Default apps → Browser app**), so links stop opening in the broken browser. I used version 162.0.1, and pages open normally.

---

## Step 11 — After the install

- **Never relock the bootloader** with a custom ROM installed. It can stop the phone from starting.
- **Don't expect system updates.** This was the last build when I installed it. Apps from F-Droid still get theirs.
- **Avoid banking and other sensitive accounts** on this phone, because its security patches are old.
- **Leave the 80% charging limit off.** The next section explains why.
- **Turn USB debugging off** when you're finished.

---

## Known problem: the 80% charging limit

LineageOS can stop charging at a set level (**Settings → Battery → Charging control**). On this build, **leave it off**. Once the battery reached the limit, its notification kept appearing and disappearing.

### Why it happens

The log shows the phone "unplugging" itself about every 1.5 seconds:

```powershell
adb logcat -d | Select-String 'LineageHealth'
# Power disconnected, stop monitoring battery
# Power connected, start monitoring battery
# Current battery level: 84.0, target: 80, limit set: true
# Power disconnected, stop monitoring battery
```

1. The battery is at the limit, so LineageOS tells the phone to stop charging.
2. The switch it uses, `charging_enabled`, cuts **all** power from the cable, not just the charging.
3. LineageOS thinks the cable was unplugged and lifts the limit, so the power comes back.
4. That looks like the cable being plugged in, and the loop starts again.

Turning the limit off stopped the loop straight away. I found no setting that fixes it. Hiding the notification wouldn't help, because the power would still be cutting in and out.

---

## Going back to stock

*I haven't tried this.* The stock firmware from Step 3 is made for flashing in fastboot, with Xiaomi's MiFlash tool or the scripts inside the package.

> ⚠️ MiFlash has a **"clean all and lock"** option. **Don't choose it:** it relocks the bootloader. Use "clean all" instead, which erases the phone but leaves it unlocked.

---

## Troubleshooting summary

| Problem | Cause | Fix |
|---|---|---|
| `< waiting for any device >` or "Press any key to shutdown" | Fastboot drops the USB connection, often on AMD PCs | The two registry values in Step 5, or a USB 2.0 hub |
| `Block device cust size is too small`, `Error 1` | The ROM expects a larger `cust` partition | Check the size in Step 6 |
| Install refused: `This package is for device: bouquet` | Wrong recovery | Use the `recovery.img` from inside the zip |
| Sideload stops at 47% | Normal | `Total xfer: 1.00x` means success |
| `ERROR` lines in the install log | Normal on a first install | Fine if it ends with `Install completed with status 0` (Step 8) |
| The phone keeps returning to recovery | Data wasn't formatted | **Format data**, then restart |
| Touch doesn't work in LineageOS | Reported by others, once after a replacement screen | No fix known |
| The charging notification keeps appearing and disappearing | The 80% limit cuts the cable's power, in a loop | Turn off Charging control ([details](#known-problem-the-80-charging-limit)) |
| The browser closes on every page | A file is missing from this build | Install Fennec (Step 10) |

---

## Credits and links

- **NopeNopeGuy:** LineageOS 22.1 for `bouquet` · [releases](https://github.com/Bouquet-Dynamic-Development/Rom-Releases/releases) · [install guide](https://github.com/Bouquet-Dynamic-Development/Rom-Releases/blob/main/README.md)
- **duckyduckG:** the unified kernel for both phones
- **Vektor010:** [research on the `cust` partition and dynamic partitions](https://github.com/Vektor010/bouquet-dynamic-partitions-fix)
- **XDA:** [fastboot fix for AMD Ryzen PCs](https://forum.xda-developers.com/t/fix-fastboot-not-working-on-ryzen-cpu.4182879/)
- **F-Droid:** <https://f-droid.org/>

Xiaomi, Redmi and MIUI are trademarks of Xiaomi. LineageOS is a trademark of LineageOS LLC. This guide is not affiliated with or endorsed by either.
