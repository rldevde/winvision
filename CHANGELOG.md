# Changelog

Alle nennenswerten Änderungen an VisionWin werden hier dokumentiert.
Format angelehnt an [Keep a Changelog](https://keepachangelog.com/de/1.1.0/).

## [0.5.26] - 2025-01-13

### Neu
- **Prozesse-Tab**: In-App-Taskmanager für Wine-/Proton-/Emulator-Prozesse.
  Listet alle laufenden Spielprozesse inkl. verwaister Reste nach Abstürzen,
  gruppiert nach WINEPREFIX, mit CPU-, RAM- und VRAM-Verbrauch (nvidia-smi).
- „Beenden" pro Prozess (SIGTERM mit SIGKILL-Eskalation), „Prefix beenden"
  (wineserver -k + Aufräumen) und „Alle beenden" für hängende Launcher.

## [0.5.25] - 2025-01-13

### Behoben
- PCSX2-Erkennung unter Ubuntu: Binary heißt dort `pcsx2-qt`.
- Runner „Native Linux" wird nicht mehr fälschlich als „fehlt" angezeigt.

## [0.5.24] - 2025-01-13

### Behoben
- `StartupWMClass` in der .desktop-Datei: GNOME zeigt jetzt das App-Icon
  in der Taskleiste.

## [0.5.23] - 2025-01-13

### Neu
- Neues VisionWin-Logo: App-Icon, Fenster-Icon, Homepage (Navbar, Hero, Favicon).
- Tray-Icon (StatusNotifier) mit „Öffnen"/„Beenden"-Menü.
- Single-Instance: zweiter App-Start fokussiert das vorhandene Fenster
  statt ein zweites zu öffnen.

## [0.5.22] - 2025-01-13

### Behoben
- Doppelstart-Schutz pro Spiel (Lock-Datei): verhindert zwei gleichzeitige
  Instanzen desselben Spiels aus GUI und Desktop-Icons — behebt
  „container locked"-Fehler bei Battle.net/World of Warcraft.

## [0.5.21] - 2025-01-13

### Neu
- Konto-Panel nach Login: Sync-Button und Liste eigener Einreichungen
  mit Status und Review-Notizen.

## [0.5.20] - 2025-01-13

### Neu
- Live-Serverstatus in der Navigation: Online/Offline-Anzeige mit
  Antwortzeit und Serverversion, aktualisiert alle 60 s.
- Server-URL im Header ist nicht mehr editierbar.

## [0.5.19] - 2025-01-13

### Behoben
- Desktop-Shortcuts nutzen jetzt Themed-Icons (`visionwin-<slug>` in
  `~/.local/share/icons`) statt absoluter Pfade — echte Cover-Bilder
  statt generischem Zahnrad unter GNOME.

## [0.5.18] - 2025-01-13

### Neu
- „Alle Runner einrichten": Ein-Klick-Installation aller Systempakete,
  Emulatoren, GE-Proton-Builds, umu-run und Lutris-Runtime (idempotent).

## [0.5.17] - 2025-01-13

### Behoben
- Rezept-Installer (`visionwin-installer/v1`) auf Proton-Kurs gebracht:
  echtes `umu createprefix` für die Prefix-Initialisierung, `PROTONPATH`
  bei Install und Start, `runinprefix`-Verb für `wine-msi`
  (MSI-Installationen laufen jetzt, E2E-getestet).
- `epic-games-launcher`: EXE-Pfad im Manifest korrigiert.

## [0.5.16] - 2025-01-13

### Neu
- Headless-Modus `--run <slug>`: Desktop-/Menü-Icons starten Spiele ohne
  App-Fenster; Installationen legen automatisch Shortcuts an.

### Geändert
- Download-Cache heißt jetzt `installer-cache` (statt `lutris-cache`).

### Behoben
- Proton-Starts hängen nicht mehr: installierte GE-Proton-Builds werden
  bevorzugt, gepinnte Versionen aufgelöst, `write_json`-Schritte bei
  jedem Start neu angewendet.

## [0.5.x] - 2024-12 bis 2025-01

### Zusammengefasst
- Lutris-Kompatibilitätsschicht: Script-Interpreter, 1:1-Config-Übernahme,
  `manual_command`, GPU-Auswahl, Killswitch, Tastaturlayout, Discord-Presence.
- Bibliothek: Favoriten/Versteckt/Kategorien, Suche/Filter/Sortierung,
  Kachelansicht mit Covers, eigenes Artwork, Spielzeit-Tracking.
- Prefix-Tools: EXE im Prefix starten, drive_c öffnen, regedit.
- Steam-Import (libraryfolders.vdf + appmanifests), Lutris-DB-Import.
- Runner-Verwaltung: GE-Proton- und Wine-Downloads (lutris.net), Runtime-Update.
- Installer: 45+ echte Lutris-Skripte + Rezept-Templates für Battle.net,
  Epic, GOG Galaxy, Ubisoft Connect, EA app u. v. m.
- Deinstallieren mit Ordner/Prefix-Bereinigung, Shortcuts pro Spiel.
- Bibliotheks-Sync (opt-in, nach Login), Einreichungs-Workflow mit Moderation.
