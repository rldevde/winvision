# Changelog

All notable changes to VisionWin are documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.6.5] - 2026-12-24

### Changed

- Website: the homepage screenshots are now a wide touch-friendly slider with previous/next controls, dots, keyboard navigation and optional autoplay. Images keep their natural 1280×820 aspect ratio instead of being squeezed into small cards.

## [0.6.4] - 2026-12-24

### Fixed

- Rust client: create missing wine prefix directories before launch; plain system wine cannot create missing parent directories itself on the first run.

## [0.6.3] - 2026-12-24

### Fixed

- Rust client: use the stored runner executable (`runnerExecutablePath`) when launching wine games, so imported/custom wine runners still work when they are no longer visible in the standard runner directories; explicit umu paths are honored for Proton games.
- Rust client: Bottles imports carry over DXVK/esync/fsync/gamemode settings and bottle environment variables, and system-wine bottles can launch through the host `wine` binary.

## [0.6.2] - 2026-12-24

### Added

- Rust client: Flatpak game import from exported desktop entries; entries in the Game category become native `flatpak run` library games with their exported icon where available.
- Rust client: Bottles import for programs registered in `bottle.yml` (native and Flatpak Bottles paths, including custom bottle locations). Bottles wine runners are detected from Bottles' runner directory and reused for direct launches.

### Verified

- Rust client: a real GE-Proton/umu game launch was exercised end to end in an isolated prefix: process startup, exit-code propagation, playtime accounting and lock cleanup all work with real Wine.

## [0.6.1] - 2026-12-24

### Added

- Rust client: Heroic Games Launcher import for installed Epic (legendary) and GOG games, including wine prefix and runner version where Heroic stores them.
- Rust client: prefix management in the game details — prefix size, compressed backups under `backups/`, and restoring the newest backup without deleting the current prefix (it is moved aside first).
- Rust client: game log viewer for `logs/<game>.log` with refresh and copy actions.
- Rust client: crash logging (`logs/crash.log`) and a "copy error report" action containing version, system, runner, recent log and crash details.
- Rust client: optional close-to-tray behaviour when a tray host is available; quitting from the tray still exits the app.
- Rust client: catalog filters for games/programs, runner family and entries that are not installed yet.
- Rust client: update hints when the catalog contains a newer template version than the installed one, plus a client update hint derived from the server version.
- Server: automatic consistent SQLite backups once per day (kept for 14 days) and stricter throttling of the browser device-link flow; the account page now explicitly lists connected devices and sessions.
- CI: `scripts/ci.sh` runs the Rust and server test suites locally or on a runner with low process priority; a GitHub Actions workflow runs the same checks plus a server package smoke build.
- Rust client: savegame backups for common Wine save locations (`Saved Games`, `Documents/My Games`, `AppData/LocalLow`) with restore; the current saves are backed up automatically before restoring. Signed-in users can upload/download the newest save archive to their account (50 MiB per game, 200 MiB account quota) via new authenticated `/api/v1/saves` endpoints.
- Rust client: one-click prefix refresh (`wineboot -u`) and simple performance options in the game editor/add dialog: gamescope fullscreen, FSR upscaling and an FPS limit in addition to gamemode/MangoHud/ESYNC/FSYNC.
- Rust client: catalog filters for wishlist entries and community-rated working entries; community rating counts are shown in the details of installed catalog games.
- Website: the download page shows release status (server state/version, current client package version, size and date) and links to the public release notes.

### Fixed

- Rust client: the header is horizontally scrollable in narrow windows instead of clipping status information.

### Changed

- Flatpak packaging now builds the native Rust client instead of the .NET/Avalonia client, using the freedesktop rust-stable SDK extension and pinned offline crate sources. Host integration uses `flatpak-spawn --host` for games, Wine runners, installers and system tools, while user data stays in the real home directory.

### Removed

- Legacy C#/.NET client source tree, solution, xUnit tests and dotnet/flatpak packaging inputs. The Rust implementation in `RustVersion/` is now the only desktop client source.


## [0.6.0] - 2026-12-24

The desktop client is now the native Rust application (previously .NET/Avalonia). It reads the same `library.json`/`settings.json`, so existing libraries, shortcuts and accounts keep working.

### Added

- Rust client: games that are already running are recognised again after VisionWin restarts (Wine games via the processes of their prefix, native games via their executable, shortcut launches via the pid lock); playtime keeps counting and the Stop button works.
- Homepage: new screenshot gallery of the Rust client, updated client description.
- Packaging: the `visionwin-desktop` package now ships the Rust binary (`/usr/bin/visionwin`), a desktop entry with hicolor icons and a compatibility link `/opt/visionwin/desktop/VisionWin.Desktop` so shortcuts created by older versions keep working.
- Rust client: settings are now tabs (General, Account, Runners, Lutris & import, System). The server address is fixed and neither visible nor editable; only the server status (online/offline) is shown in the header and in General. Account area for signed-in users with Overview (stats, badges, quests, Spiel-O-Mat, wishlist, recommendations, export), Profile (avatar, public profile), Sessions (sign out other sessions) and Security (password, delete account); data loads automatically.
- Server: `POST /api/v1/account/sessions/revoke` and `POST /api/v1/account/profile`, `profilePublic` in the account overview.
- Server and Rust client: connect the app to a website account via the browser (device flow). The app shows a short code and opens `/link?code=…`; the signed-in user confirms on the homepage, the app receives its session token (once). New endpoints `POST /api/v1/auth/device/start` and `/poll`, page `/link`, and a "Connect the app" box on the account page.
- Rust client: tray icon (StatusNotifierItem, menu: open/quit) and automatic desktop integration (user-level `.desktop` file and hicolor icons) so the taskbar/dock shows the VisionWin icon; header shows only the logo with a crisp pre-scaled image.
- Rust client: app icon (window/taskbar) and logo in the header, welcome screen with quick actions (catalog, Steam/Lutris import) for an empty library, single-instance guard for the GUI, process groups show the game name instead of `pfx`.
- Rust client: automatic one-off dependency setup at start (system packages via pkexec, user-local umu-run from GitHub, first Proton runner from the catalog) and a full "set up all" job; `which` also searches `/usr/games`, `~/.local/bin` and the VisionWin umu directory.
- Rust client: uninstall moves folders to the trash (`gio trash`) with the C# safety check against library roots and folders of other games; missing covers are fetched from lutris.net; re-importing from Lutris updates existing entries and keeps the larger playtime; Discord app id is read from the Lutris config.
- Rust client: Lutris game launch path ported from the C# client (`LutrisLaunchBuilder`/`LaunchLutrisGameAsync`) — games with a Lutris config now launch through the full pipeline: wine/proton resolution, DLL component setup (DXVK/VKD3D/NVAPI/d3d_extras), once-per-prefix registry application with hash marker, prelaunch/postexit commands, systemd-inhibit, xrandr display switching and restore, compositor stop/restore, us-keyboard layout, antimicro profiles, killswitch files, exclude/include process monitoring and complete session cleanup. Battle.net uses this path.
- Rust client Lutris installer parity: `execute` supports env and return_code, `input_menu` fills INPUT_-prefixed variables, `insert_disc` asks for a disc folder via native picker, `write_reg` writes REGEDIT4 files into the prefix. `N/A` file sources (e.g. purchased GOG archives) now ask the user for a local file via native dialog instead of aborting, matching `RequestFileAsync` in the C# client.
- Rust client: headless `--run` (desktop shortcuts) now uses the full Lutris pipeline for games with a Lutris config — previously shortcuts bypassed the Lutris environment entirely.
- Rust client: the lock file (run/<slug>.lock) is now honored and written by GUI launches too, so a game started via shortcut can't be double-started from the GUI and vice versa.
- Rust client: playtime and last-played are written back into the Lutris database (pga.db) for games imported from Lutris, so Lutris shows the same state (WriteBackLutrisPlaytime).
- Rust client: Lutris configuration editor shows the launch command preview (environment, working directory, command line) and the option list with applied/stored-only annotations, matching the C# editor.
- Rust client completed to full feature parity with the C# client: log tab with copy/clear, Lutris runtime updates from lutris.net (DXVK/VKD3D into ~/.local/share/lutris) and Lutris wine builds, list/tile view toggle in the library, prefilled template submission from catalog entries, own submissions with moderation status, cooperative cancellation of running installations, Lutris installer update checks against lutris.net, hide/unhide games, playtime editing, custom covers, random game picker, wine explorer, password change, avatar selection, session list, and a Lutris configuration editor (raw JSON, mirrored into the library fields both ways) including manual_command script execution.
- Rust client brought to functional parity with the C# client for daily use: game configuration editor, menu and desktop shortcuts with headless `--run`, move and uninstall (inside VisionWin data only), native file dialogs, Wine tools (winecfg, regedit, winetricks, prefix folder, run EXE in prefix), system info, runner catalog with SHA256-verified installs, Discord presence, anonymous telemetry (opt-out), catalog ratings and wishlist, account overview, template submission, account creation, Lutris library import and local YAML scripts, and lutris.net search.
- Rust client installer: archives may contain symlinks whose target stays inside the archive (GE-Proton needs them).
- Rust client installer: installs `visionwin-installer/v1` and `lutris-script/v1` catalog templates with SHA256 checks, a whitelist of actions, shell commands only after confirmation in the install window, and re-applies Battle.net `write_json` tweaks before every launch.
- Rust client: account data export (JSON), account deletion with password confirmation, and playtime that keeps counting while Wine processes of the prefix still run.
- Rust client: GPU detection by PCI vendor for NVIDIA, AMD and Intel. `nvidia-smi` runs only on NVIDIA systems; AMD usage and VRAM come from sysfs, per-process VRAM from DRM fdinfo. Missing values show as "–".
- Rust client: new flat colour palette (warm graphite, amber, sage, terracotta) replacing the neon look.
- Rust client: sign in with the VisionWin account (shared token with the C# client), library sync and sign-out.
- Rust client: cover art in the library, local Steam library import, winetricks tasks in Lutris scripts when winetricks is installed.
- Rust version of the Linux client in `RustVersion/` (egui/eframe): dark gaming UI with library tiles, detail panel, add-game dialog, process monitor (CPU/RAM/VRAM, grouped by Wine prefix, kill per process/prefix/all), catalog browser and settings. Shares `library.json` and `settings.json` with the C# client.

### Fixed

- Rust client: games installed from the catalog now get their cover (catalog icon, PNG/JPEG/ICO; then lutris.net), menu and desktop shortcuts are created automatically after install with the cover as themed icon `visionwin-<slug>` (was the generic `visionwin` name that no theme provides), desktop launchers are marked trusted via `gio` so GNOME shows them, and existing games without launchers are backfilled once.
- Website/app logo: the 256/512 px icons were a sloppy crop with cut-off lettering; regenerated cleanly from the full logo.
- Rust client: settings that were lost — the library is reloaded when another instance (shortcut launch, old client) changed it, so stale in-memory data no longer overwrites playtime and edits; headless runs patch only their own game's playtime into a freshly loaded library; switches and language save immediately; the launch lock file is `run/<slug>.pid` like the C# client (was `.lock`, so shortcut launches were not detected); a second Wine session is no longer started into a prefix that is already running (it re-ran Proton prefix updates and `write_json` against the live Battle.net).
- Rust client: downloads from hosts that answer unknown user agents with an HTML page (e.g. winscp.net) are retried with a neutral agent; an HTML answer is reported as an error instead of a misleading SHA256 failure.
- Rust client: the wine session monitor now matches the C# one (Proton `<prefix>/pfx` prefixes, argv[0] names, session services ignored, grace polls), so `exclude_processes` (Battle.net Agent.exe) and playtime tracking actually trigger; simple launch path sets ESYNC/FSYNC/DXVK variables like the C# launcher.
- Rust client: a library file that cannot be parsed is backed up as `library.json.corrupt-<time>` and broken entries are skipped instead of silently starting with an empty library (the next save would have overwritten it); failed catalog icons show a letter tile instead of a warning symbol.

## [0.5.44] - 2026-12-12

### Fixed

- Battle.net settings (e.g. "minimize to tray on close") no longer revert: installer write_json steps targeted the Linux username under drive_c/users/, but proton/umu prefixes actually run as steamuser — the reapply mechanism now redirects users/<name> to the prefix's real wine user directory, writes Client.HideOnClose to Battle.net.config and merges it into the per-machine hash configs (wildcard support in write_json file paths).
- Multiple WoW windows no longer freeze each other: PROTON_USE_XALIA=0 is set for the Battle.net template — the xalia gamepad-UI hook is known to stall additional game windows.
- write_json at install time skips wildcard paths without matches instead of creating literal files.

## [0.5.43] - 2026-12-11

### Added

- User dashboard at /dashboard: greeting with avatar and level, stat cards (games, playtime, badges, quest progress), up-next panel with last-played and game-o-mat buttons, recommendations, wishlist and badge overview.
- Navigation dropdowns (CSS-only, no JavaScript): catalog menu with games/programs/submit, account menu with dashboard, library, settings, public profile link and sign-out, admin menu with all admin sections. The signed-in user's avatar emoji shows in the account menu.

## [0.5.42] - 2026-12-11

### Added

- Fun facts on the account page and in the client: membership days, last played game, favorite runner, playtime percentile compared to other library users and the longest-neglected game.
- Recommendations: "players with similar libraries also own…" — collaborative filtering over synced libraries, linked into the public catalog.
- Public profile pages at /u/<username> (opt-in): avatar, level, badges, game count and top games — never email or library details. Toggle on the account page.
- Wishlist: heart button on catalog detail pages and in the client detail panel, wishlist panel on the account page, heart marker on catalog cards; new endpoints POST /api/v1/wishlist and GET /api/v1/wishlist.
- Three new badges: Early Bird (played 5-9 AM), Weekend Warrior (2/5/10 games played on weekends) and One-Game Army (one game makes up 60%+ of playtime).

## [0.5.41] - 2026-12-11

### Added

- Player level derived from total playtime (Newcomer to Demigod) shown on the account page and in the client account panel.
- Quest log with progress bar: email confirmed, first game, one hour played, first rating, first submission, night shift.
- Game-o-mat ("Spiel-O-Mat") on the account page and in the client: picks a random game from your library; dust-collector mode prefers never-played or longest-untouched titles.
- "New in catalog" notice: counts catalog templates created since your previous login.
- Library health: warns on the account page and in the client when games in your library were recently reported as broken by the community.
- Avatar emoji picker (16 choices) on the account page and in the client, stored per account and shown next to the username.
- Password change on the account page (current + new + confirm) and via API.
- New API endpoints: GET /api/v1/account/spin, POST /api/v1/account/avatar, POST /api/v1/account/password; the account overview response now includes level, quests, newInCatalog, health and avatar data.

## [0.5.40] - 2026-12-11

### Added

- Account overview on the website at /account and in the desktop app: library statistics (game count, total playtime, most played games, installed runner count), earned badges with tiers (Pioneer, Collector, Marathon, Timelord, Multiboot, Steam importer, Night owl), active session management with revoke, JSON data export and password-confirmed account deletion.
- Community ratings for catalog templates: signed-in users can mark an entry as "works" or "broken" on the website and in the app's catalog detail panel; aggregate counts are shown on catalog cards and via the API.
- New API endpoints: GET /api/v1/account/overview, POST and DELETE /api/v1/catalog/{slug}/rating, GET /api/v1/account/export, POST /api/v1/account/delete and POST /api/v1/account/sessions/revoke.

## [0.5.39] - 2026-12-10

### Added

- Machine-readable project information page at /ai-info with structured facts (purpose, features, supported distributions, installation, API endpoints, project status, official links) in German and English, plus a JSON variant at /ai-info.json.
- llms.txt now references the machine-readable project fact endpoints.

## [0.5.38] - 2026-12-10

### Fixed

- HEAD requests no longer return 404 for all GET resources. Crawlers and AI fetchers that probe robots.txt, sitemap.xml or pages with HEAD first now receive correct 200 responses with matching Content-Length headers.

## [0.5.37] - 2026-12-10

### Added

- Detailed product knowledge page at /features (German and English) with feature list, security model, privacy notes, installation instructions and an FAQ section including FAQPage structured data.
- llms.txt machine-readable knowledge file for AI systems at /llms.txt.
- robots.txt explicitly welcomes AI crawlers (GPTBot, ClaudeBot, PerplexityBot and others).
- Enriched Schema.org structured data: SoftwareApplication now includes license, feature list, screenshot, download URLs and authorship, plus a WebSite entity.
- /features added to navigation and sitemap.

## [0.5.36] - 2026-12-09

### Added

- New Wine program templates: Rockstar Games Launcher (with an honest note that GTA Online is blocked by anti-cheat), Notepad++ 8.9.9.1, foobar2000 2.25.2 and Mp3tag 3.05, all with verified download hashes except the live Rockstar installer URL.
- Launch executables for the new Windows templates are aligned between server and client recipe factories.

## [0.5.35] - 2026-12-09

### Changed

- Visitor statistics moved from a mid-page homepage section into a compact footer line shown on all pages.

## [0.5.34] - 2026-12-09

### Added

- Privacy-friendly website visitor statistics: anonymous page view counting with bot filtering, referrer domains and daily unique visitor estimation via rotating salted hashes (no IP addresses ever stored).
- Public totals on the homepage (total views, monthly views, visitors today) in German and English.
- Extended admin statistics page with top pages, referrer domains, bot counts and a 30-day view.
- Privacy policy documents the new anonymous website statistics.

## [0.5.33] - 2026-12-09

### Added

- New program templates: Ollama 0.40.21 (local LLM runtime, launches as managed server process) and LM Studio 0.4.30-2 AppImage.
- tar.zst/tzst archives are now recognized in the client recipe factory, and the Telegram/Thunderbird executable paths were aligned between server and client recipes.

## [0.5.32] - 2026-12-09

### Added

- New program templates: Nextcloud Desktop 35.0.5, OnlyOffice Desktop Editors 10.0.0, Krita 5.3.5 and Audacity 4.0.2, all as official Linux AppImages with verified download hashes.

## [0.5.31] - 2026-12-09

### Added

- New program templates: Telegram Desktop, Thunderbird, Obsidian, Joplin and Bitwarden, all with verified download hashes.
- Homepage section "Latest templates" highlighting the most recently added catalog entries in German and English.

## [0.5.30] - 2026-12-09

### Changed

- Internal workflow documentation and credential paths were moved out of the published source tree; no functional changes.

## [0.5.29] - 2026-12-09

### Added

- WhatsApp catalog template via ZapZap (unofficial open-source WhatsApp Web desktop client, Linux AppImage with verified SHA256). There is no official WhatsApp Linux client; the Windows version no longer works with Wine since Meta moved to MSIX/Microsoft Store distribution.

## [0.5.28] - 2026-12-09

### Added

- Flatpak packaging for Flathub: manifest, AppStream metadata, desktop file and pinned offline NuGet sources (dotnet 10, freedesktop 26.08)
- `flatpak-spawn --host` integration: inside Flatpak, games, Wine runners, installers and prefix tools execute on the host while the GUI stays sandboxed
- User data resolves to the real host home directory inside Flatpak so existing libraries and imports keep working
- MIT license file
- Source tarball release asset (`visionwin-source-<version>.tar.gz`) as the publicly fetchable Flathub build source
- Application screenshot for store metadata, hosted on the project server

## [0.5.27] - 2026-12-09

### Added
- Steam templates for Linux (native launcher archive) and Windows (Wine installer),
  including deterministic executable detection.
- New curated program templates: Discord, Visual Studio Code, Firefox and KeePassXC.
- Catalog categories for games and programs, exposed through the public API and shown
  in the desktop client catalog.
- Program and game sections on the homepage plus a catalog kind filter.

### Changed
- Linux recipe generation now preserves archive extensions for dynamic download URLs
  such as the Visual Studio Code endpoint.
- Website copy now presents VisionWin as a Linux game and application manager.

## [0.5.26] - 2025-01-13

### Added
- **Processes tab**: in-app task manager for Wine/Proton/emulator processes.
  Lists all running game processes including orphans left behind by crashes,
  grouped by WINEPREFIX, with CPU, RAM and VRAM usage (via nvidia-smi).
- "Kill" per process (SIGTERM with SIGKILL escalation), "Kill prefix"
  (wineserver -k + cleanup) and "Kill all" for stuck launchers.

## [0.5.25] - 2025-01-13

### Fixed
- PCSX2 detection on Ubuntu: the distro package installs `pcsx2-qt`.
- The "Native Linux" runner no longer shows as "missing".

## [0.5.24] - 2025-01-13

### Fixed
- `StartupWMClass` in the .desktop file: GNOME now shows the app icon
  in the taskbar.

## [0.5.23] - 2025-01-13

### Added
- New VisionWin logo: app icon, window icon, homepage (navbar, hero, favicon).
- Tray icon (StatusNotifier) with "Open"/"Quit" menu.
- Single instance: launching the app a second time focuses the existing
  window instead of opening another one.

## [0.5.22] - 2025-01-13

### Fixed
- Per-game launch guard (lock file): prevents two concurrent instances of
  the same game from GUI and desktop shortcuts — fixes the "container locked"
  error in Battle.net / World of Warcraft.

## [0.5.21] - 2025-01-13

### Added
- Account panel after login: sync button and a list of the user's own
  submissions with status and review notes.

## [0.5.20] - 2025-01-13

### Added
- Live server status in the navigation panel: online/offline indicator with
  response time and server version, refreshed every 60 s.
- The server URL in the header is no longer editable.

## [0.5.19] - 2025-01-13

### Fixed
- Desktop shortcuts now use themed icons (`visionwin-<slug>` in
  `~/.local/share/icons`) instead of absolute paths — real cover art
  instead of a generic gear under GNOME.

## [0.5.18] - 2025-01-13

### Added
- "Set up all runners": one-click installation of all system packages,
  emulators, GE-Proton builds, umu-run and the Lutris runtime (idempotent).

## [0.5.17] - 2025-01-13

### Fixed
- Recipe installers (`visionwin-installer/v1`) brought on par with Proton:
  real `umu createprefix` for prefix initialization, `PROTONPATH` on both
  install and launch, `runinprefix` verb for `wine-msi`
  (MSI installs now work; verified end-to-end).
- `epic-games-launcher`: fixed the exe path in the manifest.

## [0.5.16] - 2025-01-13

### Added
- Headless `--run <slug>` mode: desktop/menu icons launch games without
  the app window; installs create shortcuts automatically.

### Changed
- Download cache renamed to `installer-cache` (was `lutris-cache`).

### Fixed
- Proton launches no longer hang: installed GE-Proton builds are preferred,
  pinned versions are resolved, and `write_json` steps are re-applied
  on every launch.

## [0.5.x] - 2024-12 to 2025-01

### Summary
- Lutris compatibility layer: script interpreter, 1:1 config takeover,
  `manual_command`, GPU selection, killswitch, keyboard layout,
  Discord presence.
- Library: favorites/hidden/categories, search/filter/sort, tile view with
  covers, custom artwork, playtime tracking.
- Prefix tools: run EXE inside the prefix, open drive_c, regedit.
- Steam import (libraryfolders.vdf + appmanifests), Lutris DB import.
- Runner management: GE-Proton and Wine downloads (lutris.net),
  runtime updates.
- Installers: 45+ real Lutris scripts plus recipe templates for Battle.net,
  Epic, GOG Galaxy, Ubisoft Connect, EA app and more.
- Uninstall with folder/prefix cleanup, per-game shortcuts.
- Library sync (opt-in, after login), submission workflow with moderation.
