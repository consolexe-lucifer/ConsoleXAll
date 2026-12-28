<p align="center">
  <img src="assets/logo.png" alt="ConsoleXAll" width="88" height="88">
</p>

<h1 align="center">ConsoleXAll</h1>

<p align="center">
  <strong>Your Windows. Reimagined.</strong>
</p>

<p align="center">
  A native Windows application built in Rust that pairs a Dynamic Island at the top edge of your screen with a dedicated Workspace.
</p>

<p align="center">
  <a href="https://github.com/consolexe-lucifer/ConsoleXAll/releases/download/v0.2.1/ConsoleXAll-v0.2.1-win-x64-setup.exe"><strong>Download Setup</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/consolexe-lucifer/ConsoleXAll/releases/download/v0.2.1/ConsoleXAll-v0.2.1-win-x64.zip"><strong>Download Portable</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/consolexe-lucifer/ConsoleXAll/releases/latest">All Release Files</a>
</p>

<p align="center">
  <a href="#features">Features</a>
  &nbsp;&middot;&nbsp;
  <a href="#appearance--liquid-glass">Appearance</a>
  &nbsp;&middot;&nbsp;
  <a href="#installation--updates">Installation</a>
  &nbsp;&middot;&nbsp;
  <a href="CHANGELOG.md">Changelog</a>
  &nbsp;&middot;&nbsp;
  <a href="README.md">Русский</a>
</p>

> **Language note:** The main in-app interface is currently in Russian. The native installer and built-in update notifications also support English.

<br>

<p align="center">
  <img src="assets/01-hero-desktop.png" alt="ConsoleXAll — Liquid Glass Dynamic Island and Workspace on Windows" width="100%">
</p>

---

## Overview

**ConsoleXAll** brings a calm, fast desktop layer to Windows without heavy web runtimes. Built natively in Rust on top of Windows APIs (Win32, Direct2D, DirectComposition, SMTC, Core Audio), it unites two synchronized surfaces:

- **Dynamic Island** — a sleek top-edge pill for instant media controls, Live Activities, notifications, widgets, and quick actions above your active windows.
- **Workspace** — a dedicated window with a customizable overview, full music stage, productivity tools, system monitoring, and an AI quota overview.

All personal data (settings, notes, tasks, calendar, locally encrypted keys) stays locally on your PC under `%APPDATA%\ConsoleXAll\`. Network requests for optional integrations (weather, online lyrics, AI provider quotas), as well as clipboard history, Windows autostart, and local AI-agent hooks, are disabled by default and only activate when you choose to enable them. The only default network request is the built-in automatic update check against public GitHub Releases (once per day, read-only, with no personal data sent; downloads and installations require your explicit confirmation).

---

## Features

### Dynamic Island: Compact & Advanced

Switch seamlessly between two Island modes that share a unified shell and sub-tab navigation:

- **Compact** — a minimal top-edge pill (Live Activity, active music, or clock & weather), smooth two-stage hover preview, and 5 focused tabs without an overview screen.
- **Advanced** — an expanded Overview with 2 customizable widget slots (choose from 8 widgets), a built-in mini-player, a bottom bar of up to 5 quick actions (choose from 11 tools), and adaptive panel height.
- Multi-monitor support, crisp scaling across mixed-DPI displays (Per-Monitor V2), docked or free placement, and a system tray icon with a custom themed context menu.

<p align="center">
  <img src="assets/02-island-modes.png" alt="Compact and Advanced Dynamic Island modes" width="100%">
</p>

### Music, Visualizer & Lyrics

- **Windows Media integration (SMTC / GSMTC):** automatic active-player detection or quick source selection via a compact audio source menu across Yandex Music, Spotify, browsers, and any player publishing a Windows media session.
- **Real-time audio visualizer:** 32-band frequency spectrum for the active player (via WASAPI process-loopback on Windows 10 build 20348+ and Windows 11, with no microphone access and no audio recording), automatically falling back to playback volume levels on earlier Windows builds.
- **Per-app Audio Mixer:** smooth expandable drawer to adjust individual application volumes and mute states via Windows Core Audio, plus a list of output devices.
- **Synced & plain-text lyrics (opt-in):** disabled by default; supports online lookup via LRCLIB, local `.lrc` files, sync offset adjustment, and manual scrolling for unsynced lyrics.
- **Yandex Music favorites:** optional Like/Unlike toggle for the desktop client using standard Windows Active Accessibility (MSAA), without unofficial APIs.

<p align="center">
  <img src="assets/03-music-experience.png" alt="Music player, visualizer, and synchronized lyrics" width="100%">
</p>

### Notification Center, Live Activities & AI Limits Overview

- **Built-in Notification Center:** opens directly inside the Island with All / Unread / Attention filters, multiline cards, a card context menu, and automatic return to your previous tab. Incoming alerts appear as a bottom banner when the Island is expanded without shifting content.
- **Live Activities:** real-time status cards for timers, browser and system downloads, system events (battery, Bluetooth, keyboard layout, virtual desktops, volume), and opt-in AI-agent sessions with approval prompts.

<p align="center">
  <img src="assets/07-notification-center.png" alt="Built-in Notification Center and incoming banners inside Dynamic Island" width="100%">
</p>

- **AI Limits Overview:** view all enabled AI providers at a glance in an adaptive 1–3 column layout showing quota windows and cache status. All providers are off by default; user-supplied API keys are encrypted locally with Windows DPAPI.
- **System monitoring & weather:** live CPU, RAM, GPU, and VRAM metrics with 60-second history charts in Workspace and a 2×2 sparkline grid in the Island, plus battery and uptime. Weather via Open-Meteo is requested only after you set a city.

<p align="center">
  <img src="assets/04-workspace-system-ai.png" alt="System monitor, AI / Limits, and Ctrl+K quick search" width="100%">
</p>

### Productivity, Tools & Workspace

The **Workspace** window brings six sections (`Overview`, `Music`, `Productivity`, `System`, `AI / Limits`, `Tools`) together with a **`Ctrl+K`** Command Center and contextual opening from whichever Island section you are using:

- **Timer, Focus & Stopwatch:** synced across the Island and Workspace, with smooth progress updates and mode switching without resetting an active countdown.
- **Tasks:** one-click completion, priorities, due dates, and collapsible completed items.
- **Notes:** pinning, instant search, and inline editing right inside the Island.
- **Calendar & reminders:** month view in Workspace, clean weekly view with time picker inside the Island, and local reminders.
- **Screenshot tool (`Ctrl+Shift+S`):** capture a region, window, or monitor; annotate with arrow, shapes, pen, text, blur, numbering, and eyedropper; run local Windows OCR; save as PNG, JPEG, or WebP.
- **Everyday utilities:** File Shelf with drag-and-drop and real Windows file/app icons, Clipboard History (opt-in, off by default), Quick Shortcuts, Keep Awake, and Clean Links.

<p align="center">
  <img src="assets/05-productivity.png" alt="Productivity tools in ConsoleXAll: Calendar, Tasks, Notes, and Focus Timer" width="100%">
</p>

---

## Supported Integrations

| Category | Integrations | Behavior |
|---|---|---|
| Media Players | Yandex Music, Spotify, browsers, and any Windows SMTC-compatible player | Local via Windows Runtime (SMTC) |
| Audio | Per-app volume mixer, peak metering, and isolated spectrum capture | Local via Windows Core Audio |
| Lyrics | LRCLIB and local `.lrc` files | Off by default (opt-in) |
| Weather | Open-Meteo | Off until a city is configured |
| AI / Limits | Claude, Codex, Antigravity, MiniMax, DeepSeek, OpenCode | Off by default; API keys encrypted locally via Windows DPAPI |
| AI-Agent Live Activities | Codex, Antigravity, Antigravity CLI, Claude Code, DeepSeek Harness, MiniMax, OpenCode | Off by default; local hooks installed only with explicit consent |

---

## Appearance & Liquid Glass

Themes apply immediately across the Island, Workspace, Settings, notifications, and context menus:

- **Liquid Glass** — native Windows optical glass (`DirectComposition` / `HostBackdropBrush`) with **Dark / Light** palettes, **Clear / Tinted / Frosted** material presets, and **Refined / Soft Glass** optics. Automatically falls back to a frosted/matte surface under RDP, Power Saver, disabled OS transparency, or limited GPU paths.
- **Dark** — calm monochrome dark surfaces.
- **Light** — clean, neutral daylight theme.
- Switch between bundled **Geist** and system **Segoe UI** fonts, tune animation smoothness, respect OS Reduce Motion, and preview the Island live inside Settings.

<p align="center">
  <img src="assets/06-personalization.png" alt="ConsoleXAll visual themes: Liquid Glass, Dark, and Light" width="100%">
</p>

---

## System Requirements

- **OS:** Windows 10 (64-bit, x86_64) or Windows 11 (64-bit, x86_64).
  - Media controls (SMTC) require Windows 10 version 1809 or newer.
  - The 32-band frequency visualizer (WASAPI process-loopback) requires Windows 10 build 20348+ or Windows 11; earlier builds automatically fall back to a playback volume meter.
- **Runtime libraries:** Starting with `v0.2.1`, the required Visual C++ libraries are built directly into ConsoleXAll, so you do not need to install Visual C++ Redistributable separately.
- **Administrator privileges:** Not required for either Setup or Portable.

> **Compatibility note:** Standalone testing on completely clean Windows 10/11 systems without developer tools and certain hardware setups (such as moving between mixed-DPI monitors or waking from sleep) has not yet been completed across all environments.

---

## Installation & Updates

Starting with `v0.2.1`, ConsoleXAll ships in two formats on **[Releases](https://github.com/consolexe-lucifer/ConsoleXAll/releases)** (current release: **[v0.2.1](https://github.com/consolexe-lucifer/ConsoleXAll/releases/tag/v0.2.1)**):

### Setup vs. Portable

| Feature | Setup (`ConsoleXAll-v0.2.1-win-x64-setup.exe`) — **Recommended** | Portable (`ConsoleXAll-v0.2.1-win-x64.zip`) |
|---|---|---|
| Installation | Native per-user installer into `%LOCALAPPDATA%\Programs\ConsoleXAll` (no admin rights) | Extract the archive to any permanent folder |
| Start Menu & uninstall | Shortcuts and clean uninstall via Windows Apps & Features without removing your profile folder | No system registration; delete the folder to remove |
| Built-in updates | Checks automatically and installs new releases after your confirmation | Checks automatically and downloads the new ZIP for manual extraction |
| Profile storage | `%APPDATA%\ConsoleXAll\` | `%APPDATA%\ConsoleXAll\` |

### Fresh Installation

- **Setup (recommended):** Download [`ConsoleXAll-v0.2.1-win-x64-setup.exe`](https://github.com/consolexe-lucifer/ConsoleXAll/releases/download/v0.2.1/ConsoleXAll-v0.2.1-win-x64-setup.exe) and run it. The installer supports English and Russian and requires no administrator privileges.
- **Portable:** Download [`ConsoleXAll-v0.2.1-win-x64.zip`](https://github.com/consolexe-lucifer/ConsoleXAll/releases/download/v0.2.1/ConsoleXAll-v0.2.1-win-x64.zip), extract to a permanent folder (for example, `C:\Apps\ConsoleXAll\`), and run `ConsoleXAll.exe`.
- *(Recommended)* Verify the SHA-256 checksum against [`SHA256SUMS.txt`](https://github.com/consolexe-lucifer/ConsoleXAll/releases/download/v0.2.1/SHA256SUMS.txt):
  ```powershell
  Get-FileHash .\ConsoleXAll-v0.2.1-win-x64-setup.exe -Algorithm SHA256
  ```

<p align="center">
  <img src="assets/08-native-installer.png" alt="ConsoleXAll native Windows installer in Liquid Glass style" width="100%">
</p>

### Upgrading from v0.2.0 Preview

**[v0.2.0 Preview](https://github.com/consolexe-lucifer/ConsoleXAll/releases/tag/v0.2.0)** did not include the built-in update system, so upgrading to `v0.2.1` requires a one-time manual step:

1. Exit your running `ConsoleXAll` instance via the system tray icon → **Exit**.
2. *(Recommended)* Back up your `%APPDATA%\ConsoleXAll\` folder before upgrading.
3. Run `ConsoleXAll-v0.2.1-win-x64-setup.exe` (recommended) **or** extract the new `ConsoleXAll-v0.2.1-win-x64.zip` into your app folder.
4. During a normal upgrade, the existing profile in `%APPDATA%\ConsoleXAll\` (settings, notes, tasks, calendar, and locally encrypted keys) is left intact and reused by the new version. If Windows Autostart was enabled, `v0.2.1` updates the startup path on first launch.

### How the Built-In Update System Works

Starting with `v0.2.1`, ConsoleXAll checks GitHub Releases once a day in the background for new stable versions; you can also check manually under **Settings → About**.

- **User consent required:** Downloads and installations never run automatically without your explicit confirmation.
- **Authenticity verification:** Before installing an update, the built-in update system verifies the digital update signature (ECDSA P-256) and the downloaded file's SHA-256 checksum.

> **Important note on Windows SmartScreen and code signing:** ConsoleXAll executables (`setup.exe` and `ConsoleXAll.exe`) are **not signed with a commercial Windows Authenticode certificate**. The built-in digital update signature (ECDSA P-256) protects update checks and downloads inside the app, but it does not replace Windows Authenticode signing. On first launch, Windows Defender SmartScreen may show an unknown-publisher warning — verify that the file comes from the official Releases page and matches `SHA256SUMS.txt`, then select **More info → Run anyway**.

### Default Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl + Alt + I` | Expand / collapse Dynamic Island |
| `Ctrl + Alt + S` | Open Settings |
| `Ctrl + Alt + H` | Show / hide Island *(configurable)* |
| `Ctrl + Alt + T` | Toggle thin-edge tuck *(configurable)* |
| `Ctrl + Shift + S` | Launch Screenshot capture *(configurable)* |
| `Ctrl + K` | Quick Search (Command Center) in Workspace |
| `Esc` | Close menus / collapse panel |

Settings and local data are stored under `%APPDATA%\ConsoleXAll\`. Windows autostart is off by default and can be enabled in **Settings → Startup** (or during Setup).

---

## Known Limitations

- **No Authenticode signature:** Executables are not signed with a commercial Windows Authenticode certificate; Windows SmartScreen warnings may appear on first launch.
- **Environment coverage:** Standalone testing on completely clean Windows 10/11 systems without developer tools and certain hardware scenarios (moving between mixed-DPI monitors, hot-swapping audio outputs, waking from sleep) has not been exhaustively verified.
- **In-app UI language:** The main interface is currently in Russian (the installer and update notifications also support English).
- **Screen readers:** The app interface does not yet support screen readers (Windows UI Automation, Narrator / NVDA).
- **Track seeking & audio output:** Seeking works only when the active media player exposes timeline data over Windows SMTC; changing the audio output device opens Windows Sound Settings.
- **Liquid Glass fallback:** Automatically switches to frosted/matte rendering under RDP, Power Saver, disabled Windows transparency, or unsupported GPU paths.

---

## Feedback & Bug Reports

- Found a bug or compatibility issue? Open a **[Bug Report](https://github.com/consolexe-lucifer/ConsoleXAll/issues/new?template=bug_report.yml)**.
- Have an idea or feature suggestion? Submit a **[Feature Request](https://github.com/consolexe-lucifer/ConsoleXAll/issues/new?template=feature_request.yml)**.
- Need to report a security issue? See **[SECURITY.md](SECURITY.md)**.

---

## ❤️ Support the Project

If ConsoleXAll makes your everyday workflow smoother, you can help the project grow:

- ⭐ Star this repository on GitHub.
- 🤝 Share the app with friends and colleagues.
- 🐛 Report issues via **[Bug Report](https://github.com/consolexe-lucifer/ConsoleXAll/issues/new?template=bug_report.yml)**.
- 💡 Suggest new features and improvements via **[Feature Request](https://github.com/consolexe-lucifer/ConsoleXAll/issues/new?template=feature_request.yml)**.
- ❤️ **Support development** — if you enjoy ConsoleXAll and would like to help the project grow, you can make a voluntary donation via **[Donatty](https://donatty.com/consolexall)**.

ConsoleXAll remains a free application. Donations are completely voluntary and do not grant paid features or privileges.

**Thank you for using ConsoleXAll and helping it evolve!**

---

## License & Third-Party Components

ConsoleXAll is distributed under the **[MIT License](LICENSE)**.

ConsoleXAll uses open-source Rust crates and bundles the **Geist** font family (SIL Open Font License 1.1). Full copyright notices and third-party license texts are documented in **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)** and included with both the installer and the portable archive.
