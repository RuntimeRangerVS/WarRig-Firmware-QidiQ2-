> [!NOTE]
> **STILL IN TESTING - UPDATES ON COMPANION APP**

<p align="center">
  <img src="docs/images/hero.png" alt="WarRig Firmware Mod for the QIDI Q2" width="100%">
</p>

<p align="center">
  <img alt="Printer" src="https://img.shields.io/badge/printer-QIDI%20Q2-ff7a12">
  <img alt="Stock firmware" src="https://img.shields.io/badge/stock%20firmware-01.01.02.01%20to%2001.01.03.04-555">
  <img alt="Version" src="https://img.shields.io/badge/WarRig-V1.0-ff9a3c">
  <img alt="Print macros" src="https://img.shields.io/badge/print%20macros-V1-555">
  <img alt="Languages" src="https://img.shields.io/badge/languages-8-555">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0--only-555">
</p>

<p align="center">
  <a href="https://buymeacoffee.com/warrigdev"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-support%20WarRig-ffdd00?logo=buymeacoffee&logoColor=black"></a>
</p>

# WarRig Firmware Mod for the QIDI Q2

WarRig replaces the stock touchscreen program on a QIDI Q2 with its own, and adds print macros that make print
starts shorter, the filament box easier to live with and calibration far more complete. It runs on the printer
next to the stock Klipper and Moonraker. **Nothing is flashed.** WarRig is installed, tested and removed from a
Windows PC with **WarRig Control**, a full backup of the printer is made before the first install, and the stock
screen stays on the printer the whole time - one button puts it back.

Every WarRig change to how the printer prints is **off by default**: until you switch something on, prints run
like stock. Only a few safety and comfort switches that don't change a print start on. What you switch on is saved, and the same switches are shared with the WarRig Companion app.

**WarRig is an unofficial Firmware Mod. It is not made, endorsed or supported by QIDI.** Please read
[Pros and cons](#pros-and-cons) before you install it.

> [!WARNING]
> **Use at your own risk.** WarRig is provided as it is, with no warranty. The developer takes no responsibility
> for any damage to your printer, its parts, the filament box, your prints or anything else, for lost data, or
> for a void or refused warranty. See the [Disclaimer](#disclaimer).

---

## Contents

- [What's new](#whats-new)
- [Highlights](#highlights)
- [The screen](#the-screen)
- [Feature reference](#feature-reference)
  - [Print options](#print-options)
  - [Toolbox](#toolbox)
  - [Control and the air system](#control-and-the-air-system)
  - [Files, queue and history](#files-queue-and-history)
  - [Quick menu](#quick-menu)
  - [Filament and the box](#filament-and-the-box)
  - [Settings](#settings)
- [Print start and the print macros](#print-start-and-the-print-macros)
- [Pros and cons](#pros-and-cons)
- [Compatibility](#compatibility)
- [What you need](#what-you-need)
- [Install](#install)
- [Try, update, remove](#try-update-remove)
- [WarRig Control (the PC tool)](#warrig-control-the-pc-tool)
- [Full test](#full-test)
- [Remote access and phone alerts](#remote-access-and-phone-alerts)
- [The WarRig ecosystem](#the-warrig-ecosystem)
- [Safety](#safety)
- [Languages and looks](#languages-and-looks)
- [FAQ and troubleshooting](#faq-and-troubleshooting)
- [Credits](#credits)
- [Support WarRig](#support-warrig)
- [License](#license)
- [Disclaimer](#disclaimer)

---

## What's new

| | |
|---|---|
| **Three Looks** | Settings > Display & sound > Look: **Standard** (slate cards in your theme colour), or one of two wasteland Looks - **Rust Bucket** (rusty steel plates, rivets, hazard stripes) and **Interceptor** (black steel and chrome, highway yellow) with stencil titles and a gauge on Home. |
| **More room on every page** | The bottom tab bar is gone. Tap the WR logo and page name at the top left and a page menu slides in: Home, Print, Filament, Control, Toolbox, Settings. |
| **Machined icons, real spools** | Every icon is a machined metal chip in your theme colour, the box shows its spools in 3D, and the filament runs down the tube in its own colour while it loads. |
| **Box climate card** | Next to the box: humidity (blue / amber / red) and box temperature. Tap it for the drying time left, Dry and Materials. |
| **Part fan while purging** | The part fan runs at full while the nozzle purges - box flush, nozzle clean, external spool - so the purge drops off clean instead of hanging on the nozzle. |
| **Quicker print starts** | After the bed mesh the head waits at the front right with the bed 10 mm below the nozzle - no trip to the chute and much less bed travel to the first layer. The prime line is always one short line next to the print, which also takes what oozes while the nozzle heats. |
| **Speed-ups** | Print options > Speed-ups (off by default) now also shortens homing (a shorter pause and faster moves around it), speeds up the moves to the chute and lifts the nozzle less between probe touches. Homing speeds and the touches themselves stay as the printer makes them. |
| **Faster probing moves** | A new Print options switch: 250 mm/s between bed mesh points (stock 100), 300 mm/s for Z tilt (stock 150). Klipper restarts when you switch it, and the change is undone at once if Klipper doesn't come back. |
| **Clearer bed screws** | Each corner shows which way to turn its knob and how far (1/4, 1/2 turn ...) instead of clock times, with every corner listed in words. |
| **Clearer tuning tools** | Z offset buttons say closer or further, Pressure advance shows the value you saved, Extruder steps uses the same names as its buttons. |
| **USB stick page** | WarRig Control > USB stick: install, update or take off WarRig from a stick in three steps - it copies the package, checks it and puts the steps for that printer on the stick. |
| **Find my printer** | WarRig Control finds the printer on your network, so you don't have to look up its address. |
| **New defaults** | Power-loss resume, Wi-Fi always awake and Small system log are on by default - they don't change how a print runs. If you set one yourself before, your choice is kept. |
| **Tidier menus** | Every feature has one home: **Control** for live machine control, **Toolbox** for jobs you run, **Settings > System** for status, system tweaks and reset, **Print options** for how prints run. |
| **Air system** | Control > Air system: **Auto**, **Cooling** (polar cooler on - PLA, PETG), **Heating** (circulation on - ABS, ASA) and **Off**, with every fan's speed in rpm on one page. |
| **Self test** | Toolbox > Tools > Self test checks boards, box, homing, heaters, fans and sensors in about 4 minutes. The result can be saved to a USB stick. |
| **Factory reset, two levels** | Settings > System > Reset: **WarRig settings** (every switch back to its default, nothing deleted) or a **full factory reset** like the stock one. A config backup is made first. |
| **Job queue and history** | Queue files and start the next one with **Plate is clear**. History has totals and a filter. |
| **Calibration tools** | Bed screws measured with the nozzle, skew correction, firmware retraction, tuning tower, TMC autotune, input shaper results and safe settings saves. |

The full change list is in `README.txt` in the package.

---

## Highlights

- **A screen built for touch.** Every page uses the full screen - a page menu at the top left takes you to
  Home, Print, Filament, Control, Toolbox and Settings - with big tiles, side panels that open over the page
  you are on, and changes that show the moment you tap. Three Looks: Standard, Rust Bucket and Interceptor.
- **Shorter print starts, your way.** Per print or as a default: KAMP, Adaptive or full-bed mesh, reuse a mesh
  while nothing changed, skip the gantry levelling, keep the filament that is already in the head.
- **Real calibration tools.** Full calibration, Z tilt, bed mesh, Z offset with per-plate offsets, bed screws
  by probe, input shaper with its saved result, PID, pressure advance, flow, extruder steps, skew correction,
  firmware retraction, tuning tower and TMC autotune - in one Toolbox, plus a 4-minute self test.
- **An air system like the stock one.** Auto, Cooling, Heating and Off modes, every fan with its speed in rpm.
- **Print one file after another.** A job queue, and a print history with totals and a filter.
- **A filament box that behaves.** A drawn box with every slot, load / unload / eject, drying in the box or on
  the bed, spool turning while drying, auto refill, RFID, a guided external-spool load, and a choice after every
  print: leave the filament in the head or send it back to the tube.
- **See your print.** A 3D layer view of the file (sliced `.gcode.3mf` too), a 3D bed mesh you turn with a
  finger, live flow and pressure advance on the job card, full print details and history.
- **Safety first.** Risky tools lock while printing, temperatures follow the printer's own limits, Stop asks
  twice, and if the screen ever crashes the stock screen takes over by itself.
- **Easy to try, easy to undo.** A mandatory full backup before the first install, a 3-minute test run, a
  one-step remove, a two-level factory reset, and a keeper that puts your calibration and macros back if a
  stock update replaces them.
- **Remote access and phone alerts** with Tailscale and ntfy - optional, no vendor cloud, connected to your
  phone by scanning one QR code.

---

## The screen

<p align="center"><img src="docs/images/gallery.png" alt="Screens of the WarRig Firmware Mod" width="100%"></p>

<details>
<summary><b>Home</b> - the printer at a glance</summary>
<br>

Printing: file, layer, time left and finish time, a progress ring, live flow and pressure advance, nozzle /
bed / chamber / Z offset chips, Pause, Skip object and Fans. Tap the job card for the 3D layer view. Idle: the
last print with Reprint, the loaded filament and the same chips. The tab on the right edge opens the quick menu.

<img src="docs/images/screens/home.png" width="49%"> <img src="docs/images/screens/home_idle.png" width="49%">
</details>

<details>
<summary><b>Filament and box</b> - slots, loading, drying</summary>
<br>

Every slot with its colour and material, the one in the head ringed, the box's humidity and temperature, and
the external spool beside the box. Load, unload and eject per slot, drying in the box or on the heated bed, box
options, and a guided external-spool load: heat, push the filament in, feed until it comes out, confirm, flush.

<img src="docs/images/screens/filament.png" width="49%"> <img src="docs/images/screens/xl1_push.png" width="49%">
<img src="docs/images/screens/f_bed_dry.png" width="49%"> <img src="docs/images/screens/box_options.png" width="49%">
</details>

<details>
<summary><b>Files, Start print and the 3D layer view</b></summary>
<br>

The file list with thumbnails (or a 3D picture when the slicer made none), print details including sliced
`.gcode.3mf` files, and the Start print page: colour to slot, build plate, the switches for this print only, a
tuning tower and what happens to the filament afterwards. The 3D layer view shows the file layer by layer, by
colour, feature or speed.

<img src="docs/images/screens/files.png" width="49%"> <img src="docs/images/screens/details_3mf.png" width="49%">
<img src="docs/images/screens/n57_start_panel.png" width="49%"> <img src="docs/images/screens/g3d_preview.png" width="49%">
</details>

<details>
<summary><b>Toolbox</b> - tools, self test, levelling and tuning</summary>
<br>

<img src="docs/images/screens/n58_tools.png" width="49%"> <img src="docs/images/screens/n58_selftest_done.png" width="49%">

<img src="docs/images/screens/n57_levelling.png" width="49%"> <img src="docs/images/screens/n57_tuning.png" width="49%">
<img src="docs/images/screens/n57_screws_measure.png" width="49%"> <img src="docs/images/screens/n57_screws_result.png" width="49%">
<img src="docs/images/screens/n57_skew_filled.png" width="49%"> <img src="docs/images/screens/n57_retraction.png" width="49%">
<img src="docs/images/screens/n57_tower_sheet.png" width="49%"> <img src="docs/images/screens/n58_shaper.png" width="49%">
</details>

<details>
<summary><b>Queue and history</b></summary>
<br>

<img src="docs/images/screens/n58_queue.png" width="49%"> <img src="docs/images/screens/n58_done_queue.png" width="49%">
<img src="docs/images/screens/n58_history.png" width="49%"> <img src="docs/images/screens/files.png" width="49%">
</details>

<details>
<summary><b>Control, air system, temperatures and the bed mesh</b></summary>
<br>

The air system with its modes and fan speeds, temperatures with a live graph and material presets, a keypad that
knows the limits, speed, motion and the bed mesh flat or in 3D.

<img src="docs/images/screens/n58_air.png" width="49%"> <img src="docs/images/screens/temperature.png" width="49%">
<img src="docs/images/screens/bedmesh_3d_turned.png" width="49%"> <img src="docs/images/screens/quick_menu.png" width="49%">
</details>

<details>
<summary><b>Settings, print options and system</b></summary>
<br>

<img src="docs/images/screens/settings.png" width="49%"> <img src="docs/images/screens/n58_system_status.png" width="49%">
<img src="docs/images/screens/n57_po_start.png" width="49%"> <img src="docs/images/screens/n58_po_after.png" width="49%">
<img src="docs/images/screens/n58_system_tweaks.png" width="49%"> <img src="docs/images/screens/n58_system_reset.png" width="49%">
<img src="docs/images/screens/n58_reset_confirm.png" width="49%"> <img src="docs/images/screens/backups.png" width="49%">
</details>

---

## Feature reference

### Print options

Settings > Print options. Every switch that changes a print is **off** at first (prints then run like stock);
the runout sensor and power-loss resume start on. Your choices are saved on the printer and shared with the WarRig Companion app.

**Print start**

| Option | Default | What it does when on |
|---|---|---|
| Skip bed mesh | Off | Loads the saved mesh instead of probing every print. With no saved mesh yet, one full-bed mesh is probed once and saved. |
| Bed mesh | KAMP | KAMP (stock: the print area), Adaptive (Klipper's own, print area, lower and quicker moves) or Default (the whole bed). Tap to change. |
| Smart bed mesh | Off | Reuses the last mesh while nothing changed - same plate, bed within 5 °C, the print inside that mesh, at most 10 prints - otherwise probes. |
| Skip Z tilt | Off | No gantry levelling at print start. |
| Keep loaded | Off | If the right slot is already in the head, no unload / reload and flush - just a short prime. |
| Preheat early | Off | The Start print page heats the bed (and the nozzle to a probe-safe 150 °C) while you choose. |
| Speed-ups | Off | Safe speed-ups: shorter heat-wait, quicker purge and retract, shorter and faster moves before the first layer and after the print. |
| Chamber pre-heat | Off | Heats the chamber for prints with a bed of 90 °C and more when the slicer asks for none. |
| Skip nozzle wipe | Off | No nozzle wipe when nothing was loaded or flushed for this print and the nozzle was not hot. |

**Printing & after**

| Option | Default | What it does when on |
|---|---|---|
| Keep in head | Off | After a print the filament stays in the head (off: back to the tube, like stock). Can also be picked per print. |
| Quiet mode | Off | 70 % speed, lower acceleration, softer corners. |
| Runout sensor | **On** | The printer's own toolhead sensor pauses the print when filament runs out. |
| Power-loss resume | **On** | Saves the print position every 10 s; after a power cut the screen offers to resume. |
| Firmware retraction | Off | Tells the slicer to retract with G10/G11, so retraction can be tuned on the screen and live. |
| Skew correction | Off | Loads the measured skew at every print start (measure it first in Toolbox > Tuning). |
| Light off after print | Off | Turns the chamber light off when a print ends (moved here from Display & sound). |
| Timelapse | Off | Switches the printer's own timelapse on, so every print is filmed. |

The system switches that used to be a third tab here are now in [Settings > System > Tweaks](#settings).

### Toolbox

Settings > Toolbox. Tools that could harm a running print are dimmed while printing; tapping one says why.

| Tab | Tools |
|---|---|
| **Tools** | Clean nozzle, cut filament, park head and **Self test** - each with a step-by-step progress view. |
| **Levelling** | **Full calibration** (pick Z tilt, bed mesh and/or resonance), Z tilt, bed mesh, Z offset with paper test and per-plate offsets, **Bed screws** (Measure or Paper). |
| **Tuning** | Input shaper (shows the saved result first), PID nozzle, PID bed, pressure advance (live), flow rate (live), extruder steps, **skew correction**, **retraction** (live), **tuning tower**. |
| **Care** | Maintenance reminders on the factory schedule, with your own intervals. |

<details>
<summary><b>Bed screws - Measure</b></summary>
<br>

The bed heats to 60 °C and goes to the bottom, filament in the nozzle is parked and the tip cleaned, the gantry
is levelled, then the nozzle touches the four corners (about 6 minutes). Each corner shows **OK**, **base** or a
direction and an amount: `0:15` is a quarter turn, `1:00` a full turn. Front left is the base and is never
turned. Loosen the 7 mm lock nut under the knob first and tighten it after. **Measure again** only homes Z and
probes. The bed stays warm while you turn the knobs and goes off when you tap Done.
</details>

<details>
<summary><b>Skew correction</b></summary>
<br>

Print `WarRig_skew_square.stl` (in the package) at 0.2 mm layers. Corner A is front left (the round post),
B back left, C back right, D front right. Measure the outside corners with calipers: A to C and B to D (the two
diagonals) and A to D (the front side), type them in and Save. The screen shows how far out of square the
printer is; anything over 1° is refused as a likely typing mistake. The correction is loaded at the end of every
print start - just before the first layer - and cleared when the print ends.
</details>

<details>
<summary><b>Tuning tower</b></summary>
<br>

On the Start print page, tap Tuning tower and choose what changes with the height - pressure advance, nozzle
temperature, retraction length (needs firmware retraction) or speed - with a start value, an end value and the
change per millimetre. The screen tells you how tall the tower must be. It is for that print only and ends with
it; pressure advance and retraction go back to what they were. Afterwards, Toolbox > Tuning > Tuning tower takes
the height of the best band and works out the value, and can save pressure advance or retraction straight away.
</details>

<details>
<summary><b>Self test</b></summary>
<br>

About 4 minutes, with the plate clear and the printer idle. Each step is judged by what the printer reports:
the boards and box answer, X, Y and Z home, the nozzle, bed and chamber heaters each warm up a few degrees and go
off again, the part and side fans reach their speed at 60 %, the hotend and exhaust fans (which Klipper runs on
its own) show a speed, the filament sensors answer and the network has an address. Nothing is saved or changed.
Stop test switches every heater and fan off. The result can be saved to a USB stick as a text file.
</details>

### Control and the air system

The gauge tab: **Air system**, Speed, Motion, Nozzle, Bed, Chamber and Lights.

| Air mode | What it does |
|---|---|
| Auto | WarRig changes nothing - the print and the printer decide, like stock. |
| Cooling | Polar cooler on, circulation fan off, chamber heater off. For PLA and PETG. |
| Heating | Circulation fan on, polar cooler off. Keeps the chamber warm for ABS and ASA. |
| Off | Polar cooler, circulation fan and chamber heater off. |

Below the modes: the part, side and circulation fans with sliders, the exhaust (Klipper runs it), the speed of
every fan that has a sensor, the polar cooler switch and the chamber heater.

### Files, queue and history

- **Job queue** - the queue button next to Print adds the file. Files > Queue orders and removes files. When a
  print finishes, **Plate is clear** on the done card opens Start print for the next file, or starts it at once
  when *Start the next one at once* is on. Up to 20 files.
- **History** - prints, total print time, filament used and the share finished, with a filter for Done,
  Stopped and Error. Print again from any finished file that is still on the printer.

### Quick menu

The tab on the right edge of every page: lights, part fan, side fan, chamber vent, print speed (Quiet, Normal,
Fast, Max 150 %). While printing: flow - / + (live) and Z offset. When idle: home and motors off.

### Filament and the box

- Load, unload and eject per slot; the slot in the head is shown on the drawn box.
- **External spool**: guided load, and a single-colour print can use it while the box is switched off for that
  print only.
- **After a print**: leave the filament in the head, or back to the tube like stock - as a default or per print.
- **Drying**: in the box (spool turning only when every slot is unloaded, as the box requires) or loose spools
  on the heated bed, with time left shown.
- **Box options**: auto refill from a matching slot, read RFID tags, dry while printing, faster box feed.
- Without a box, unload cuts the filament and pulls it out without heating the nozzle.

### Settings

- **Wi-Fi & LAN** - networks, password keyboard, LAN details; remote access and phone alerts.
- **Display & sound** - brightness, screen sleep, beeper, night mode, screen lock PIN, touch check, Look
  (Standard, Rust Bucket, Interceptor) and theme colour with a colour wheel.
- **Language** - eight languages.
- **Print options** and **Toolbox** - see above.
- **System** - three tabs:
  - **Status** - Klipper, Moonraker, box, print macros, network, CPU, memory, storage; restart, logs to a USB
    stick, updates, power.
  - **Tweaks** - small changes to the printer's own system, each undone by switching it off, only while idle:

    | Tweak | Default | What it does when on |
    |---|---|---|
    | Small system log | **On** | Caps the system log at 50 MB (stock 500 MB). |
    | Wi-Fi always awake | **On** | Wi-Fi power save off, now and at every start. |
    | Klipper first | Off | Klipper runs ahead of the other programs on the printer. |
    | TMC autotune | Off | Klipper's autotune for the X and Y motor drivers with the printer's own motor data. Restarts Klipper; undone at once if Klipper does not come back. |
    | Maker's remote tunnel off | Off | Stops the maker's own remote link (used by their phone app) and keeps it off, even after a stock update. The WarRig app, the slicer and Tailscale are not affected. |
    | Safe settings saves | Always on | Saved settings are written to a new file and swapped in, so a power cut can't leave them empty. After a calibration saves, Klipper restarts lightly instead of resetting the boards; if a board does need the reset, the screen does it on its own. |

  - **Reset** - **WarRig settings**: every WarRig switch back to stock and the screen settings to default;
    nothing is deleted, and language, touch calibration and the screen lock stay. **Full factory reset**: like
    the stock reset - print files (the sample models come back), timelapses, print history and Moonraker's
    database go, the saved settings go back to factory (set the Z offset again). `printer.cfg` and WarRig stay.
    Only while idle with the filament unloaded, after a config backup, and you hold the button for 3 seconds.
- **Backups** - configuration backups after every change (last 10 kept), copy to a USB stick, restore.
- **Updates** - install a WarRig update from a USB stick, re-install the print macros, back to the stock screen.

---

## Print start and the print macros

WarRig's print macros ("V1") are installed with it and replace parts of the stock print start. With every
switch at its default the printer prints exactly like the stock macros. What WarRig changes:

- **Fewer homings.** X and Y are homed once; after the nozzle is cleaned only Z is homed again, and the bed
  mesh does not home again when nothing moved.
- **Heat close to the bed.** After the bed mesh the nozzle heats at the front right with the bed 10 mm below it,
  so there is little bed travel to the first layer.
- **Prime line next to the print**, always, instead of two long lines at the front of the bed - it also takes
  what oozed while the nozzle heated.
- **Probing with a cool nozzle** - no dots of filament across the bed.
- **The head always ends at the chute** after a print and on cancel.
- **Plate temperatures** follow the build plate picked on the screen; per-plate Z offsets are added.
- **Klipper tools:** bed screws measured with the nozzle, skew correction, firmware retraction and the
  tuning tower, using Klipper's own tools that the printer already has.
- At every start the printer reports what it decided (mesh, gantry, reload, after-print), and the screen warns
  if that differs from what the Start print page asked for.

On install the macros are adapted to the firmware's own box commands and flush routine and checked by Klipper.
If Klipper does not accept them, the change is undone and the previous macros stay.

---

## Pros and cons

Be honest with yourself about these before installing. WarRig is a hobby project for one printer model.

### Pros

| | |
|---|---|
| **Faster, clearer screen** | Built around touch, with side panels, instant feedback, 8 languages and theme colours. |
| **Shorter print starts** | Fewer homings, quicker homing and probing, heating close to the bed, a mesh you can skip or reuse, gantry levelling optional, no reload when the right filament is in. |
| **Calibration that goes further** | Bed screws by probe, skew correction, firmware retraction, tuning tower and TMC autotune next to the usual tools. |
| **Better box handling** | Leave in head after a print, guided external spool, drying with spool turning, auto refill, RFID, eject, a no-heat unload without a box. |
| **More to see** | 3D layer view, 3D bed mesh, live flow and pressure advance, history, details for `.gcode.3mf` files. |
| **Stock until you say so** | Every change is a switch, off by default, saved once you set it. |
| **Safety built in** | Tools lock while printing, heater limits come from the printer, Stop asks twice, crash fallback to the stock screen, freeze watchdog, power-loss resume. |
| **Low risk to try** | A full backup first, a 3-minute test, one-step remove, nothing flashed, the stock screen stays on the printer. |
| **Survives stock updates** | The keeper puts calibration and macros back by itself if a stock update replaces them (on tested firmware). |
| **Works across firmware** | One install adapts itself to the box commands of 01.01.02.x and 01.01.03.x. |
| **Remote and alerts without a vendor cloud** | Tailscale for private remote access, ntfy for phone alerts, both optional. |
| **Self-checking** | A self test on the screen, a full test and diagnostic logs from WarRig Control. |
| **Easy to start over** | A two-level factory reset: WarRig settings only, or a full stock-like reset that keeps your calibration. |

### Cons

| | |
|---|---|
| **Unofficial** | Not made or supported by QIDI. It may affect your warranty and support - check with QIDI if that matters to you, and remove WarRig before asking QIDI for help. |
| **Stock updates are held back** | The stock updater lives in the stock screen, so it does not run while WarRig is the screen. To take a stock update: remove WarRig, update, install WarRig again. |
| **Some stock features are not on the WarRig screen** | The QIDI cloud and app login, the camera view, camera print-failure detection (switched off), build plate detection, the stock network speed test, exporting photos and G-code to USB, and online stock updates. Use the WarRig Companion app or the web interface for the camera. |
| **Needs a Windows PC to install** | WarRig Control runs on Windows 10 and 11 and uses SSH. You need the printer's login password once. A USB installer can be made for other printers. |
| **First install takes a while** | A full backup first (20-45 minutes for files and a full image), then WarRig is compiled on the printer: 10-20 minutes the first time, a minute or two for updates. |
| **Two small changes in Klipper's own files** | Safe settings saves and the light restart after a calibration change two Klipper files on the printer (originals kept, put back when WarRig is removed). If Klipper is updated another way, they are applied again at the next start. |
| **TMC autotune changes the drivers used for homing** | X and Y home without end switches. The StallGuard value is kept at stock, but after switching it on, home once and watch; switch it off if the head stops early or knocks. |
| **Bed screw direction** | The turn directions follow Klipper's setting for M4 knobs that tighten clockwise. If a corner gets worse after turning, turn it the other way. |
| **Small screen, dense pages** | 480 x 272 pixels: some pages hold a lot. Translations may have rough spots. |
| **One printer model** | Built for the QIDI Q2 only. |

---

## Compatibility

| Stock firmware | Box commands | Status |
|---|---|---|
| 01.01.03.04 | 01.01.03 | tested on a printer |
| 01.01.03.02 | 01.01.03 | tested on a printer |
| 01.01.03.01 | 01.01.03 | checked against its configuration |
| 01.01.02.01 - 01.01.02.04 | 01.01.02 (`MULTI_COLOR_LOAD`) | checked against its configuration |
| newer than 01.01.03.04 | - | the installer stops and changes nothing |

The installer reads the firmware version on the printer before it changes anything. The print macros are
adapted to the box commands and flush routine of the firmware they are installed on.

---

## What you need

- A QIDI Q2 on stock firmware from the table above, on your network.
- A Windows 10 or 11 PC on the same network (.NET Framework 4 and OpenSSH, both built into Windows).
- The printer's SSH password (user `mks`). You type it into WarRig Control on your own PC.
- Time for the first install, with the printer idle: the full backup and then the build on the printer.

---

## Install

The WarRig package is shared with testers for now. Public downloads will be on this repository's
**Releases** page.

1. Unzip the package, for example to `Documents\WarRig`.
2. Double-click **`BUILD_WARRIG_CONTROL.cmd`**. It builds `WarRigControl.exe` with the C# compiler that comes
   with Windows - nothing is downloaded - and starts it. If Windows SmartScreen asks, choose *More info* >
   *Run anyway*.
3. In WarRig Control, open **Printer settings**, enter the printer's IP address and password, and save. They are
   kept in `WarRig_Printer.ini` next to the program. **Keep that file private.**
4. On **Home**, check that it finds the printer and shows the stock firmware version.
5. Press **Install** on Home and follow the steps:

   | Step | What happens |
   |---|---|
   | Full backup | Required before the first install. *Files and full image* (20-45 minutes) is your way back to exactly what the printer has now. Saved in `Printer backups` next to WarRig Control. Cancel installs nothing. |
   | Printer found | It reaches the printer and sets up password-free SSH for this PC, once. |
   | Firmware | It checks the stock firmware version. |
   | Printer idle | Nothing may be printing. |
   | Building | The source is uploaded and compiled on the printer, with time left shown. The stock screen keeps running. |
   | Switch over | Switch now, try it for 3 minutes first, or not now. |

6. On the printer, run the touch check if it asks, and accept the **print macros** update it offers.

<p align="center"><img src="docs/images/pctool.png" alt="WarRig Control" width="85%"></p>

---

## Try, update, remove

- **Try it for 3 minutes.** The stock screen stops, WarRig runs for three minutes, then the stock screen comes
  back by itself - even if the PC disconnects.
- **Update.** Install the new build the same way; only what changed is compiled and the screen restarts.
- **Remove.** *Install & update > Remove the Firmware Mod...* (or on the printer: Settings > Updates > Back to
  stock screen). The stock screen, stock print macros, services, start-up settings and system tweaks go back to
  how they were and the keeper is removed. Your calibration and prints are kept.

---

## WarRig Control (the PC tool)

| Page | What it does |
|---|---|
| **Home** | Printer status (online / printing, stock firmware, WarRig build, last full backup), the install button and quick actions: back up, full test, diagnostic log, phone alerts QR code. Recent activity. |
| **Install & update** | Guided install and update, try for 3 minutes, make WarRig the printer screen, make a USB installer, remove the Firmware Mod. |
| **Backup & restore** | Full printer backup (files, or files and a full image), a quick backup of the most important files, and restore. |
| **Remote & alerts** | Tailscale on the printer and phone alerts with a private topic and QR code. |
| **Tools** | Box load timing and feed trace, faster box feed, clear the screen PIN, USB installer, unneeded services, clean-up of old files, change the printer password. |
| **Help & logs** | Full test, diagnostic log, the logs folder. |

Everything that changes the printer asks first and only runs while the printer is idle. Each job shows its time
left and saves a log in the `Results` folder.

---

## Full test

The full test checks this PC (package, network, SSH login, internet), then the printer, and changes nothing:

- **Program self check** - fonts, icons, all 8 languages, the settings file, QR codes, the print-file folder,
  free space, and what the screen reads from Moonraker and Klipper (sensors, print macros, heater limits).
- **Services** - Klipper, Moonraker, the WarRig screen, the keeper, the freeze watchdog, recorded crashes.
- **Print macros and box** - the macros and their revision, the box and its commands for this firmware.
- **System** - disk, memory, CPU temperature, clock, network, the last Klipper shutdown.
- **Remote and alerts** - shared info, Tailscale and phone alerts.

Example of the result lines:

```
[WarRig] PASS Screen                Firmware Mod running
[WarRig] PASS Fonts                 all 4 styles load and draw
[WarRig] PASS Print macros          V1 installed and loaded
[WarRig] PASS Box                   1 box(es), box commands 01.01.03+
[WarRig] PASS Heater limits         nozzle 350, bed 120, chamber 40-65 C (from the printer's settings)
...
[WarRig] WRTEST SUMMARY 41 passed, 0 warnings, 0 failed
```

Warnings say what to do next. If something fails, make a diagnostic log and keep both logs.

---

## Remote access and phone alerts

<img src="docs/images/screens/al1_companion.png" width="49%"> <img src="docs/images/screens/al2_ntfy.png" width="49%">

- **Tailscale (optional).** WarRig Control installs Tailscale's own build on the printer and opens the sign-in
  page in your browser. The printer then appears on your private Tailscale network, reachable from your PC and
  phone anywhere. It runs in user-space mode, so the printer's own network, DNS and firewall are not changed.
- **Phone alerts (ntfy, optional).** A random private topic is made on the screen (Settings > Wi-Fi > Remote
  access & phone alerts) or in WarRig Control. Scan the **WarRig Companion** code to connect the app and its
  alerts in one go, or the **ntfy** code with the ntfy app. Keep the topic private: anyone who has it can read
  the alerts.

---

## The WarRig ecosystem

<p align="center"><img src="docs/images/ecosystem.png" alt="WarRig ecosystem" width="100%"></p>

The printer is the hub. Through **WarRig Link** - records in Moonraker's own database, no extra service - the
screen shares its build, firmware, limits, the box, recent events and its settings, and takes over settings and
next-print options written by the other programs:

- **WarRig Companion** - the Android app: watch and control the printer, camera, alerts, settings.
  ([RuntimeRangerVS/WarRigCompanionApp](https://github.com/RuntimeRangerVS/WarRigCompanionApp))
- **OrcaSlicer plugin** - WarRig's print options inside OrcaSlicer, in development.
- **WarRig Control** - install, update, back up, remove, full test, logs, remote setup.

Next-print options are used once, never while a print is running, and the screen answers each request with
applied or refused and why.

---

## Safety

- **Locks while printing:** cleaning, cutting, parking, calibration, levelling, most tuning, moves, homing,
  load / unload, box options, drying, updates and presets are locked. Single temperatures, fans, speed,
  Z offset, pressure advance, flow, retraction and lights stay available.
- **Temperature limits from the printer:** nozzle up to 350 °C, bed 120 °C, chamber 65 °C (lower if the
  printer's own limits are lower); the chamber is off or 40-65 °C; box drying 45-65 °C. The same limits hold
  for settings from the app.
- **Stop asks twice;** an emergency stop is always there. The full factory reset needs the button held for 3
  seconds, only runs while idle with the filament unloaded, and saves a config backup first.
- **The self test stays gentle:** the heaters only warm up a few degrees and switch off again.
- **The nozzle is kept clear of the bed:** parking lowers the bed before the head moves, probing uses the
  printer's own probe routine, and only the paper tests bring the nozzle down to the bed - slowly, when you ask.
- **Crash fallback:** three crashes in two minutes and the stock screen takes over until the next restart, with
  the crash saved in the logs. A frozen screen is restarted after 60 seconds.
- **Klipper changes are checked:** new print macros and TMC autotune are undone at once if Klipper does not
  come back ready.
- **Settings survive power cuts:** saved settings are written to a new file and swapped in, never written over
  in place.
- **Nothing is deleted:** the stock screen and its files stay on the printer; changed files are backed up.

---

## Languages and looks

English, Deutsch, Français, Español, Italiano, Português, Nederlands and Polski - every page, panel and message.
Three Looks, theme colours with a colour wheel, brightness, screen sleep, night mode and beeper.

<p align="center"><img src="docs/images/looks.png" alt="The three Looks: Standard, Rust Bucket and Interceptor" width="100%"></p>

**Standard** keeps the slate cards in the theme colour you pick. **Rust Bucket** and **Interceptor** are the two
wasteland Looks: steel plates, rivets, cut corners, hazard stripes under the top bar and on STOP, stencil-style
titles, condensed numbers and a gauge with a needle for the print progress. Picking a Look sets its colour; the
theme colour can still be changed after. Every page and panel works the same in all three.

<details>
<summary><b>Every page in every Look</b></summary>
<br>

<p align="center"><img src="docs/images/looks_pages.png" alt="Home, page menu, Control and Settings in each Look" width="100%"></p>

<img src="docs/images/screens/look_rust_home.png" width="49%"> <img src="docs/images/screens/look_rust_filament.png" width="49%">
<img src="docs/images/screens/look_interceptor_home.png" width="49%"> <img src="docs/images/screens/look_interceptor_filament.png" width="49%">

</details>

<img src="docs/images/screens/theme_panel.png" width="49%"> <img src="docs/images/screens/nav_menu.png" width="49%">

---

## FAQ and troubleshooting

<details><summary><b>Is anything flashed to the printer's boards?</b></summary>

No. WarRig is a program and a set of macros next to the stock firmware. The boards, Klipper and Moonraker are
the stock ones.
</details>

<details><summary><b>How do I install a stock firmware update?</b></summary>

Remove WarRig, install the stock update the normal way, then install WarRig again. If an update replaces
`printer.cfg` while WarRig is installed, the keeper puts your calibration and the macros back at the next start
- on tested firmware only.
</details>

<details><summary><b>The new tools say they need the newest print macros.</b></summary>

Accept the print macros update the screen offers after installing, or use Settings > Updates > Re-install print
macros. The newest tools need the newest print macros.
</details>

<details><summary><b>A bed screw corner got worse after I turned it.</b></summary>

Turn that knob the other way and measure again. Make sure the lock nut is loose while turning and tight again
before measuring.
</details>

<details><summary><b>After switching on TMC autotune the head stops early when homing.</b></summary>

Switch it off in Settings > System > Tweaks. The X and Y drivers go back to the factory settings after a Klipper
restart.
</details>

<details><summary><b>What is the difference between the two resets?</b></summary>

**WarRig settings** only switches WarRig back to stock behaviour and resets the screen settings - nothing is
deleted. **Full factory reset** does what the stock reset does: it deletes print files, timelapses and the print
history and sets the saved settings back to factory, but keeps your calibration in `printer.cfg` and keeps
WarRig installed. To remove WarRig itself, use *Remove the Firmware Mod* in WarRig Control.
</details>

<details><summary><b>Where did the Cooling page and the system switches go?</b></summary>

Cooling is now **Control > Air system**. The system switches that were in Print options are in
**Settings > System > Tweaks**, and "Lights after print" is in **Print options > Printing & after**.
</details>

<details><summary><b>The screen went back to the stock screen by itself.</b></summary>

That is the crash fallback. Run the full test and make a diagnostic log. The crash is saved as
`warrig_crash.txt` in the printer's logs folder.
</details>

<details><summary><b>The box lost contact while loading.</b></summary>

After an emergency stop the box may not answer until the printer is switched off at the power switch, left for
10 seconds and switched on again. WarRig shows this advice when it happens.
</details>

<details><summary><b>Does WarRig need the internet or an account?</b></summary>

No. Everything at home goes through the printer. Tailscale and ntfy are optional and only used if you set them up.
</details>

---

## Credits

WarRig uses, and thanks:

- [LVGL](https://lvgl.io) - the graphics library of the screen (MIT), including its QR code generator.
- [Inter](https://rsms.me/inter/) - the typeface (SIL Open Font License), shipped in `fonts/`.
- [Klipper](https://www.klipper3d.org) and [Moonraker](https://github.com/Arksine/moonraker) - already on the
  printer; WarRig talks to them and adds print macros, it does not change or ship them. Bed screws, skew
  correction, firmware retraction, the tuning tower and TMC autotune use Klipper's own modules on the printer.
- [Tailscale](https://tailscale.com) - optional remote access, downloaded from Tailscale when you set it up.
- [ntfy](https://ntfy.sh) - optional phone alerts.

---

## Support WarRig

WarRig is free. If it saves you time on your Q2 and you'd like to help keep it going, you can buy me a coffee:

<p>
  <a href="https://buymeacoffee.com/warrigdev"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy%20me%20a%20coffee-warrigdev-ffdd00?logo=buymeacoffee&logoColor=black"></a>
</p>

Donations are optional and don't buy support or features - bug reports and ideas are just as welcome.

---

## License

Copyright (c) 2026 RuntimeRangerVS.

WarRig's original software, documentation and screenshots are licensed under the
[GNU General Public License, version 3](LICENSE) (`GPL-3.0-only`). The license allows use,
modification and redistribution, including commercial redistribution, under its terms.

If you redistribute a WarRig binary, provide the corresponding source for that exact
build, including the scripts needed to build and install it, as required by GPLv3.
See the [third-party notices](THIRD_PARTY_NOTICES.md) for upstream licenses and attribution.

---

## Disclaimer

WarRig is an independent, unofficial Firmware Mod. QIDI, Q2 and QIDI Studio are names of their owners and are
used here only to say which printer WarRig is for. WarRig is not made, endorsed or supported by QIDI.

**No responsibility for damage.** WarRig is provided "as is", without warranty of any kind, as the GPL-3.0
license says. You install and use it entirely at your own risk. The developer is not responsible for any damage
or loss of any kind that comes from installing, using, updating or removing WarRig - including damage to the
printer, its hotend, nozzle, bed, motors, electronics or filament box, failed or damaged prints, fire or heat
damage, lost settings or files, downtime, or a manufacturer warranty that is voided or refused.

Installing WarRig changes how your printer starts and prints. Before you install it: keep the full backup
WarRig Control makes, run the full test afterwards, never leave the printer printing unattended until you trust
it, and remove WarRig before asking QIDI for support. If you are not comfortable with that, do not install it.
