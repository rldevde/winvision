# Changelog

All notable changes to VisionWin are documented here.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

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
