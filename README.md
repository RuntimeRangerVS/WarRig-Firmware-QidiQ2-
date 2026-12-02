<p align="center">
  <img src="docs/images/hero.png" alt="WarRig Firmware Mod for the QIDI Q2" width="100%">
</p>

<p align="center">
  <img alt="Printer" src="https://img.shields.io/badge/printer-QIDI%20Q2-ff7a12">
  <img alt="Stock firmware" src="https://img.shields.io/badge/stock%20firmware-01.01.02.01%20to%2001.01.03.04-555">
  <img alt="Version" src="https://img.shields.io/badge/WarRig-V1.0-ff9a3c">
  <img alt="Languages" src="https://img.shields.io/badge/languages-8-555">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0--only-555">
  <a href="https://buymeacoffee.com/warrigdev"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-support%20WarRig-ffdd00?logo=buymeacoffee&logoColor=black"></a>
</p>

> [!WARNING]
> **Still in testing - updates are announced in the WarRig Companion app.**
> WarRig is an unofficial Firmware Mod, not made, endorsed or supported by QIDI. It is provided as it is, with no
> warranty, and you use it at your own risk: the developer takes no responsibility for damage to the printer, the
> box, your prints or data, or for a void or refused warranty. Read [Pros and cons](#pros-and-cons) and the
> [Disclaimer](#disclaimer) first.

## What's new

| | |
|---|---|
| **Pop-up menus** | Settings with more than two choices (Bed mesh, Reuse bed mesh, Z tilt, Quiet mode, TPU speed) open a short menu with a line on what each choice does. On/off settings keep their switch. |
| **Clearer names** | Keep filament loaded, Faster print start, Leave filament in head, Motor tuning (TMC), Safe saving and more - the screen and the app use the same names. |
| **Bed mesh settings** | Toolbox > Levelling > Bed mesh: 6x6 or 9x9 points, fade out, and touches per point. |
| **Quiet mode: Silent** | Off / 70% / Silent - Silent also puts the X and Y motors in their quiet mode below 100 mm/s. |
| **Printer sounds** | The printer's own beeper for a finished print, a filament runout and an error. All off by default. |
| **Lower bed** | Control > Motion > Lower bed sends the bed to the bottom without homing first. |
| **Dry while printing** | Box drying can keep running during a print. |
| **Cleaner purge** | The part fan stays off while purging over the chute (like stock), then a quick pull-back, so purged filament no longer sticks to the nozzle. |
| **Spool weight and Spoolman** | Grams left per slot, taken off after every print, a check before a print starts, and optional Spoolman. |
| **Cold pull guide** | Toolbox > Care > Cold pull walks you through cleaning the nozzle. |
| **Cleaner pages** | Page bar down the left, HD icons in the theme colour, bigger Filament drawing, pages that use the whole screen. |

The full change list is in `CHANGELOG.txt` in the package.

---

## What it is

WarRig replaces the stock touchscreen program on a QIDI Q2 with its own and adds print macros ("V1") for shorter
print starts, a better-behaved box and more calibration tools. It runs next to the stock Klipper and Moonraker:
**nothing is flashed**, a full backup is made before the first install, and the stock screen stays on the printer -
one button puts it back.

Everything that changes how a print runs is **off by default**, so prints run like stock until you switch
something on. Your choices are saved and shared with the WarRig Companion app.

<p align="center"><img src="docs/images/overview.png" alt="WarRig V1.0 at a glance" width="100%"></p>

<p align="center"><img src="docs/images/gallery.png" alt="Screens of the WarRig Firmware Mod" width="100%"></p>

<details>
<summary><b>More screens</b></summary>
<br>

<img src="docs/images/screens/home_idle.png" width="49%"> <img src="docs/images/screens/temperature.png" width="49%">
<img src="docs/images/screens/menu_quiet.png" width="49%"> <img src="docs/images/screens/n58_po_after.png" width="49%">
<img src="docs/images/screens/files.png" width="49%"> <img src="docs/images/screens/details_3mf.png" width="49%">
<img src="docs/images/screens/n57_levelling.png" width="49%"> <img src="docs/images/screens/n58_tools.png" width="49%">
<img src="docs/images/screens/printer_sounds.png" width="49%"> <img src="docs/images/screens/n58_system_status.png" width="49%">
<img src="docs/images/screens/n58_system_tweaks.png" width="49%"> <img src="docs/images/screens/n58_system_reset.png" width="49%">
<img src="docs/images/screens/bedmesh_3d_turned.png" width="49%"> <img src="docs/images/screens/al1_companion.png" width="49%">
</details>

---

## Features

- **Screen** - a page bar down the left (Home, Print, Filament, Control, Toolbox, Settings), side panels that open
  over the page, a quick menu on the right edge, 8 languages and a theme colour wheel.
- **Print start** - Stock, Quick, Fastest or Custom. Fewer homings, the nozzle heats close to the bed, a short
  prime line next to the print, bed mesh by print width, print area or whole bed, a mesh that can be reused,
  optional gantry levelling and no reload when the right filament is already in.
- **Filament and box** - a drawn box with every slot, load / unload / eject, drying in the box or on the bed,
  spool turning while drying, drying while printing, auto refill, RFID, a guided external-spool load, spool weight, and a choice after
  every print: leave the filament in the head or send it back to the tube.
- **Toolbox** - full calibration, Z tilt, bed mesh with its settings, Z offset with per-plate offsets, bed
  screws measured by the nozzle, input shaper, PID, pressure advance, flow, extruder calibration, skew
  correction, firmware retraction, tuning tower, cold pull, maintenance reminders and a 4-minute self test.
- **Control** - air system (Auto, Cooling, Heating, Off) with every fan's rpm, temperatures with a live graph and
  presets, speed, motion and the bed mesh in 3D.
- **Files** - thumbnails, `.gcode.3mf` details, a 3D layer view, a job queue and a print history.
- **Settings > System** - status, tweaks (small system log, Wi-Fi always awake, Klipper priority, Motor tuning
  (TMC), maker's cloud link off, safe saving) and a two-level reset.
- **Remote and alerts** - optional Tailscale and ntfy, set up by scanning one QR code. No vendor cloud.

<details>
<summary><b>Print options in detail</b></summary>
<br>

**Print start** (Settings > Print options). Pick Stock, Quick or Fastest, or Custom to set each one:

| Option | Choices (stock first) |
|---|---|
| Bed mesh | Print width (stock) / Print area / Whole bed |
| Reuse bed mesh | Every print (stock) / If nothing changed / Always saved |
| Z tilt | Every print (stock) / Before nozzle clean / Skip |
| Keep filament loaded | Off / On - no unload and flush if the right slot is in the head |
| Faster print start | Off / On - shorter waits, quicker purge and moves |
| Faster probing moves | Off / On - 250 mm/s between mesh points (Klipper restarts) |
| Preheat early | Off / On - heats while you are on the Start print page |
| Chamber pre-heat | Off / On - for prints with a bed of 90 °C and more |

**Printing & after**

| Option | Default |
|---|---|
| Leave filament in head | Off - back to the tube, like stock |
| Quiet mode | Off / 70% / Silent |
| Runout sensor | **On** |
| Power-loss resume | **On** - saves the position every 10 s |
| Firmware retraction | Off |
| Skew correction | Off - measure it first in Toolbox > Tuning |
| Light off after print | Off |
| Timelapse | Off |
| TPU speed | Off / 70% / 50% for TPU, TPE and PEBA |
</details>

---

## Install

You need a QIDI Q2 on a firmware from the [compatibility](#compatibility) table, a Windows 10 or 11 PC on the same
network, and the printer's SSH password (you type it into WarRig Control on your own PC). Public downloads will be on
the **Releases** page.

1. Unzip the package and double-click **`BUILD_WARRIG_CONTROL.cmd`**. It builds and starts `WarRigControl.exe` with
   the compiler built into Windows. If SmartScreen asks, choose *More info* > *Run anyway*.
2. In **Printer settings**, enter the printer's IP address and password. They are kept in `WarRig_Printer.ini`
   next to the program - **keep that file private.**
3. Press **Install** on Home. It makes a full backup first (20-45 minutes), checks the firmware and that the printer
   is idle, then builds WarRig on the printer (10-20 minutes the first time).
4. Switch over now, or try it for 3 minutes first. On the printer, accept the **print macros** update it offers.

**Update** the same way - only what changed is rebuilt. **Remove** with *Install & update > Remove the Firmware
Mod* or on the printer in Settings > Updates > Back to stock screen; calibration and prints are kept.

<p align="center"><img src="docs/images/pctool.png" alt="WarRig Control" width="80%"></p>

<details>
<summary><b>WarRig Control pages</b></summary>
<br>

| Page | What it does |
|---|---|
| **Home** | Printer status, install, and quick actions: backup, full test, diagnostic log, phone alerts QR code. |
| **Install & update** | Guided install and update, 3-minute try, USB installer, remove. |
| **Backup & restore** | Full backup (files, or files and a full image), quick backup, restore. |
| **Remote & alerts** | Tailscale on the printer and phone alerts. |
| **Tools** | Box load timing, faster box feed, clear the screen PIN, services, clean-up, change the printer password. |
| **Help & logs** | Full test (PC, printer, services, macros, box, system), diagnostic log, logs folder. |

Everything that changes the printer asks first and only runs while the printer is idle.
</details>

---

## Compatibility

| Stock firmware | Status |
|---|---|
| 01.01.03.04, 01.01.03.02 | tested on a printer |
| 01.01.03.01, 01.01.02.01 - 01.01.02.04 | checked against its configuration |
| newer than 01.01.03.04 | the installer stops and changes nothing |

The installer reads the firmware version first and adapts the print macros to that firmware's box commands.

---

## Pros and cons

<details>
<summary><b>Pros</b></summary>
<br>

- A faster, clearer touch screen in 8 languages.
- Shorter print starts, every change a switch that is off by default.
- More calibration: bed screws by probe, skew, firmware retraction, tuning tower, motor tuning, mesh settings.
- Better box handling, spool weight and drying.
- Safety built in, a full backup first, nothing flashed, one-step remove.
- A keeper puts your calibration and macros back if a stock update replaces them (on tested firmware).
</details>

<details>
<summary><b>Cons</b></summary>
<br>

- **Unofficial.** It may affect your warranty and support. Remove WarRig before asking QIDI for help.
- **Stock updates are held back** while WarRig is the screen: remove WarRig, update, install again.
- **Not on the WarRig screen:** the QIDI cloud and app login, the camera view, camera print-failure detection,
  build plate detection, the network speed test and online stock updates. Use the Companion app or the web
  interface for the camera.
- **Needs a Windows PC** to install, and the first install takes a while.
- **Two small changes in Klipper's own files** for safe saving (originals kept and put back on remove).
- **Motor tuning (TMC)** changes the drivers used for homing - home once and watch after switching it on.
- **Small screen, dense pages** (480 x 272), and translations may have rough spots.
- **QIDI Q2 only.**
</details>

---

## Safety

- Risky tools lock while printing; temperatures follow the printer's own limits (nozzle 350 °C, bed 120 °C,
  chamber 65 °C at most).
- Stop asks twice. The full factory reset needs the button held for 3 seconds and makes a config backup first.
- The nozzle is kept clear of the bed: parking lowers the bed first and only the paper tests bring the nozzle down.
- If the screen crashes three times in two minutes the stock screen takes over; a frozen screen restarts after 60 s.
- Print macros and Klipper changes are undone at once if Klipper does not come back ready.

---

## The WarRig ecosystem

<p align="center"><img src="docs/images/ecosystem.png" alt="WarRig ecosystem" width="100%"></p>

The printer is the hub. Settings and next-print options are shared through Moonraker's own database with
[WarRig Companion](https://github.com/RuntimeRangerVS/WarRigCompanionApp) (Android),
the [OrcaSlicer plugin](https://github.com/RuntimeRangerVS/WarRig-Orcaslicer-Plugin) and WarRig Control.

---

## FAQ

<details><summary><b>Is anything flashed to the printer's boards?</b></summary>

No. WarRig is a program and a set of macros next to the stock firmware.
</details>

<details><summary><b>The new tools say they need the newest print macros.</b></summary>

Accept the update the screen offers, or use Settings > Updates > Re-install print macros.
</details>

<details><summary><b>What is the difference between the two resets?</b></summary>

**WarRig settings** switches WarRig back to stock behaviour and deletes nothing. **Full factory reset** works like
the stock reset (print files, timelapses, history and saved settings go) but keeps `printer.cfg` and WarRig.
</details>

<details><summary><b>The screen went back to the stock screen by itself.</b></summary>

That is the crash fallback. Run the full test in WarRig Control and make a diagnostic log.
</details>

<details><summary><b>Does WarRig need the internet or an account?</b></summary>

No. Tailscale and ntfy are optional.
</details>

---

## Credits

[LVGL](https://lvgl.io) (MIT) for the screen, [Inter](https://rsms.me/inter/) (SIL OFL) for the type,
[Klipper](https://www.klipper3d.org) and [Moonraker](https://github.com/Arksine/moonraker) already on the printer,
and optional [Tailscale](https://tailscale.com) and [ntfy](https://ntfy.sh). See the
[third-party notices](THIRD_PARTY_NOTICES.md).

WarRig is free. If it saves you time, you can [buy me a coffee](https://buymeacoffee.com/warrigdev) - optional, and
bug reports and ideas are just as welcome.

## License

Copyright (c) 2026 RuntimeRangerVS. Licensed under the [GNU General Public License, version 3](LICENSE)
(`GPL-3.0-only`). If you redistribute a WarRig binary, provide the corresponding source for that exact build,
including the scripts needed to build and install it.

## Disclaimer

WarRig is an independent, unofficial Firmware Mod. QIDI, Q2 and QIDI Studio are names of their owners, used only to
say which printer WarRig is for. WarRig is provided "as is", without warranty of any kind. You install and use it
entirely at your own risk; the developer is not responsible for any damage or loss from installing, using,
updating or removing it - including damage to the printer or box, failed prints, fire or heat damage, lost files,
downtime, or a voided or refused warranty. Keep the full backup, run the full test, don't leave the printer
printing unattended until you trust it, and remove WarRig before asking QIDI for support.
