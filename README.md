<div align="center">

<img src="Captures/Studio_Kozak.png" width="500">

<h1>SK RUST</h1>

<em>The sound of something forgotten in a damp Eastern European cellar.</em>

<br><br>

<img src="Captures/SK_Rust_Overview.png" alt="SK Rust">

<br><br>

<strong><a href="https://github.com/studiokozak/SK-Rust/releases/latest">Download Latest Release</a></strong>

</div>

---

## Overview

Let's be honest. The world does not need another lo-fi plugin. There are already plenty, and many of them are excellent.
**SK Rust** is one more. It degrades, corrodes and dirties a clean signal until it sounds worn, dusty and vaguely remembered.
Try it anyway, if you feel like it. Maybe it'll find a place in your music. Maybe it won't, and you'll forget all about it ... it's a rusty old thing, and rusty old things are made to be left behind.

---

## What's new in version 2.1

* The **SAVE** button is replaced by a **☰** menu with **Overwrite**, **Save As...** and **Preset Manager**, so you can no longer overwrite a preset by accident

---

## What's new in version 2.0

* **A new interface**, with a resizable window
* **Presets.** A preset manager with folders, A/B comparison and 13 factory presets, plus **INIT**
* **Gain staging.** An **AUTO** button and a **TRIM** knob set the level going into SK Rust in one click
* **VU calibration.** You choose the level that reads 0 VU on the meters
* **A Linux version** (VST3 and LV2)
* A new instance now starts clean, with GRIT, WARP, DUST and VEIL at zero and COLOR in the middle. Turn the knobs up from there

Your songs made with version 1.0 open with all their settings.

---

## Features

* Lo-fi coloration engine in several stages
* Saturation and harmonic grit
* Tonal shaping voiced for degraded textures
* Fractal instability / wobble
* Noise, dust and hiss layer
* Combined atmosphere / veil processing
* Input/Output linked gain staging
* Input level matching in one click (AUTO and TRIM)
* Stereo VU metering with adjustable calibration
* Preset manager with 13 factory presets
* Resizable window, from 60 % to 200 %
* 2× oversampled processing
* VST3 (Windows, macOS and Linux)
* Audio Unit (macOS)
* LV2 (Linux)
* Intel & Apple Silicon support

---

## Installation

1. Download the archive for your system.

   | OS | Archive | Contains |
   |---|---|---|
   | macOS | `SK Rust-2.1.0-macOS.zip` | `SK Rust.vst3` and `SK Rust.component` (AU) |
   | Windows | `SK Rust-2.1.0-Windows.zip` | `SK Rust.vst3` |
   | Linux | `SK Rust-2.1.0-Linux.zip` | `SK Rust.vst3` and `SK Rust.lv2` |

2. Unzip the downloaded archive.
3. Copy the files into your system's plugin folder.

   | OS | Format | Folder |
   |---|---|---|
   | macOS | VST3 | `/Library/Audio/Plug-Ins/VST3/` |
   | macOS | AU | `/Library/Audio/Plug-Ins/Components/` |
   | Windows | VST3 | `C:\Program Files\Common Files\VST3\` |
   | Linux | VST3 | `~/.vst3/` |
   | Linux | LV2 | `~/.lv2/` |

4. Restart your DAW and rescan plugins if needed (often automatic).

If you are updating from an earlier version, replace the old files with the new ones in the same folder, so that your DAW does not find two copies.

---

### macOS Security

SK Rust is built as a Universal Binary and supports both Intel and Apple Silicon Macs. It is not signed with an Apple developer certificate, so depending on your macOS security settings, you may need to authorize the plugin manually the first time it is loaded, in **System Settings → Privacy & Security → Allow Anyway**.

If macOS blocks the plugin or your DAW doesn't see it, it's likely stuck in quarantine (macOS flags anything downloaded from the internet this way). To clear it, open Terminal and run the line for the format you installed.

```bash
xattr -cr "/Library/Audio/Plug-Ins/VST3/SK Rust.vst3"
xattr -cr "/Library/Audio/Plug-Ins/Components/SK Rust.component"
```

Then restart your DAW.

---

## Controls

All knobs work the same way.
* **Drag up or down** to turn a knob, and **hold Shift** for fine adjustment
* Use the **mouse wheel** over a knob to change it step by step
* **Double-click** a knob, or click it while holding **Cmd** (Mac) or **Ctrl** (Windows, Linux), to put it back to its default position

POWER and LINK are two old rotary switches. Click the switch, or its little lamp, to flip it.

---

### INPUT
Sets the level feeding the coloration stage, from −18 to +18 dB. Higher settings push the signal harder into the dirt.

---

### GRIT
Controls saturation and harmonic distortion. From a gentle warmth to a broken, overdriven crust.

---

### WARP
Introduces instability and movement. The wobble and drift of tired and imperfect hardware.

---

### DUST
Adds noise, hiss and dust. At zero, the noise floor is truly silent; turn it up to bury the signal in grain and debris.

---

### COLOR
Shapes the overall tone of the degraded signal. In the middle it stays neutral. Turn it down and the sound gets narrower and darker, like a small old speaker. Turn it up and it opens and gets brighter.

---

### VEIL
A combined atmosphere control that softens and hazes the signal. It's a veil of mist, shade and fade laid over the sound. Adds distance and murk without echo or slapback.

---

### OUTPUT
Adjusts the final output level, from −18 to +18 dB, and can be used to compensate for the gain changes introduced by the coloration stage.

---

### LINK
Links the INPUT and OUTPUT controls. When enabled, increasing the input level automatically applies an opposite compensation to the output level, making it easier to explore the coloration stage and compare different amounts of dirt without large changes in perceived loudness. Its amber lamp lights up when LINK is on.

---

### VU Meters
Provide visual feedback on the output level while driving the coloration stage. Their old bulbs glow a little brighter when you feed them a loud signal.

---

### POWER
Engages or bypasses the processing. When it is off, the lamps go dark and the needles fall to the left. The TRIM level stays active, so your gain staging does not change when you compare.

---

## Gain staging

SK Rust reacts to the level you feed it. A quiet track barely touches the dirt, and a loud one hits it hard. The right part of the bar at the top of the window helps you get a consistent level into the plugin.

**TRIM** is a small knob that sets the level going into SK Rust, before **INPUT**, from −24 to +24 dB. Drag it up or down, use the mouse wheel, or click it while holding Cmd or Ctrl to go back to 0 dB.

**AUTO** sets TRIM for you.
1. Play your track, from a typical passage rather than a quiet intro.
2. Click **AUTO**. The button fills up while SK Rust listens for about 6 seconds.
3. SK Rust sets **TRIM** so that your track reaches the **TARGET** level, and shows the result (for example "TRIM SET +6.5 dB").

**TARGET** is the level AUTO aims for, from −30 to −6 dBFS (−18 dBFS by default). Click **AUTO** again during the measurement to cancel it. If no sound comes in, SK Rust shows **NO SIGNAL** and leaves TRIM as it was. AUTO also works when POWER is off.

AUTO only moves **TRIM**. INPUT, OUTPUT and LINK stay where you left them.

**0 VU** sets the level that puts the needles on 0, from −24 to −6 dBFS (−18 dBFS by default). Modern, loud material will pin the needles to the right at −18. Lower the value (for example −10 dBFS) to bring them back into a useful range.

The 0 VU and TARGET fields work like the knobs. Drag them up or down, use the mouse wheel, **double-click** to type a value, or click them while holding Cmd or Ctrl to reset them. SK Rust remembers TRIM, 0 VU and TARGET in your project.

---

## Presets

<p align="center">
  <img src="Captures/SK_Rust_Presets.png" alt="Preset manager">
</p>

SK Rust 1.0 had no presets at all, on purpose. The plugin only has a handful of controls, and turning them while listening is still the best way to use it. But a few starting points save time, and it is handy to keep the settings you like. So here they are.

The **preset bar** at the top of the window gives quick access to your presets.
* **◀** and **▶** load the previous or next preset
* Click the **preset name** to open or close the preset manager. An asterisk (**\***) means you changed the settings since loading it.
* The **☰** button opens a small menu. **Overwrite** saves your changes into the current preset and names it, so you always know what you replace (it is greyed out for a factory preset). **Save As...** saves a new preset, and **Preset Manager** opens or closes the manager.
* **A** and **B** hold two sets of settings to compare two ideas, and **A>B** (or **B>A**) copies the current settings to the other side

The **preset manager** opens over the panel.
* **Factory** holds the factory presets, which cannot be changed, **Unsorted** the presets you saved outside of any folder, then come your own folders (**New**, **Rename**, **Delete**)
* **Double-click** a preset to load it (or select it and press Enter), and **drag** it onto a folder to move it
* **Save**, **Save As...**, **Rename** and **Delete** manage the selected preset (click Delete twice to confirm)
* **Show in Finder** (Show in Explorer on Windows, Show Folder on Linux) opens your preset folder
* **Esc** or **✕** closes the manager

Presets only hold the sound, that is GRIT, WARP, DUST, COLOR and VEIL. **TRIM**, **INPUT**, **OUTPUT**, **LINK** and **POWER** are not saved in presets, so your levels stay the same while you browse.

| Factory preset | What it does |
|---|---|
| **INIT** | The starting point, everything clean (COLOR in the middle) |
| **Light Patina** | Barely aged, a touch of everything. Nice on a bus |
| **Warm Valve Push** | Saturation only, with a little air on top |
| **Polaroid Keys** | Pianos and pads that float and drift |
| **Cellar Tape** | An old tape found in the cellar |
| **Dusty Vinyl** | Crackle and dust right up front |
| **Kitchen Radio** | A small, narrow, crunchy radio |
| **Rusted Drums** | Drums that spit and crunch |
| **Seasick Reel** | Heavy wow and flutter |
| **Fog Over the River** | Distant and drowned in mist |
| **Ghost Choir** | Detuned and ghostly, for pads and voices |
| **Bunker Tape** | Dark, worn and far away |
| **Iron Curtain** | Heavy and saturated |
| **Broken Cassette** | On the verge of breaking down |

The factory presets also appear in your DAW's own preset menu.

Each preset is a small file and each folder a real folder on your computer, easy to back up or share.

| OS | Preset folder |
|---|---|
| macOS | `~/Library/Audio/Presets/Studio Kozak/RUST` |
| Windows | `%APPDATA%\Studio Kozak\RUST\Presets` |
| Linux | `~/.config/Studio Kozak/RUST/Presets` |

In Reaper, your keys may go to Reaper instead of SK Rust when you type a value or a preset name. To fix this, click the **+** button at the top of the plugin window and choose **Send all keyboard input to plug-in**.

---

## Window size

Drag the lower right corner of the window to resize it, from 60 % to 200 %. SK Rust remembers the size in your project.

---

## Philosophy

Presets are there to get you started, not to do the work for you. Load one, then turn the controls, listen to what happens, and trust your ears.

---

## Typical Applications

SK Rust tends to shine on sustained, legato harmonic material with long held notes where its texture has room to breathe.

* Pads and synth drones
* Strings and bowed instruments
* Flutes and woodwinds
* Vocals and choirs
* Clean and acoustic guitars
* Reverb returns and tails

It is usually less at home on drums and percussion. Though nothing stops you from trying, and the results can be interesting (start with **Rusted Drums**).
On a full mix it is best avoided, unless that heavy and unmistakable lo-fi character is exactly what you are after.

---

## System Requirements

### Windows
* Windows 10 or later, 64 bit
* VST3 compatible host

### macOS
* macOS 11 Big Sur or later
* Intel or Apple Silicon
* Compatible VST3 or Audio Unit host

### Linux
* Linux 64 bit, built on Ubuntu 22.04, should work on 22.04 or later
* Compatible VST3 or LV2 host

---

## License

SK Rust is **free** for personal and commercial use. Please don't sell it, include it in another product or share the download elsewhere without asking first. The full terms are in `LICENSE.txt`, inside the download.

VST is a registered trademark of Steinberg Media Technologies GmbH.

---
I hope you enjoy SK Rust.

*Stéphan (Studio Kozak)*
