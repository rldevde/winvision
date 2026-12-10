<p align="center">
  <img src="assets/logo.png" alt="WinVision" width="420"/>
</p>

<h1 align="center">WinVision</h1>

<p align="center">
  <b>Linux game manager — Wine/Proton, native games and emulators in one UI.</b>
</p>

A Linux game manager — install and run Windows games through
Wine/Proton/umu-run, plus native Linux games and emulators, all from a
single UI. A curated catalog ships templates for Battle.net,
Epic Games Launcher, GOG Galaxy, Ubisoft Connect, EA app, PCSX2 and many more.

**Website & catalog:** https://visionwin.raidos.net

## Installation (Ubuntu/Debian)

### Via APT repository (recommended)

```bash
curl -fsSL https://visionwin.raidos.net/apt/KEY.gpg | sudo gpg --dearmor -o /usr/share/keyrings/visionwin.gpg
echo "deb [arch=amd64 signed-by=/usr/share/keyrings/visionwin.gpg] https://visionwin.raidos.net/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/visionwin.list
sudo apt update && sudo apt install visionwin-desktop
```

### Manual (.deb)

Grab the latest package from
[Releases](../../releases) and install it:

```bash
sudo dpkg -i visionwin-desktop_*_amd64.deb
```

## Features

- Catalog with install templates (Lutris-compatible) and recipe installers
- Local game library with covers, categories, search and playtime tracking
- Prefix management: run EXEs inside a prefix, regedit, open drive_c
- Runner management: GE-Proton/Wine downloads, emulator detection,
  one-click setup of all dependencies
- Processes tab: running Wine/Proton/emulator processes with CPU/RAM/VRAM,
  killable individually or per prefix
- Steam and Lutris import, per-game desktop/menu shortcuts
- German/English UI switch, tray icon, single-instance guard

## Changes

See [CHANGELOG.md](CHANGELOG.md) or the release notes of each version.

<p align="center">
  <img src="assets/icon.png" alt="" width="64"/>
</p>
