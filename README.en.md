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
  <a href="https://github.com/consolexe-lucifer/ConsoleXAll/releases/tag/v0.2.0"><strong>Download Preview Release (v0.2.0)</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#features">Features</a>
  &nbsp;&middot;&nbsp;
  <a href="#appearance--liquid-glass">Appearance</a>
  &nbsp;&middot;&nbsp;
  <a href="#download--getting-started">Getting Started</a>
  &nbsp;&middot;&nbsp;
  <a href="README.md">Русский</a>
</p>

> **Language note:** Version `v0.2.0` currently focuses on Russian-speaking users, and the in-app interface is in Russian.

<br>

<p align="center">
  <img src="assets/01-hero-desktop.png" alt="ConsoleXAll — Liquid Glass Dynamic Island and Workspace on Windows" width="100%">
</p>

---

## Overview

**ConsoleXAll** brings a calm, fast desktop layer to Windows without heavy web runtimes. Built natively in Rust on top of Windows APIs (Win32, Direct2D, DirectComposition, SMTC, Core Audio), it unites two synchronized surfaces:

- **Dynamic Island** — a compact top-edge pill for live media control, real-time activities, quick actions, and glanceable widgets.
- **Workspace** — a dedicated desktop window featuring a customizable overview, full music stage, productivity suite, system monitor, and AI usage overview.

Your personal data stays locally on your device. External network requests, clipboard history, Windows autostart, and AI-agent integrations are disabled by default and only activate when explicitly enabled.

---

## Features

### Dynamic Island: Compact & Advanced

Switch smoothly between two Island modes in Settings:

- **Compact** — a minimal top-edge pill (Live Activity, active music, or clock & weather), two-stage hover preview, and a focused control panel.
- **Advanced** — an expanded Overview with 2 customizable widget slots (choose from 8 widgets), a compact mini-player, and a quick-action bar of up to 5 actions (choose from 11 tools).
- Full multi-monitor support, Per-Monitor V2 DPI scaling, docked or free placement, and a system tray icon with a custom themed context menu.

<p align="center">
  <img src="assets/02-island-modes.png" alt="Compact and Advanced Dynamic Island modes" width="100%">
</p>

### Music, Visualizer & Synced Lyrics

- **Windows Media integration (SMTC / GSMTC):** automatic active-player detection or manual source selection across Yandex Music, Spotify, web browsers, and any player exposing a Windows media session.
- **Real-time audio visualizer:** 32-band frequency spectrum via isolated WASAPI process-loopback (Windows 10 build 20348+ / Windows 11, no microphone access and no audio recording), with graceful session peak-level fallback on earlier builds.
- **Per-app Audio Mixer:** adjust individual application volume and mute states via Windows Core Audio, and view audio output devices.
- **Synced lyrics (opt-in):** disabled by default; supports online lookup via LRCLIB, local `.lrc` files, and manual sync offset adjustment.
- **Yandex Music favorites:** optional Like/Unlike toggle for the desktop app using standard Windows Active Accessibility (MSAA), with no unofficial APIs.

<p align="center">
  <img src="assets/03-music-experience.png" alt="Music player, visualizer, and synchronized lyrics" width="100%">
</p>

### Workspace, System Monitor & AI / Limits

Workspace brings six canonical sections (`Overview`, `Music`, `Productivity`, `System`, `AI / Limits`, `Tools`) together with a **`Ctrl+K`** Command Center:

- **System monitoring:** CPU, RAM, GPU, VRAM, battery status, system uptime, and 60-second live history charts.
- **Weather (opt-in):** temperature and forecast via Open-Meteo — requests are only made after you set a city.
- **AI / Limits:** quota overview for connected AI providers. Disabled by default; user-supplied API keys are encrypted locally with Windows DPAPI.
- **Live Activities & Notifications:** live cards for timers, browser downloads, system events (battery, Bluetooth, keyboard layout, virtual desktops, volume), and opt-in AI-agent sessions with approval prompts.

<p align="center">
  <img src="assets/04-workspace-system-ai.png" alt="System monitor, AI / Limits, and Ctrl+K quick search" width="100%">
</p>

### Productivity & Utilities

Built-in everyday tools shared seamlessly between the Island and Workspace:

- **Timer, Pomodoro Focus & Stopwatch** synced across both surfaces.
- **Tasks** with priorities, due dates, and filters.
- **Notes** with pinning and instant search.
- **Calendar** with month view, local events, and reminders.
- **Screenshot tool (`Ctrl+Shift+S`):** capture a region, window, or monitor; annotate with arrow, rectangle, ellipse, pen, text, blur, numbering, and eyedropper; run local Windows OCR; export as PNG, JPEG, or WebP.
- **File Shelf, Clipboard History (opt-in, off by default), Quick Shortcuts, Keep Awake, and Clean Links.**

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

Themes apply instantly across the Island, Workspace, Settings, menus, and notifications:

- **Liquid Glass** — native Windows optical glass (`DirectComposition` / `HostBackdropBrush`) with **Dark / Light** palettes, **Clear / Tinted / Frosted** material presets, and **Refined / Soft Glass** optics. Automatically falls back to frosted/matte surfaces under RDP, Power Saver, disabled OS transparency, or limited GPU paths.
- **Dark** — calm monochrome soft-black surfaces.
- **Light** — crisp neutral daylight surfaces.
- Switch between bundled **Geist** and system **Segoe UI** fonts, adjust animation smoothness, respect OS Reduce Motion, and preview the Island live inside Settings.

<p align="center">
  <img src="assets/06-personalization.png" alt="ConsoleXAll visual themes: Liquid Glass, Dark, and Light" width="100%">
</p>

---

## System Requirements

- **OS:** Windows 10 (64-bit, x86_64) or Windows 11 (64-bit, x86_64).
  - Media controls (SMTC) require Windows 10 1809 or newer.
  - Isolated per-app FFT visualizer requires Windows 10 build 20348+ or Windows 11; earlier builds fall back to session peak metering.
- **Runtime:** [Microsoft Visual C++ 2015–2022 Redistributable (x64)](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) (`VCRUNTIME140.dll`), already present on most Windows systems.
- **Administrator privileges:** not required.

> **Compatibility note:** Standalone verification on a clean Windows 10/11 installation without developer tools and Windows SmartScreen reputation checks are still pending.

---

## Download & Getting Started

1. Download `ConsoleXAll-v0.2.0-win-x64.zip` from **[Releases](https://github.com/consolexe-lucifer/ConsoleXAll/releases)** (`v0.2.0` Preview).
2. *(Recommended)* Verify the SHA-256 checksum of `ConsoleXAll.exe` after extraction:
   ```powershell
   Get-FileHash .\ConsoleXAll.exe -Algorithm SHA256
   ```
   Compare the output against `SHA256SUMS.txt` included in the release package.
3. Extract the archive to a permanent folder (for example, `C:\Apps\ConsoleXAll\`).
4. Launch `ConsoleXAll.exe`.

> **About Windows SmartScreen:** The `v0.2.0` executable is currently unsigned (no Authenticode code-signing certificate). Windows Defender SmartScreen may display an unknown-publisher prompt on first launch. Verify the download source and SHA-256 checksum first, then choose **More info → Run anyway**.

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

Settings and local data are stored under `%APPDATA%\ConsoleXAll\`. Autostart with Windows is disabled by default.

---

## Known Limitations

- **Unsigned binary:** `v0.2.0` does not include an Authenticode digital signature yet; SmartScreen warnings may appear on first run.
- **VC++ Runtime dependency:** Dynamically imports `VCRUNTIME140.dll`; clean-install verification on stock Windows 10/11 is pending.
- **Russian-only UI:** The in-app interface is currently in Russian.
- **Track timeline & seeking:** Available only when the active media player exposes timeline properties via Windows SMTC.
- **Audio output device switching:** Opens Windows Sound Settings instead of using undocumented system APIs (`IPolicyConfig`).
- **Liquid Glass fallback:** Falls back to frosted/matte rendering under RDP, Power Saver, disabled transparency, or unsupported GPU paths.
- **Minor empty-state text clipping (logged for the next update):** On an empty calendar day or empty Activities card at compact window widths, the single-line empty-state hint may clip slightly at the right edge; populated cards render normally.

---

## Feedback & Bug Reports

- Found a bug or compatibility issue? Open a **[Bug Report](https://github.com/consolexe-lucifer/ConsoleXAll/issues/new?template=bug_report.yml)**.
- Have a suggestion? Submit a **[Feature Request](https://github.com/consolexe-lucifer/ConsoleXAll/issues/new?template=feature_request.yml)**.
- Need to report a security vulnerability? See **[SECURITY.md](SECURITY.md)**.

---

## License & Third-Party Components

ConsoleXAll is distributed under the **[MIT License](LICENSE)**.

ConsoleXAll bundles open-source Rust crates and the **Geist** font family (SIL Open Font License 1.1). Full copyright notices and third-party license texts are documented in **[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)** and included in every release archive.
