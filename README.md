# VisionWin

Ein Linux-Spiele-Manager — installiere und starte Windows-Spiele über
Wine/Proton/umu-run sowie native Linux-Spiele und Emulatoren, alles aus
einer Oberfläche. Kuratierter Katalog mit Vorlagen für u. a. Battle.net,
Epic Games Launcher, GOG Galaxy, Ubisoft Connect, EA app, PCSX2 und viele mehr.

**Website & Katalog:** https://visionwin.raidos.net

## Installation (Ubuntu/Debian)

### Über das APT-Repository (empfohlen)

```bash
curl -fsSL https://visionwin.raidos.net/apt/KEY.gpg | sudo gpg --dearmor -o /usr/share/keyrings/visionwin.gpg
echo "deb [signed-by=/usr/share/keyrings/visionwin.gpg] https://visionwin.raidos.net/apt stable main" \
  | sudo tee /etc/apt/sources.list.d/visionwin.list
sudo apt update && sudo apt install visionwin-desktop
```

### Manuell (.deb)

Das jeweils aktuelle Paket gibt es unter
[Releases](../../releases) — herunterladen und installieren:

```bash
sudo dpkg -i visionwin-desktop_*_amd64.deb
```

## Funktionen

- Katalog mit Installationsvorlagen (Lutris-kompatibel) und Rezept-Installern
- Lokale Spielebibliothek mit Covers, Kategorien, Suche und Spielzeit-Tracking
- Prefix-Verwaltung: EXE im Prefix starten, regedit, drive_c öffnen
- Runner-Verwaltung: GE-Proton/Wine-Downloads, Emulator-Erkennung,
  Ein-Klick-Einrichtung aller Abhängigkeiten
- Prozesse-Tab: laufende Wine-/Proton-/Emulator-Prozesse mit CPU/RAM/VRAM,
  einzeln oder pro Prefix beendbar
- Steam- und Lutris-Import, Desktop-/Menü-Shortcuts pro Spiel
- Deutsch/Englisch umschaltbar, Tray-Icon, Single-Instance

## Änderungen

Siehe [CHANGELOG.md](CHANGELOG.md) bzw. die Release-Notes der einzelnen Versionen.
