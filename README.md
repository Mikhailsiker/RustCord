<div align="center">

<img src="apps/rustcord/assets/rustcord.svg" width="92" alt="RustCord">

# RustCord for Windows

**Community Edition · Native Windows x64 & Arm64**

[![Latest Release](https://img.shields.io/github/v/release/Mikhailsiker/RustCord?label=Community%20Release&color=5865F2)](https://github.com/Mikhailsiker/RustCord/releases/latest)
[![Windows Build](https://img.shields.io/github/actions/workflow/status/Mikhailsiker/RustCord/windows.yml?branch=main&label=Windows%20Build%20%26%20Tests)](https://github.com/Mikhailsiker/RustCord/actions/workflows/windows.yml)
[![Platform](https://img.shields.io/badge/Windows-x64%20%7C%20Arm64-0078D6)](#installation)
[![License](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-lightgrey)](LICENSE)

A battle-tested Windows community build focused on reliable stream audio, live profile syncing, lower media memory usage, and daily-driver UI polish.

**[Download Latest (v0.4.61-1)](https://github.com/Mikhailsiker/RustCord/releases/latest)** · [Installation](#installation) · [What's Fixed](#whats-fixed) · [Verify SHA-256](#verify-the-download) · [Build Status](https://github.com/Mikhailsiker/RustCord/actions/workflows/windows.yml)

</div>

> [!WARNING]
> This is an unofficial third-party Discord client. Using third-party clients can put your Discord account at risk of suspension.
> Installers are built automatically via GitHub Actions and are unsigned. Always verify the SHA-256 checksum before running an installer.

---

## Why This Community Edition Exists

Three weeks of heavy daily use on Windows exposed real-world bugs that a quick smoke test never catches—broken stream audio capture on Windows 10, stale profile data snapping back over fresh changes, memory creeping up as GIFs and images accumulate, and missing visual polish.

Instead of waiting for upstream fixes, every issue encountered in day-to-day use was diagnosed, fixed in code, and validated with automated **x64** and **Arm64** builds and tests on GitHub Actions.

---

## Direct Downloads (`community-0.4.61-1`)

| Windows Architecture | Installer | Checksum |
| --- | --- | --- |
| **x64** (Intel / AMD) | [RustCordSetup-0.4.61.exe](https://github.com/Mikhailsiker/RustCord/releases/download/community-0.4.61-1/RustCordSetup-0.4.61.exe) | [RustCordSetup-0.4.61.exe.sha256](https://github.com/Mikhailsiker/RustCord/releases/download/community-0.4.61-1/RustCordSetup-0.4.61.exe.sha256) |
| **Arm64** (Snapdragon / Windows on Arm) | [RustCordSetup-0.4.61-arm64.exe](https://github.com/Mikhailsiker/RustCord/releases/download/community-0.4.61-1/RustCordSetup-0.4.61-arm64.exe) | [RustCordSetup-0.4.61-arm64.exe.sha256](https://github.com/Mikhailsiker/RustCord/releases/download/community-0.4.61-1/RustCordSetup-0.4.61-arm64.exe.sha256) |

> Need all assets? Visit the [Releases page](https://github.com/Mikhailsiker/RustCord/releases). Choose an `.exe` installer—the **Source code** archives are only for compiling from source.

---

## Installation

Requires **Windows 10 (1903+)** or **Windows 11**. No administrator privileges are required.

1. Check your architecture in **Windows Settings → System → About → System type**.
2. Download the matching `.exe` installer and its `.sha256` file from the table above.
3. [Verify the SHA-256 checksum](#verify-the-download), close any running RustCord instance, and run the installer (existing installations update in place).
4. In **RustCord → Settings → About**, disable **Update automatically** and **Announce new versions** so the built-in updater does not switch you back to the upstream channel.

---

## What's Fixed

### 1. Stream Audio Capture & Live Toggle Shortcut
- Fixed a Windows 10 audio capture check that could reject valid streams.
- Fixed an issue where applications launched from RustCord were misclassified as internal helper processes and dropped from shared stream audio.
- Added a dedicated **Share Stream Audio** keybind (**Settings → System → Custom Keybinds**) to toggle stream audio on/off mid-stream without touching your microphone.

### 2. Instant Profile & Avatar Synchronization
- Fixed race conditions where delayed responses could overwrite updated usernames or avatars with stale data.
- Loaded channels, DMs, member lists, and profile cards now reflect profile changes immediately while preserving custom webhook names and avatars.

### 3. Lower Media & GIF Memory Usage
- Stale GIF previews are actively released instead of lingering in memory.
- Off-screen texture retention is capped to keep memory flat when scrolling media-heavy channels.
- Large image attachments remain on disk until sent, reducing memory spikes while preparing uploads.

### 4. Server Badges & UI Polish
- Added server badge display on invites, server profiles, and tooltips.
- Refined chat spacing, theme colors, menus, and interactive controls.

---

## Verify the Download

Run this in PowerShell inside the folder containing both the installer and its `.sha256` file (change the filename on line 1 for Arm64):

```powershell
$file = 'RustCordSetup-0.4.61.exe'
$expected = (Get-Content -LiteralPath "$file.sha256" -ErrorAction Stop -Raw).Trim().Split(' ')[0]
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256 -ErrorAction Stop).Hash
if ($actual -ne $expected) { throw 'Checksum mismatch. Do not run this installer.' }
'Checksum matches.'
```

---

## Updates & CI Verification

- To update, download the newest `community-*` installer from [Releases](https://github.com/Mikhailsiker/RustCord/releases) and run it over your existing installation.
- Every community release is compiled, install-checked, and tested for both **x64** and **Arm64** in [Windows Build & Tests](https://github.com/Mikhailsiker/RustCord/actions/workflows/windows.yml) before publication.

---

## Licence & Attribution

- [PolyForm Noncommercial 1.0.0](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Voice component notices](crates/voice/NOTICE.md)
- Required Notice: Copyright (c) 2026 VRonGitHub (https://github.com/VRonGitHub/RustCord)
