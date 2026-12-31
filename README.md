<picture><source srcset="img/logo-dark.svg" media="(prefers-color-scheme: dark)"><img width="420" src="img/logo.svg" alt="TapeTinOS"></picture>

**Free firmware for SNOWSKY ECHO**

A music player written from scratch, with its own kernel.
No ads, no account, no data collection, nothing to unlock.

<img width="480" src="img/player-3d.webp" alt="SNOWSKY ECHO with TapeTinOS">

**Not for Echo Mini or Echo Nano.**

[How to install](#how-to) · Install at your own risk, see the [Terms of Use](LICENSE.txt).

<a href="https://github.com/CurveAndContrast/TapeTinOS-Releases/releases/latest/download/ECHOV101.IMG"><picture><source srcset="img/download-dark.png" media="(prefers-color-scheme: dark)"><img height="47" src="img/download-light.png" alt="Download ECHOV101.IMG"></picture></a>

Version 0.1.0 · [all files](https://github.com/CurveAndContrast/TapeTinOS-Releases/releases)

TapeTinOS is free. If you like it, you can buy me a coffee: [Support me on Ko-fi](https://ko-fi.com/curveandcontrast).

## Features

### Hi-res sound, wired or Bluetooth

<img align="right" width="260" src="img/settings-audio.png" alt="Audio settings: equalizer, amp mode, ReplayGain, filter and gain">

- FLAC, WAV, ALAC, AAC, MP3 and Ogg Vorbis, up to 192 kHz
- Bluetooth
- Gapless playback (same sample rate)
- Gain: 1.41 V, 1.73 V or 2.0 V
- Amp mode: Class H or Class AB
- Digital filters: fast/slow minimum phase, fast/slow linear phase, NOS
- ReplayGain (track or album)

<br clear="both">

### Parametric EQ

<img align="right" width="260" src="img/eq-parametric.png" alt="Parametric EQ editor with filter points on a frequency response curve">

- Up to 16 points: bell, shelf, low/high cut, notch
- Edit the curve right on the player
- Imports Equalizer APO / AutoEQ `.txt` profiles from the `\EQ\` folder
- Also 4-band and 10-band EQ

<br clear="both">

### USB DAC

<img align="right" width="260" src="img/usb-dac.png" alt="USB DAC mode with stream info">

- Use the player as a USB sound card for your PC
- 24-bit, up to 192 kHz
- 12 visualizers, including spectrogram, spectrum and XY vectorscope
- EQ works in DAC mode too ([with limits](#known-limits))

<br clear="both">

### Made for big libraries

<img align="right" width="260" src="img/library.png" alt="Library main menu">

- Up to 65,000 tracks
- Playlists (`.m3u`, `.m3u8`)
- Album art
- All major scripts (Latin, Cyrillic, Arabic, Chinese, Japanese, …) and emoji

<br clear="both">

### Night filter

<img align="right" width="260" src="img/night-filter.gif" alt="Now playing screen in the blue Horizon theme, turning warm as the night filter fades in">

- Scheduled dimming and less blue light in the evening
- Also on board: sleep timer, power saver and flashlight

<br clear="both">

### Game Boy & Game Boy Color

<img align="right" width="260" src="img/game-boy.png" alt="Game Boy emulator on the player: the same falling-gems puzzle in Game Boy green on the left and in Game Boy Color on the right">

- Plays your own `.gb` and `.gbc` files (no games included)
- In-game saves
- Sound over the headphone jack; Bluetooth not yet supported
- **Hardware limit:** no pressing two buttons at once (except with Power). Great for RPGs and puzzle games, less so for fast games that need button combos

<br clear="both">

### Doom (work in progress)

<img align="right" width="260" src="img/doom-clip.gif" alt="Doom running on the SNOWSKY ECHO, filmed with a phone">

<br clear="both">

### Themes

- 9 themes, 12 fonts, two text sizes

<p align="center">
<img width="32%" src="img/theme-standard.png" alt="Now playing screen in the Standard theme">
<img width="32%" src="img/theme-retro.png" alt="Now playing screen in the Retro theme">
<img width="32%" src="img/theme-hifi-amber.png" alt="Now playing screen in the Hi-Fi Amber theme">
<br>
<img width="32%" src="img/theme-studio-minimal.png" alt="Now playing screen in the Studio Minimal theme">
<img width="32%" src="img/theme-pocket-lcd.png" alt="Now playing screen in the Pocket LCD theme">
<img width="32%" src="img/theme-synthwave.png" alt="Now playing screen in the Synthwave theme">
<br>
<img width="32%" src="img/theme-cover-glow.png" alt="Now playing screen in the Cover Glow theme">
<img width="32%" src="img/theme-electric.png" alt="Now playing screen in the Electric theme">
<img width="32%" src="img/theme-horizon.png" alt="Now playing screen in the Horizon theme">
</p>

## How to

### Install TapeTinOS

1. You may want to back up your files first.
2. Copy `ECHOV101.IMG` into the main folder of the player's internal storage.
3. Eject the player, unplug it and restart it. It installs by itself and then starts.

If the first install does not start, see [Troubleshooting](#troubleshooting).

### Update

Connect the player, choose File transfer and copy the new `ECHOV101.IMG` into the main folder of the internal storage.
Eject and unplug. It updates by itself and then starts again.

### Go back to the official FiiO firmware

Copy the official `ECHOVnnn.IMG` from FiiO (unzipped) into the main folder of the internal storage, eject, unplug and restart.
When the player asks, hold Play for 2 seconds. This takes a few minutes.

### Buttons

Left of the slash: press. Right of the slash: hold.

<img width="532" src="img/button-help.png" alt="Button help on the player. Hold, from left to right: Rewind, Fast forward, Play mode, Settings, Library">

### Add Game Boy games

Copy your `.gb` or `.gbc` files into `\ROMS\GB\` or `\ROMS\GBC\` on the internal storage. Then open Settings > Apps > GB.

### Add EQ profiles

Copy Equalizer APO / AutoEQ `.txt` profiles into `\EQ\` on the player or the microSD card. Then load them in the Parametric EQ.

## Troubleshooting

### The player does not install the file

The file must be named exactly `ECHOV101.IMG`, not `ECHOV101 (1).IMG`, and be in the main folder of the internal storage, not on the microSD card.

FiiO's own updater sometimes fails at the first install. If the FiiO firmware is still there, this helps:

1. Back up your files and take out the microSD card.
2. Format the internal storage in the FiiO settings. This erases it.
3. Copy `ECHOV101.IMG` before anything else, then unplug and restart.

### The player freezes or does not start

Briefly press the small Reset button above the headphone jack, then hold Power.

### Reset does not help

Use the [rescue tool](https://tapetin.com/rescue/) for Windows. It reinstalls the firmware over USB.

## Known limits

- HE-AAC files play with reduced treble
- ALAC at 24-bit / 192 kHz crackles
- 10-band / parametric EQ: up to 96 kHz
- Parametric EQ at 96 kHz: up to 10 filters
- EQ as USB DAC: up to 10 filters at 48 kHz, about 4 at 96 kHz, none at 192 kHz
- Not tested yet: 4.4 mm output, 22.05 / 24 kHz files
- Rescue tool: not tested on a bricked player

## Feedback & support

Questions, bugs or ideas: support@tapetin.com

TapeTinOS is free. If you like it, you can buy me a coffee: [Support me on Ko-fi](https://ko-fi.com/curveandcontrast).
It directly supports my work on things like this. :)

## Thanks

Published information from these projects helped. TapeTinOS contains none of their code.

- [ReChord](https://github.com/brnomt/ReChord): public research on the Echo Mini (same chip)
- [EchoPod](https://github.com/BasilSkyWalk/echopod): the Bluetooth module commands
- Rockbox (rkboottool) and rkdeveloptool: firmware file format and USB loader
- Robert Bristow-Johnson (Audio EQ Cookbook): EQ filter formulas

Licences of the parts made by others: [LICENSES.TXT](https://github.com/CurveAndContrast/TapeTinOS-Releases/releases/latest/download/LICENSES.TXT)

## Checksums (SHA-256)

```
ECHOV101.IMG        cb14501e574943bdd9f9c357d27cf2b1238538289c48f4fa7b7f65dcb384eb1f
tapetin-rescue.exe  aafc4ca8010404e449a046faebb7a0844b28a5500e7526285763efca4643bdf4
```

To check a file on Windows, open a terminal in its folder and type `certutil -hashfile ECHOV101.IMG SHA256`.

---

[Legal Notice](https://tapetin.com/legal-notice/) · [Privacy Policy](https://tapetin.com/privacy-policy/) · [Terms of Use](LICENSE.txt)

Independent project, not made, supported or approved by FiiO, SNOWSKY or Rockchip.
Installing firmware can cost you files, stop the player from working or affect your warranty.
Game Boy and Game Boy Color are trademarks of Nintendo. DOOM is a registered trademark of id Software LLC. Not affiliated with Nintendo or id Software.
