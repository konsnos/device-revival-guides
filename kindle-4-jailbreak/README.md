# Reviving and jailbreaking a Kindle 4 (non-touch) in 2026

> 🤖 This guide was written with Claude Opus 5.5, based on a real troubleshooting session.

A step-by-step log of bringing an old **Kindle 4 non-touch** (model **D01100**, 2011) back to life, jailbreaking it, and getting **KUAL**, **MRPI** and **KOReader** running. It also covers the problems I hit along the way and how each one was fixed.

The biggest gotcha is in [Step 5](#step-5--fix-this-item-is-not-signed-by-an-authorised-developer). The old developer keys that most guides tell you to install (MKK, 2014) **expired in April 2025**, so KUAL refuses to open until you install the **2025 keystore update**.

> ⚠️ Jailbreaking is at your own risk. Everything here is reversible in principle, but you are modifying the device's system files.

## Contents

1. [Identify the device](#step-1--identify-the-device)
2. [Problem: the Kindle looked dead and Windows didn't see it](#step-2--problem-the-kindle-looked-dead-and-windows-didnt-see-it)
3. [Jailbreak completes](#step-3--jailbreak-completes)
4. [Install KUAL and MRPI](#step-4--install-kual-and-mrpi)
5. [Fix "This item is not signed by an authorised developer"](#step-5--fix-this-item-is-not-signed-by-an-authorised-developer)
6. [KUAL works](#step-6--kual-works)
7. [Install KOReader](#step-7--install-koreader)
8. [Add books](#step-8--add-books)
9. [Troubleshooting summary](#troubleshooting-summary)
10. [Credits and links](#credits-and-links)

---

## Step 1 — Identify the device

The model number is printed on the back. **D01100** is the Kindle 4 non-touch (5-way pad, no keyboard, no touchscreen). Hacking guides call it a **legacy** device (older than the Kindle Touch, "K5"), and that matters: you need the *legacy* versions of every tool.

<img src="images/01-back-model-d01100.jpg" width="360" alt="Back of the Kindle showing model number D01100">

---

## Step 2 — Problem: the Kindle looked dead and Windows didn't see it

**Symptoms**

- The orange charging light was on, but the screen showed only garbage: a black screen with white streaks.
- Plugging it into the laptop did nothing. No drive appeared in File Explorer.

<img src="images/02-garbled-screen.jpg" width="360" alt="Kindle screen black with white streaks">

**Diagnosis**

I asked Windows what it sees on USB. Every Amazon device has the USB vendor ID `1949`, and nothing with that ID showed up. Windows didn't even log a failed connection attempt.

```powershell
# Is any Kindle/Amazon device present (or ever seen)?
Get-PnpDevice | Where-Object { $_.InstanceId -match 'VID_1949' -or $_.FriendlyName -match 'kindle' } |
  Format-Table Status, Present, FriendlyName, InstanceId -AutoSize

# What USB devices are connected right now?
Get-PnpDevice -PresentOnly | Where-Object { $_.InstanceId -like 'USB\*' } |
  Format-Table Status, FriendlyName, InstanceId -AutoSize
```

The orange light meant the Kindle was getting **power** but sending no **data**. That pointed to two things:

1. The Kindle itself was frozen or had a deeply drained battery (hence the garbled screen).
2. Separately, a cable or connection problem was stopping data from getting through.

**Fix**

1. **Charge it for a long time.** A deeply drained Kindle needs a few hours of charge before it will boot.
2. **Hard reset:** hold the power button (bottom edge, next to the USB port) for about **40 seconds**, then release. The Kindle booted. See Step 3.
3. **USB still not detected after booting.** Here the problem really was the connection. I tried several cables, then tested a phone on the same laptop port with the same cable to rule out the laptop side. Once a cable that actually carries data was seated properly, Windows immediately mounted the Kindle as a drive called **`Kindle`** (FAT32, about 1.4 GB).

> **Tip:** many micro-USB cables can charge but can't carry data. If the Kindle charges but never shows up, swap the cable before assuming the worst. Plug straight into the laptop, not through a hub. If it only connects when the plug is held at an angle, the Kindle's USB port is worn.

---

## Step 3 — Jailbreak completes

The jailbreak files had already been copied onto the Kindle earlier (the **NiLuJe K4 Jailbreak** from KindleModding: `data.tar.gz`, `ENABLE_DIAGS` and `diagnostic_logs` to the root of the drive, then boot into diagnostics and reboot). After the hard reset, the Kindle finished the jailbreak on its own:

| Jailbreak running | Done: "You are Jailbroken" in the library |
|---|---|
| <img src="images/03-jailbreak-screen.jpg" width="320" alt="Kindle JailBreak screen: Please wait a moment while your Kindle is being freed"> | <img src="images/04-you-are-jailbroken.jpg" width="320" alt="Library showing a 'You are Jailbroken' item"> |

Before going further, **turn on Airplane mode** (Home → Menu → Turn Wireless Off) so that an Amazon over-the-air update can't undo the jailbreak.

---

## Step 4 — Install KUAL and MRPI

- **KUAL** (Kindle Unified Application Launcher) is the menu that runs custom apps (called *extensions*).
- **MRPI** (MobileRead Package Installer) installs `.bin` app packages.

Both come from the KindleModding **legacy** page: <https://kindlemodding.org/jailbreaking/Legacy/post-jailbreak/installing-kual-mrpi/>

| File | Where it goes on the Kindle drive |
|---|---|
| `KUAL-KDK-1.0.azw2` (the "K4 and older" row) | `documents/` |
| `kual-mrinstaller-1.7.N-r19303.zip` (MRPI, legacy) → extract it | copy its `extensions/` and `mrpackages/` folders to the **root** of the drive |

Eject the Kindle and **KUAL** appears in the library like a book.

> On the Kindle 4, KUAL is a *Kindlet* (`.azw2`), not a "booklet". Don't use the KUAL booklet `.bin`, which is for newer Kindles.

---

## Step 5 — Fix "This item is not signed by an authorised developer"

**Symptom:** opening KUAL from the library shows:

<img src="images/05-not-signed-error.jpg" width="360" alt="Error dialog: This item is not signed by an authorised developer. Please contact the developer.">

### What didn't work

The classic advice is to install the **MobileRead Kindlet Kit (MKK)**, which adds the community developer keystore that Kindlets are checked against. I installed `Update_mkk-20141129-k4-ALL_install.bin` from `kindle-mkk-20141129-r18833.tar.xz` (Home → Menu → Settings → Menu → **Update Your Kindle**). It installed fine, **but the error stayed**.

### Root cause

I compared the certificates KUAL is signed with (inside `KUAL-KDK-1.0.azw2` → `META-INF/*.RSA`) against the certificates in the 2014 MKK `developer.keystore`:

- The 2014 keystore's `dktest` / `ditest` / `dntest` keys **expired on 2025-04-17**.
- On **2025-04-19** NiLuJe re-signed KUAL with **new** test keys (valid 2000–2100).
- **None** of KUAL's current signing certificates are in the 2014 keystore. Reinstalling the old MKK can never fix this.

### The fix that worked

NiLuJe posted a keystore-only update on MobileRead in April 2025: **`DevCerts-20250419-KeyStore.zip`**, with one file per Kindle model (see the [MKK thread](https://www.mobileread.com/forums/showthread.php?t=233932) and [NiLuJe's post](https://www.mobileread.com/forums/showpost.php?p=4506164)).

1. From the zip, copy **`Update_mkk-20250419-k4-ALL_keystore-install.bin`** to the **root** of the Kindle drive. Make sure no other `.bin` files are there.
   SHA-256 of the file I used: `AE662C403498978C918BEF67A7CFB182C82204513F4EA8FAEE49F9A975535CAA`
2. Eject, then go to **Home → Menu → Settings → Menu → Update Your Kindle**.

| Update running | Update successful |
|---|---|
| <img src="images/06-keystore-update-running.jpg" width="320" alt="Software Update in progress screen"> | <img src="images/07-keystore-update-successful.jpg" width="320" alt="Update successful, Kindle is restarting"> |

3. The Kindle restarts by itself. Restart it once more for good measure (Menu → Settings → Menu → Restart).

<img src="images/08-restarting.jpg" width="320" alt="Kindle start-up screen with tree">

**What the package does:** it copies one new `developer.keystore` to `/var/local/java/keystore/` and nothing else. I unpacked it to check that this keystore contains exactly the certificates KUAL is signed with. NiLuJe calls the package "untested" on old devices, but it worked on this Kindle 4.

> **Note:** if the Kindle is still plugged into the computer after it restarts, it goes straight into **USB Drive Mode**, and you can't open anything until you eject. That's normal.
>
> <img src="images/09-usb-drive-mode.jpg" width="280" alt="USB Drive Mode screen">

---

## Step 6 — KUAL works

Eject, open **KUAL** from the library, and the launcher appears. The bottom line confirms the build and the device: `v2.7.37-gfcb45b5 (20250419,a) ▪ K4`.

<img src="images/10-kual-menu.jpg" width="360" alt="KUAL menu with KUAL, Helper and Quit entries">

- **KUAL ▽:** the launcher's own options.
- **Helper ▽ → Install MR Packages:** runs MRPI. It installs any `.bin` packages you've put in `mrpackages/`.
- **× Quit:** closes KUAL (Home also works).

---

## Step 7 — Install KOReader

[KOReader](https://github.com/koreader/koreader) is a much better reader than the stock one. It handles EPUB, PDF, DjVu, CBZ, FB2 and more, and gives you full control over fonts and margins.

1. From the [KOReader releases](https://github.com/koreader/koreader/releases), download **`koreader-kindle-legacy-<version>.zip`**. The *legacy* build is the one for the Kindle 2, DX, 3 and 4. I used `v2026.07.1`.
2. Extract it and copy its `koreader/`, `extensions/` and `launchpad/` folders to the **root** of the Kindle drive. If it asks, merge with the existing `extensions/` folder.
3. Eject, then open **KUAL → KOReader → Start KOReader**.

**Using it on the non-touch Kindle**

- Its own file browser opens. Go into `documents` with the 5-way pad and press the centre button to open a book.
- The **side buttons** turn pages.
- The **Menu** button opens KOReader's menu: font, size, margins, line spacing, table of contents, bookmarks and dictionary.
- Choose **Exit** in the menu to go back to the normal Kindle interface.

---

## Step 8 — Add books

Copy EPUB/PDF/MOBI/FB2/CBZ/TXT files into `documents/` on the Kindle drive. EPUBs don't show up in the stock Kindle library, only in KOReader.

Free, public-domain classics to start with:

- [Project Gutenberg](https://www.gutenberg.org/): e.g. *Pride and Prejudice* (`/ebooks/1342`), *The Adventures of Sherlock Holmes* (`/ebooks/1661`). Choose the "EPUB3" download.
- [Standard Ebooks](https://standardebooks.org/): carefully typeset public-domain EPUBs.

---

## Troubleshooting summary

| Problem | Cause | Fix |
|---|---|---|
| Orange light on, screen shows black with white streaks | Kindle frozen / battery deeply drained | Charge for 2–3 hours, then hold power for about 40 seconds |
| Kindle charges but never appears in Windows | Charge-only cable, or a badly seated plug | Use a known data cable, plug straight into the laptop, test the port with a phone |
| "This item is not signed by an authorised developer" when opening KUAL | 2014 MKK keystore keys expired 2025-04-17; KUAL re-signed with new keys | Install `Update_mkk-20250419-k4-ALL_keystore-install.bin` from `DevCerts-20250419-KeyStore.zip` via *Update Your Kindle* |
| Reinstalling the 2014 MKK doesn't help | Same as above: the old keystore doesn't contain the new certificates | Use the 2025 keystore update instead |
| After a restart the Kindle only shows "USB Drive Mode" | It's still connected to a computer | Eject from Windows, keep the cable if you want to charge |
| KUAL breaks again later | Amazon update or registering/deregistering the device reset the keystore | Reinstall the **2025** keystore update; keep Airplane mode on |

---

## Credits and links

- **NiLuJe, ixtab, twobob, stepk and the MobileRead community:** KUAL, MRPI, MKK and the K4 jailbreak.
  - [Snapshots of NiLuJe's hacks](https://www.mobileread.com/forums/showthread.php?t=225030)
  - [MKK thread](https://www.mobileread.com/forums/showthread.php?t=233932)
  - [KUAL thread](https://www.mobileread.com/forums/showthread.php?t=203326)
- **KindleModding:** [legacy KUAL & MRPI guide](https://kindlemodding.org/jailbreaking/Legacy/post-jailbreak/installing-kual-mrpi/), [K4 jailbreak](https://kindlemodding.org/jailbreaking/Legacy/K4-Jailbreak/)
- **KOReader:** <https://github.com/koreader/koreader>
- **MobileRead Wiki:** [Kindle Hacks Information](https://wiki.mobileread.com/wiki/Kindle_Hacks_Information), [KUAL](https://wiki.mobileread.com/wiki/KUAL)

Kindle is a trademark of Amazon. This guide is not affiliated with or endorsed by Amazon.
