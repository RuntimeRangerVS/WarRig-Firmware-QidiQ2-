<p align="center">
  <img src="docs/images/hero.png" alt="WarRig Firmware Mod for the QIDI Q2" width="100%">
</p>

<p align="center">
  <img alt="Printer" src="https://img.shields.io/badge/printer-QIDI%20Q2-ff7a12">
  <img alt="Stock firmware" src="https://img.shields.io/badge/stock%20firmware-01.01.02.01%20to%2001.01.03.04-555">
  <img alt="Version" src="https://img.shields.io/badge/WarRig-V1.3.8-ff9a3c">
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

## What's new in V1.3

| | |
|---|---|
| **Filament box** | The box is found from several signs (box online, box count, slot sensors), so a box the app sees shows on the screen too. Spool changes and RFID tags in the box show straight away. |
| **Asks before changing the box** | The screen asks *Filament box found* or *No filament box found* before it switches the box setting on or off – nothing changes by itself. Print start only switches the box off when there is no box at all. |
| **External spool** | Shows the loaded filament, has *Edit* for type and colour, and *Retract*: it heats the nozzle and pulls the filament back out of the gears – slowly for TPU. |
| **Spool colours** | Colours change on the spools as soon as you switch filament, and black shows as black. |
| **Filament type** | The type is read correctly from numbered filament codes, so PLA no longer shows as TPU-GF. |
| **Live status** | Nozzle, bed and chamber temperatures and the rest of the live status update every second, and the screen does less work in the background. |
| **Print macros** | Fixes Klipper not starting (stuck at 95 % on boot). After an update the screen checks the print macros and puts good ones back if they are broken, and broken macros are never installed. |
| **Cool down on Home** | When the printer is idle, Home has Preheat and Cool down. Cool down switches the nozzle, bed and chamber heaters off in one tap. |
| **Saving logs screen** | Export logs shows its own screen: the steps, the progress, how much is on the USB stick, and a note to keep the stick in until it says Done. The file is checked after it is written. |
| **USB sticks** | Sticks are found more reliably, including ones with several partitions and exFAT or NTFS sticks. Files on the stick show in the file list, and backups and logs only go to a stick that is really there. |
| **Printers without a box** | Fixes QDE_004_029 ("Unable to recognize the loaded filament") on printers with no filament box. Print start switches the box setting off when no box is connected, and an external spool now shows as loaded on Home and the Filament page. |
| **Home picture** | The Home screen shows the picture from the sliced file, and the 3D view keeps the whole model on long prints. |
| **Updates** | The printer looks for a new WarRig every 15 minutes, and a card shows on the screen as soon as one is out (never during a print). |
| **Night mode** | A screen restart in the night, such as after an update, no longer turns the light off again. |

<p align="center"><img src="docs/images/v1/28_home_ready.png" width="49%"> <img src="docs/images/v1/29_saving_logs.png" width="49%"></p>

<details>
<summary><b>What was new in V1.2</b></summary>
<br>

| | |
|---|---|
| **4 new languages** | Russian, Chinese, Japanese and Korean, with their own fonts – 12 languages in all. |
| **Printer page** | Settings > Printer: rename the printer (the Companion app shows the name too), set the nozzle size and type, and pick your time zone. |
| **Nozzle check** | A file sliced for another nozzle size than the one set asks before it prints. |
| **Extruder by hand** | Motion > Extruder: extrude or retract 5 to 50 mm, normal or slow – only with a hot nozzle and not while printing. |
| **Sleep screen** | A clock when idle, the progress and time left while printing; dark or clock style, dimmed. |
| **Network test** | Wi-Fi signal, cable, router, internet, name lookup, GitHub and the clock in one test. |
| **USB stick** | Free space shown in Backups, and Format (FAT32, named WARRIG) – asks twice. |
| **Tidier pages** | Remote & phone has its own page, Updates shows one status line with *More* for roll back and remove, Print options has Stock / Quick / Fastest cards and *Custom* on its own page, Backups has the USB stick in its own card. Help notes that cluttered the pages are gone. |
| **Messages** | Long top-bar messages show a short version – tap it for the whole text. |
| **Other screen programs** | KlipperScreen, HelixScreen and similar: WarRig Control asks before it installs anything, and *Remove* switches them back on. |
| **Klipper fixes are a choice** | Safe saving, the light restart and the plate fix are offered at install – WarRig works either way. |
| **WarRig Control** | The printer password is saved encrypted for your Windows account, an install guide, and an error wiki that explains printer messages. |

<p align="center"><img src="docs/images/v1/17_print_options.png" width="49%"> <img src="docs/images/v1/23_updates.png" width="49%"></p>
<p align="center"><img src="docs/images/v1/25_network_test.png" width="49%"> <img src="docs/images/v1/26_sleep_screen.png" width="49%"></p>

</details>

<details>
<summary><b>What was new in V1.1</b></summary>
<br>

| | |
|---|---|
| **Updates from the touchscreen** | When a new WarRig is out, a card shows on the printer screen (never during a print). *Install now* opens an update page with the download, check, install and restart – settings and calibration stay, and the version before is kept for Roll back. |
| **Small, fast backups** | A backup now copies only what is needed to bring the printer back – a few hundred MB in a few minutes instead of a 30 GB copy. Saved in `C:\WarRig Backups`. |
| **Tidier option pages** | No dots or On/Off words – the switch or the choice shows the setting, and notes use two lines instead of being cut off. |
| **No cut-off text** | Every page checked in all 8 languages; messages in the top bar now use your screen language. |
| **Board fan** | Its own row in Tweaks; changing the level no longer restarts Klipper. |
| **Fixes** | Backup downloads that failed with "checksum differs", WarRig Control closing during a download, clearer times in Care > Health. |

<p align="center"><img src="docs/images/v1/21_update_available.png" width="49%"> <img src="docs/images/v1/22_updating.png" width="49%"></p>

</details>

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
network, and the printer idle with the screen set to never sleep. Download **WarRig_V1.3.8.zip** from the
[Releases](https://github.com/RuntimeRangerVS/WarRig-Firmware-QidiQ2-/releases) page and unzip it.

1. Open **WarRig Control** (`WarRigControl.exe`).
2. Enter the printer's IP address (the printer shows it under Settings > Network). Keep the factory login unless
   you changed the printer's SSH password. The password is saved encrypted for your Windows account – still,
   **keep `WarRig_Printer.ini` private.**
3. Click **Install & update**. If the printer has another screen program (KlipperScreen, HelixScreen ...), it asks
   first. It backs up the printer (a few minutes), then builds WarRig on the printer (about 15 minutes the first
   time).
4. Try the new screen for 3 minutes, or switch over straight away. You choose whether to add the Klipper fixes.
   If the printer screen offers a print macros update, tap it.
5. Run **Full test** in WarRig Control and watch your first print.

**Update** on the printer screen when the update card shows (or Settings > Updates > Check now), or with
*Install & update* in WarRig Control – your settings and calibration are kept. **Remove** with *Remove the Firmware
Mod*: the stock screen and stock print macros come back, prints and calibration are not touched.

<p align="center"><img src="docs/images/pctool.png" alt="WarRig Control" width="80%"></p>

<details>
<summary><b>WarRig Control pages</b></summary>
<br>

| Page | What it does |
|---|---|
| **Home** | Printer status, install and quick actions. |
| **Install & update** | Backup, upload, build, screen and print macros, each step shown as it runs; 3-minute try; remove. |
| **Backup & restore** | Printer backup (a few minutes) and restore. Saved in `C:\WarRig Backups`. |
| **Remote & alerts** | Tailscale on the printer and phone alerts. |
| **Tools** | Screen PIN, printer password, clean-up, full test, diagnostic log, install guide. |
| **Help & logs** | Full test, diagnostic log, logs folder, error wiki (what a printer message means and what to do). |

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
Settings > Updates, or use *Install & update* in WarRig Control. The version before is kept, so *Roll back* puts it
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

That is the crash fallback. Run the full test in WarRig Control and make a diagnostic log.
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
