<div align="center">

<img src="apps/rustcord/assets/rustcord.svg" width="88" alt="RustCord">

# RustCord for Windows

**Community Edition · x64 & Arm64**

Share stream audio with a shortcut, keep profiles in sync and use less memory when browsing media.

**[Download the community build](../../releases)** · [Installation](#installation) · [What's changed](#whats-changed) · [Builds and tests](../../actions/workflows/windows.yml)

</div>

> [!WARNING]
> This is an unofficial third-party client. Using it can put your Discord account at risk of suspension.
> The Windows installers are unsigned. Check the release and checksum before running an installer.

## Installation

Requires Windows 10 version 1903 or later, or Windows 11. No administrator rights are needed.

1. In Windows, open **Settings → System → About** and check **System type**.
2. Open [Community releases](../../releases) and expand **Assets** under the newest `community-*` release. Choose the installer below and download its matching `.sha256` file.
3. [Check the download](#check-the-download), quit any running copy of RustCord, then run the installer. An existing installation can be updated in place.
4. Open **RustCord → Settings → About**. Turn off **Update automatically** and **Announce new versions** to stay on the community build. The built-in updater follows a different release channel.

| System type | Installer for the 0.4.61 community build |
| --- | --- |
| x64-based processor, including Intel and AMD | `RustCordSetup-0.4.61.exe` |
| ARM-based processor, including Snapdragon | `RustCordSetup-0.4.61-arm64.exe` |

The **Source code** archives contain the Rust project. Choose an **.exe** to install the app.

## What's changed

Three weeks of everyday use exposed issues that a quick launch could miss. This Windows edition focuses on what happens after you start a stream, switch channels or scroll through a busy chat.

### Share sound without leaving the game

A Windows 10 audio check could reject a working stream. Apps opened from RustCord could also be mistaken for internal helpers and left out of the mix. This build corrects both capture paths.

Open **Settings → System → Custom Keybinds**, find **Share Stream Audio** and record a shortcut. Use it during a stream to switch shared sound on or off without changing your microphone.

### Keep profiles consistent

A delayed response could bring back an old name or avatar. Loaded chats, direct messages, member lists and profile cards now follow recent changes. Webhook messages keep their own names and pictures.

### Leave fewer images in memory

The client releases stale GIF previews and limits how many off-screen textures it keeps. Large image attachments can stay on disk until you send them, so preparing an upload needs less memory.

### See server details at a glance

Invitations, server profiles and tooltips show server badges. Chat spacing, theme colours, menus and controls have also been adjusted.

## Check the download

Open PowerShell in the folder containing the installer and its checksum. For Arm64, change the filename on the first line to the Arm64 installer name.

```powershell
$file = 'RustCordSetup-0.4.61.exe'
$expected = (Get-Content -LiteralPath "$file.sha256" -ErrorAction Stop -Raw).Trim().Split(' ')[0]
$actual = (Get-FileHash -LiteralPath $file -Algorithm SHA256 -ErrorAction Stop).Hash
if ($actual -ne $expected) { throw 'Checksum mismatch. Do not run this installer.' }
'Checksum matches.'
```

A matching checksum confirms the file matches the release asset. It does not verify the publisher.

## Updates and build status

For updates, download the latest installer from [this repository's releases](../../releases) and run it over your existing installation. Check the **community tag** when comparing builds. The version shown inside the app can be the same across community revisions.

[Windows build history](../../actions/workflows/windows.yml) shows the installer checks and automated tests for each architecture. Publication requires both architectures to pass.

**Known gaps.** Names can lag in Inbox → Unreads and newly loaded forum previews. Live Discord stream audio, badge placement and the Light, Ash and Onyx themes still need manual verification.

## Licence

[PolyForm Noncommercial 1.0.0](LICENSE) · [Third-party notices](THIRD_PARTY_NOTICES.md) · [Voice component notices](crates/voice/NOTICE.md)

Required Notice: Copyright (c) 2026 VRonGitHub (https://github.com/VRonGitHub/RustCord)
