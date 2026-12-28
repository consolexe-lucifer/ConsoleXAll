# Changelog

All notable user-facing changes to **ConsoleXAll** are documented in this file.

- Русская документация: [README.md](README.md)
- English documentation: [README.en.md](README.en.md)

---

## [v0.2.1] — 2026-12-28

Second public release of ConsoleXAll, unifying the Dynamic Island experience, redesigning core widgets and notifications, and introducing a native Windows installer and built-in update system.

### Added

- **Native Windows Installer & Uninstaller:** Per-user setup wizard (`ConsoleXAll-v0.2.1-win-x64-setup.exe`) with Liquid Glass styling (and automatic opaque fallback), Russian and English support, Start Menu shortcuts, and clean uninstallation via Windows Apps & Features without removing `%APPDATA%\ConsoleXAll\`.
- **Built-In Update System:** Daily background check (plus manual check in **Settings → About**) for official stable GitHub Releases, with progress indicator, cancellation support, digital update signature (ECDSA P-256) and SHA-256 file verification, and strict user confirmation before downloading or installing.
- **Built-In Notification Center:** Full-width Notification Center directly inside the Dynamic Island with All / New / Attention filters, multiline cards, card context menu, and non-shifting bottom banners for incoming notifications while expanded.
- **AI Limits Overview:** Unified multi-column view displaying all enabled AI providers and quota windows at once, with clear cache and offline indicators.
- **Windows File & App Icons:** Asynchronous system icon display in File Shelf and Quick Shortcuts.
- **Live System Sparklines in the Island:** 2×2 system monitoring grid (CPU, RAM, GPU, VRAM) with live history graphs inside the Dynamic Island.
- **Contextual Workspace Routing:** Opening Workspace from the Island jumps directly to the active section while preserving the selected note or date.

### Improved

- **Unified Compact & Advanced Island:** Shared top navigation bar with free outline icons, new Toolbox icon, adaptive minimum panel height, and consistent sub-tab navigation (5 tabs without Overview in Compact; 6 tabs with Overview in Advanced).
- **Redesigned Productivity Widgets:** Streamlined Focus mode selector without resetting running timers, inline note editor inside the Island, collapsible completed tasks with dates, and a clean weekly Calendar view with time picker.
- **Redesigned Tools & Activities:** Cleaner Activities feed (Active / Completed tabs with contextual cards and reduced system noise), compact Clipboard preview, refined Shortcuts grid, Keep Awake, and Clean Links.
- **Music & Settings Polish:** Compact scrollable audio source picker, smooth audio mixer drawer, clear indicator for unsynced plain-text lyrics, smoother two-stage music hover preview, dynamic visualizer width alongside active timers, cleaner Settings cards without vertical column dividers, and smooth single-column expansion for Liquid Glass theme options.
- **Built-In Visual C++ Libraries:** Required Visual C++ runtime libraries are now bundled directly into ConsoleXAll, removing the need to install Visual C++ Redistributable separately.

### Fixed

- Fixed an application exit crash when closing ConsoleXAll in Liquid Glass mode.
- Fixed a visual jump when expanding the tucked Island and removed the bright top-edge border artifact in Liquid Glass.
- Fixed local Antigravity Hub connectivity and prevented disabled or unavailable AI providers from displaying misleading `0%` quota values.
- Fixed Live Activities strip disappearing at intermediate Island heights and deduplicated repeated AI-agent completion alerts.
- Fixed background Windows download cards getting stuck at 100% with an attention badge or reappearing on startup.
- Fixed timer and focus countdown stutter when music playback was stopped, ensuring smooth updates and timely completion at `00:00`.
- Fixed context menus reopening on closing clicks, sub-tab transition flicker, and calendar time-picker clipping.
- Fixed minor right-edge text clipping on empty Calendar and Activities cards in Workspace.
- Fixed in-app GitHub links to point directly to the public repository.
- Fixed Windows shutdown and restart handling so user data saves cleanly during upgrades and logoff, and reconciled Windows autostart paths automatically after moving or upgrading the app.

### Performance

- Significantly reduced Island animation frame delays caused by background Workspace and Settings repaints during Island transitions.
- Stopped unnecessary background redraws from hidden stopwatches and kept idle resource usage low in tested scenarios.
- Accelerated Workspace navigation and large clipboard item previews.

### Installation & Updates

- Added Setup (`ConsoleXAll-v0.2.1-win-x64-setup.exe`) alongside Portable (`ConsoleXAll-v0.2.1-win-x64.zip`).
- Users upgrading from `v0.2.0 Preview` must install `v0.2.1` manually because `v0.2.0` did not include the built-in update system. Normal upgrades leave `%APPDATA%\ConsoleXAll\` intact; creating a backup before upgrading is recommended.
- Autostart selection is preserved across installer upgrades without modifying unrelated Windows startup entries.

### Security & Privacy

- Added digital update signature verification (ECDSA P-256) and SHA-256 checksum validation for update packages (note: this protects updates inside ConsoleXAll and does not replace Windows Authenticode signing; SmartScreen prompts may still appear on first launch).
- Restricted update downloads to HTTPS and official GitHub release hosts, disallowing prereleases, drafts, and version downgrades.
- Hardened temporary file cleanup during updates and uninstallation to avoid removing unrelated user files.
- Removed internal build paths from release executables.

---

## [v0.2.0] Preview — 2026-12-26

First public Preview release of **ConsoleXAll** ([GitHub Release](https://github.com/consolexe-lucifer/ConsoleXAll/releases/tag/v0.2.0)), distributed as a Portable x64 ZIP (`ConsoleXAll-v0.2.0-win-x64.zip`).

### Highlights

- **Dynamic Island (Compact & Advanced):** Top-edge pill with two-stage hover preview, Compact focused panel, Advanced Overview (2 customizable widget slots from 8 widgets, mini-player, and up to 5 quick actions from 11 tools), multi-monitor and Per-Monitor V2 DPI support, custom tray menu, and CopyFx animation.
- **Workspace:** Six sections (`Overview`, `Music`, `Productivity`, `System`, `AI / Limits`, `Tools`), `Ctrl+K` Command Center, and independent overview widget grid.
- **Appearance & Liquid Glass:** Native Windows Liquid Glass (`DirectComposition` / `HostBackdropBrush` with Dark/Light palettes, Clear/Tinted/Frosted materials, Refined/Soft optics, and automatic matte fallback), plus Dark and Light themes, Geist and Segoe UI fonts, and live preview in Settings.
- **Music & Audio:** Windows SMTC integration, 32-band real-time frequency visualizer (WASAPI process-loopback, with automatic volume-level fallback on older Windows builds), Core Audio per-app mixer, opt-in synced lyrics (LRCLIB and local `.lrc`), and optional Yandex Music desktop Like toggle via MSAA.
- **Productivity & Utilities:** Timer, Pomodoro Focus, Stopwatch, Tasks, Notes, Calendar with local reminders, built-in Screenshot tool (`Ctrl+Shift+S` with annotations and local Windows OCR), File Shelf, opt-in Clipboard History, Quick Shortcuts, Keep Awake, and Clean Links.
- **System Monitoring & Opt-In AI:** 60-second CPU/RAM/GPU/VRAM graphs, battery and uptime, opt-in Open-Meteo weather, opt-in AI / Limits overview with local Windows DPAPI encryption, and opt-in Live Activities for system events and AI-agent sessions.
