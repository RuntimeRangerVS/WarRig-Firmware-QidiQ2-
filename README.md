<p align="center">
  <img src="docs/images/hero.png" alt="WarRig Firmware Mod for the QIDI Q2" width="100%">
</p>

<p align="center">
  <img alt="Printer" src="https://img.shields.io/badge/printer-QIDI%20Q2-ff7a12">
  <img alt="Stock firmware" src="https://img.shields.io/badge/stock%20firmware-01.01.02.01%20to%2001.01.03.04-555">
  <img alt="Version" src="https://img.shields.io/badge/WarRig-V1.3.21-ff9a3c">
  <img alt="Languages" src="https://img.shields.io/badge/languages-12-555">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0--only-555">
  <a href="https://buymeacoffee.com/warrigdev"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-support%20WarRig-ffdd00?logo=buymeacoffee&logoColor=black"></a>
</p>

> [!WARNING]
> WarRig is an unofficial Firmware Mod, not made, endorsed or supported by QIDI. It comes with no warranty and you
> use it at your own risk. Read [Pros and cons](#pros-and-cons) and the [Disclaimer](#disclaimer) first.

## What WarRig is

WarRig gives the QIDI Q2 a new touchscreen and its own print macros ("V1"), running next to the stock Klipper
and Moonraker. **Nothing is flashed.** A backup is made before the first install, the stock screen stays
on the printer, and one button puts it back.

Everything that changes how a print runs is **off by default** – prints run like stock until you switch
something on. The printer screen, the WarRig Companion app and the OrcaSlicer plugin share the same settings,
so a change in one shows up in the others.

<p align="center"><img src="docs/images/gallery.png" alt="Pages of the WarRig Firmware Mod" width="100%"></p>

## What's new in V1.3.21

**Fixes**

| | |
|---|---|
| **Screen status** | Fixes V1.3.21 showing an old status, for example *printing* while the printer is idle. If you are on V1.3.21, update. |
| **External spool on printers without a filament box** | The side spool now shows as loaded on Home and on the Filament page, and prints start from it like stock. With the box setting switched off, prints also run from the external spool. |
| **External spool after Unload** | After the screen's own Unload, the external spool shows *None loaded* and offers *Load* again, even when the toolhead sensor still reads filament. |
| **No box, no box question** | Printers without a filament box are no longer asked *Filament box found – switch on?* |
| **Night mode after a restart** | Night mode stays set when Klipper restarts in the night (after an install or an error): the fan limits are checked every 15 seconds and set again, and the lights go off again. Lights you switched back on yourself are left alone. |
| **Old version still showing after an install** | An install now always rebuilds every part of the screen program, then checks that every part is the new version. This fixes printers that kept showing the version before. |
| **Spool weight** | Spools from 1000 g to 5000 g can be typed in. |

**New on the printer screen**

| | |
|---|---|
| **Printer report** | Settings > Logs and report makes one file that says what went wrong: versions, settings and the last errors, no passwords. A copy goes onto the USB stick when one is in the printer. |
| **Klipper can't start** | When Klipper can't start, the screen says why and offers the repair: put the print macros back, restore the newest settings backup, or reset. |
| **Time left** | Uses the slicer's own percent marks in the file when they are there, so it follows the print more closely. |
| **Bed has moved** | After a bed mesh, the screen compares it with the last one at the same bed temperature and warns when the bed has moved (off, 0.10, 0.15 or 0.25 mm). During a print it only shows a short note. |

**New in WarRig Control 2.3**

| | |
|---|---|
| **One screen** | Your printers are in a list on the left; the picked printer, its buttons and the running job are on the right. Tabs across the top: Printers, Backups, Reports, Help. The pages follow the window when you resize it. |
| **Several printers** | Every printer has a row with its version, state and temperatures. Pick one to work on it. Logins are saved encrypted for each printer. |
| **Install on several printers** | Tick the printers and press *Update*: three are done at a time. The job shows Send, Build, Screen and Check with its progress, and only says *Done* when the printer's screen reports the new version. A printer that is printing or off is left alone; *Update when idle* installs as soon as its print has finished. |
| **Package & updates** | One page for new builds: from GitHub (looked up at the start and every hour) or from a zip you were sent. The Package button turns orange when a newer build is out. |
| **All printers at once** | Back up every ready printer, make a report from each, and use one phone-alert topic on all of them. |
| **Reports** | Report, full test and the printer's own logs on one page, with every saved file listed by printer. |
| **WarRig Setup** | `WarRig_Setup.exe` installs WarRig Control for your Windows user (no admin rights) with the WarRig build of that day inside. |

<p align="center"><img src="docs/images/v1/30_printer_stopped.png" width="49%"> <img src="docs/images/v1/03_filament_box.png" width="49%"></p>

---

## The pages

### Home

<img src="docs/images/v1/01_home_printing.png" width="60%">

The print card shows the file, progress, layer, time left, finish time, flow and pressure advance. Nozzle, bed,
chamber and Z offset are one tap away. While printing: Stop, Pause, Skip object, Speed and Fans. When idle: Print
files, what is loaded, Preheat and Cool down.

### Filament

<img src="docs/images/v1/02_filament.png" width="49%"> <img src="docs/images/v1/03_filament_box.png" width="49%">

The box slots and the external spool with what is loaded and what is in the head. Load, unload, eject, box
humidity and temperature, drying in the box or on the bed, and materials with their temperatures.

### Control and air system

<img src="docs/images/v1/06_control.png" width="49%"> <img src="docs/images/v1/07_air_system.png" width="49%">

Air system, speed, motion, nozzle, bed and chamber – each tile shows its live value. The air system works like
stock (Auto, Cooling, Heating, Off) with sliders and live rpm for every fan. Motion has a second tab, *Extruder*,
to feed filament by hand once the nozzle is hot.

### Toolbox

<img src="docs/images/v1/09_toolbox_tools.png" width="49%"> <img src="docs/images/v1/10_levelling.png" width="49%">
<img src="docs/images/v1/11_bed_mesh_3d.png" width="49%"> <img src="docs/images/v1/12_bed_screws.png" width="49%">
<img src="docs/images/v1/13_tuning.png" width="49%"> <img src="docs/images/v1/16_care.png" width="49%">

| Tab | What is in it |
|---|---|
| **Tools** | Clean nozzle, cut filament, park head, self test, cold pull, home all, lower bed, motors off |
| **Levelling** | Full calibration (Z tilt, bed mesh and resonance in one go), Z tilt, bed mesh (heat map, numbers, 3D), Z offset per plate, bed screws measured by the nozzle |
| **Tuning** | Input shaper, PID nozzle, PID bed, pressure advance, flow rate, extruder calibration, skew correction, firmware retraction, tuning tower |
| **Tweaks** | Small system log, Wi-Fi always awake, Klipper priority, motor tuning (TMC), maker's cloud link off, safe saving, board fan |
| **Care** | Maintenance schedule with reminders – shafts, lead screws, desiccant, PTFE tubes, fans – and your own items |

### Board fan

<img src="docs/images/v1/14_tweaks.png" width="49%"> <img src="docs/images/v1/15_board_fan.png" width="49%">

Stock runs the mainboard fan at full speed whenever the Z motors are on – and the Q2 keeps them on, so it never
slows down. With a level chosen in Toolbox > Tweaks:

| Printer | Board fan |
|---|---|
| Printing, heating or extruder motor on | 100 %, and for 60 s after |
| Idle | your level – 60, 40 or 25 % |
| Idle and warm (50 °C and up) | speeds up, 100 % at 65 °C |
| Klipper shut down | 100 % |

The fan never stops. Switching it on or back to *Stock* asks first because Klipper restarts once, and the change
is undone at once if Klipper does not come back; changing the level after that needs no restart. *Stock* puts the
original setting back exactly.

### Print options

<img src="docs/images/v1/17_print_options.png" width="60%">

**Start mode:** Stock (default), Quick or Fastest – one choice instead of a page of switches. *Custom* opens its
own page for bed mesh, reuse mesh, keep filament in head, Z tilt, faster start and faster probing.

| Before print | During print | After print |
|---|---|---|
| Bed mesh | Runout sensor | Light off after print |
| Reuse bed mesh | Power-loss resume | |
| Keep filament in head | Quiet mode | |
| Z tilt | TPU speed | |
| Faster print start | Firmware retraction | |
| Faster probing moves | Skew correction | |
| Preheat early | Timelapse | |
| Heat soak | Chamber pre-heat | |

### Settings

<img src="docs/images/v1/18_settings.png" width="49%"> <img src="docs/images/v1/19_display_sound.png" width="49%">

Network (Wi-Fi, network test, Remote & phone with the access code), Display & sound (brightness, theme colour,
screen sleep, sleep screen, screen lock, night mode, touch check, printer sounds), Language (12), Printer (name,
nozzle, time zone), Print options, Updates, Backups (on the printer and on a USB stick) and System (status, live
stats, logs, restart, power, reset).

<details>
<summary><b>More screens</b></summary>
<br>

<img src="docs/images/v1/04_materials.png" width="49%"> <img src="docs/images/v1/05_history.png" width="49%">
<img src="docs/images/v1/08_temperature.png" width="49%"> <img src="docs/images/v1/20_theme_colour.png" width="49%">
<img src="docs/images/v1/24_backups.png" width="49%"> <img src="docs/images/v1/27_languages.png" width="49%">
</details>

---

## Install

You need a QIDI Q2 on a firmware from the [compatibility](#compatibility) table, a Windows 10 or 11 PC on the same
network, and the printer idle with the screen set to never sleep. Download **WarRig_V1.3.21.zip** from the
[Releases](https://github.com/RuntimeRangerVS/WarRig-Firmware-QidiQ2-/releases) page and unzip it.

1. Open **WarRig Control** (`WarRigControl.exe`).
2. Enter the printer's IP address (the printer shows it under Settings > Network). Keep the factory login unless
   you changed the printer's SSH password. The password is saved encrypted for your Windows account – still,
   **keep `WarRig_Printer.ini` private.**
3. Click **Package** (top right), then **Install or update**. If the printer has another screen program (KlipperScreen, HelixScreen ...), it asks
   first. It backs up the printer (a few minutes), then builds WarRig on the printer (about 15 minutes the first
   time).
4. Try the new screen for 3 minutes, or switch over straight away. You choose whether to add the Klipper fixes.
   If the printer screen offers a print macros update, tap it.
5. Press **Full test** (Printers) in WarRig Control and watch your first print.

**Update** on the printer screen when the update card shows (or Settings > Updates > Check now), or with
WarRig Control (tick the printers on *Printers* and press *Update*, three are done at a time) – your settings and calibration are kept.
**Remove** with *Package > Remove the Firmware Mod*: the stock screen and stock print macros come back, prints and calibration are not touched.

<p align="center"><img src="docs/images/pctool.png" alt="WarRig Control" width="80%"></p>

<details>
<summary><b>WarRig Control pages</b></summary>
<br>

| Page | What it does |
|---|---|
| **Printers** | The list of printers, and the picked printer: install or update, back up, full test, report, remote access and phone alerts, and the job that is running. |
| **Backups** | Full printer backup (a few minutes), quick backup, backup of every ready printer. Saved in `C:\WarRig Backups`. |
| **Reports** | Report, full test, printer logs, and every saved file. |
| **Help** | What a printer message means and what to do; tools (screen PIN, printer password, clean-up); install guide. |
| **Package** (top right) | New builds from GitHub or a zip; first install, 3-minute try, remove. |

Everything that changes the printer asks first and only runs while the printer is idle.
</details>

---

## Compatibility

| Stock firmware | Status |
|---|---|
| 01.01.03.04, 01.01.03.02 | tested on a printer |
| 01.01.03.01, 01.01.02.01 – 01.01.02.04 | checked against its configuration |
| newer than 01.01.03.04 | the installer stops and changes nothing |

The installer reads the firmware version first and fits the print macros to that firmware's box commands.

---

## Pros and cons

<details>
<summary><b>Pros</b></summary>
<br>

- A clearer touchscreen in 12 languages, with messages in a status bar instead of pop-ups.
- Shorter print starts – every change is a switch that is off by default.
- More calibration: bed screws by probe, skew, firmware retraction, tuning tower, motor tuning, mesh settings.
- Better box handling, drying and a quieter board fan with heat safety.
- A backup first, nothing flashed, one-step remove, updates from the touchscreen.
- Your calibration and macros are put back if a stock update replaces them (on tested firmware).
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
- **Small changes in Klipper's own files** for safe saving, if you choose them at install (originals kept and put
  back on remove).
- **One screen program at a time:** KlipperScreen, HelixScreen and similar are switched off while WarRig is the
  screen (you are asked first; *Remove* switches them back on).
- **Motor tuning (TMC)** changes the drivers used for homing – home once and watch after switching it on.
- **Small screen** (480 × 272), and translations may have rough spots.
- **QIDI Q2 only.**
</details>

---

## Safety

- Risky tools lock while printing, and temperatures follow the printer's own limits.
- Stop asks twice. The full factory reset needs the button held for 3 seconds and makes a config backup first.
- The nozzle is kept clear of the bed: X and Y are homed again at every print start, parking lowers the bed
  first, and only the paper tests bring the nozzle down.
- If the screen crashes three times in two minutes the stock screen takes over; a frozen screen restarts after 60 s.
- Print macros and Klipper changes are undone at once if Klipper does not come back ready.
- The board fan goes to full speed if Klipper shuts down or the printer gets hot.
- Moving filament by hand only works with the nozzle at 170 °C or more and never during a print.
- A file sliced for another nozzle size asks before it prints.

---

## The WarRig ecosystem

<p align="center"><img src="docs/images/ecosystem.png" alt="WarRig ecosystem" width="100%"></p>

The printer is the hub. Settings and next-print options are shared through Moonraker's own database with
[WarRig Companion](https://github.com/RuntimeRangerVS/WarRigCompanionApp) (Android),
the [OrcaSlicer plugin](https://github.com/RuntimeRangerVS/WarRig-Orcaslicer-Plugin) and WarRig Control.

---

## FAQ

<details><summary><b>How do I update WarRig?</b></summary>

When a new version is out, the printer screen shows a card – tap *Install now*. You can also check by hand in
Settings > Updates, or use *Install* in WarRig Control. The version before is kept, so *Roll back* puts it
back.
</details>

<details><summary><b>What does the backup keep, and where?</b></summary>

Everything needed to bring the printer back: the boot area, Klipper with the stock parts, Moonraker and its
database, all settings and calibration, the stock screen and services – not your print files. It is saved on your
PC in `C:\WarRig Backups`. If the printer ever stops starting, put the stock firmware back with QIDI's USB update,
then put the backup back.
</details>

<details><summary><b>Is anything flashed to the printer's boards?</b></summary>

No. WarRig is a program and a set of macros next to the stock firmware.
</details>

<details><summary><b>A tool says it needs the newest print macros.</b></summary>

Accept the update the screen offers, or use Settings > Updates > Re-install print macros.
</details>

<details><summary><b>What is the difference between the two resets?</b></summary>

**WarRig settings** switches WarRig back to stock behaviour and deletes nothing. **Full factory reset** works like
the stock reset (print files, timelapses, history and saved settings go) but keeps `printer.cfg` and WarRig.
</details>

<details><summary><b>Why is the board fan quieter now?</b></summary>

Only if you chose a level in Toolbox > Tweaks > Board fan. Stock keeps it at full speed. With a level, it still
runs at full speed whenever the printer prints, heats or gets warm.
</details>

<details><summary><b>The screen went back to the stock screen by itself.</b></summary>

That is the crash fallback. Run the full test in WarRig Control and make a report.
</details>

<details><summary><b>I use KlipperScreen (or HelixScreen). Can I keep it?</b></summary>

Only one screen program can run on the printer. WarRig Control asks before it installs anything; if you go ahead,
the other program is switched off while WarRig is the screen, and *Remove the Firmware Mod* switches it back on.
</details>

<details><summary><b>Does WarRig need the internet or an account?</b></summary>

No. Tailscale and ntfy are optional.
</details>

---

## Credits

[LVGL](https://lvgl.io) (MIT) for the screen, [Inter](https://rsms.me/inter/) (SIL OFL) for the type,
[Noto Sans](https://fonts.google.com/noto) (SIL OFL) for Russian, Chinese, Japanese and Korean,
[Klipper](https://www.klipper3d.org) and [Moonraker](https://github.com/Arksine/moonraker) already on the printer,
and optional [Tailscale](https://tailscale.com) and [ntfy](https://ntfy.sh). See the
[third-party notices](THIRD_PARTY_NOTICES.md).

WarRig is free. If it saves you time, you can [buy me a coffee](https://buymeacoffee.com/warrigdev) – optional, and
bug reports and ideas are just as welcome.

## License

Copyright (c) 2026 RuntimeRangerVS. Licensed under the [GNU General Public License, version 3](LICENSE)
(`GPL-3.0-only`). If you redistribute a WarRig binary, provide the corresponding source for that exact build,
including the scripts needed to build and install it.

## Disclaimer

WarRig is an independent, unofficial Firmware Mod. QIDI, Q2 and QIDI Studio are names of their owners, used only to
say which printer WarRig is for. WarRig is provided "as is", without warranty of any kind. You install and use it
entirely at your own risk; the developer is not responsible for any damage or loss from installing, using,
updating or removing it – including damage to the printer or box, failed prints, fire or heat damage, lost files,
downtime, or a voided or refused warranty. Keep the backup, run the full test, don't leave the printer
printing unattended until you trust it, and remove WarRig before asking QIDI for support.
