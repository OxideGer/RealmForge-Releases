<div align="center">

<img src="images/icon-256.png" alt="RealmForge icon" width="128" height="128">

# RealmForge

**Build Your Core. Shape Your World.**

A Windows desktop app that takes you from an empty PC to a running private WoW server:
dependencies, source code, build, game data, database, configuration and first start, guided step by step.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20x64-0078D6)
![Version](https://img.shields.io/badge/version-1.1.0-E9B95C)
![License](https://img.shields.io/badge/license-freeware-blue)
![Languages](https://img.shields.io/badge/UI-30%20languages-4CAF50)

</div>

<p align="center">
  <img src="images/screenshot-quick-install.png" alt="Quick Install: all stages of a server installation in one list" width="900">
</p>

**[⬇ Download RealmForge 1.1.0](https://github.com/OxideGer/RealmForge-Releases/releases/tag/v1.1.0)**

> **Note.** Planned features are marked as *planned* in the app. See the [known issues](KNOWN_ISSUES.md) before you start.

---

## Why RealmForge?

Setting up a TrinityCore- or MaNGOS-based server on Windows means a long list of manual steps: the right Visual Studio
workload, CMake, Boost, OpenSSL and MySQL versions, a git checkout at the correct branch, a multi-hour build, map
extraction, database import, config files, certificates and a hosts entry. One wrong version and the build fails with
an error that is hard to read.

RealmForge does these steps for you, checks the result of each one, and tells you clearly what is
missing. It is honest about what it does: values it has not verified are marked as unverified, nothing runs with
administrator rights unless Windows asks you for a single operation, and the server listens on `127.0.0.1` only.

## Supported projects

| Project | Client | Verified against |
|---|---|---|
| **ForeverCore**: TrinityCore-based server for the WoW Forever client, with the optional PlayerbotV2 (ForeverBots) module | Classic 1.60.1 (build 70938) | [Karrz1/ForeverCore](https://github.com/Karrz1/ForeverCore), branch `forever` |
| **TortoiseBotsForever**: TortoiseBots player bots ported to ForeverCore, built as a module of the `forever` branch | Classic 1.60.1 (build 70938) | [TortoiseBotsForever](https://gitlab.com/tortoisebots/TortoiseBotsForever), branch `dev` |
| **TortoiseBots**: player bots module for the Tortoise WoW core, built into it as a static module | 1.18.1 (build 7272) | [TortoiseBots](https://gitlab.com/tortoisebots/TortoiseBots), branch `main` |
| **dev-ForeverCore**: beta server by Tempritscher (OxideGer), ForeverCore with 14 modules to choose from (bots, Dungeon Ascension, Massive Battlegrounds, Black Market and more). It can change at any time | Classic 1.60.1 (build 71542) | [OxideGer/ForeverCore](https://github.com/OxideGer/ForeverCore/tree/dev-ForeverCore), branch `dev-ForeverCore` |

Each project is described by a versioned profile in `ProjectProfiles`, pinned to the commit it was
verified against.

<p align="center">
  <img src="images/screenshot-projects.png" alt="Project profiles with verified commits" width="900">
</p>

## Features

### Guided installation
- **Quick Install**: the whole installation as one list of 11 stages. RealmForge detects from disk which stages are
  already done, so you can stop and resume at any time, even after a restart.
- **System Check**: detects OS, CPU, RAM, GPU and drives and compares them with the requirements for hosting, playing
  and compiling. It only advises and never blocks you.
- **Local Hosting Calculator**: estimates RAM and disk needs for your setup.

### Dependencies and source
- Detects Git, CMake, Ninja, Visual Studio C++ build tools, Boost, OpenSSL, MySQL and more, in the versions each
  project needs, and installs or updates them through **winget**.
- Clones the project with git at the right branch, tag or commit, protects local changes, warns about forks and checks
  module and branch compatibility.

### Build Center
- Configures and builds with CMake while you watch live counters for files, warnings, errors, CPU and RAM.
- Explains common build errors and validates the finished binaries.

### Database, game data and server
- **Database**: sets up a private, managed MySQL instance with its own user and databases. Downloads are checked with
  SHA-256, and data is imported only into empty databases. Passwords are stored with Windows DPAPI.
- **Game Client**: finds your own legal client, checks its build and extracts dbc, maps, vmaps and mmaps, with
  resume support.
- **Server**: writes the required config values, creates a name-constrained login certificate, adds the hosts entry
  with a single elevation prompt, and starts `bnetserver` and `worldserver` in their own console windows.

### Maintenance
- **Update Center**: fast-forward pulls with a separate staging build, so the running server stays untouched until the
  new build is ready.
- **Backup & Restore**: verified backups (database dump, files and a SHA-256 manifest), retention that always keeps the
  last good backup, and restore with a preview.
- **Diagnostics**: read-only checks for RAM, disk, dependencies, build, configs, game data, database, port conflicts
  and known server-log messages. Each finding comes with an explanation and a button that opens the page where you
  can fix it.
- **Server Manager integration**: installs the matching Server Manager edition from a ZIP you download from the [Server Manager page](https://github.com/OxideGer/ServerManager-Releases) (verified by hash) and
  links it to your server.

### 30 languages
The interface is available in English, German, French, Spanish, Portuguese (PT/BR), Italian, Dutch, Polish, Russian,
Ukrainian, Turkish, Chinese (Simplified/Traditional), Japanese, Korean, Arabic (right-to-left), Hindi, Indonesian,
Vietnamese, Thai, Czech, Slovak, Hungarian, Romanian, Greek, Swedish, Danish, Norwegian and Finnish. The language
can be switched while the app is running. English and German are maintained by hand; the other languages are
machine-assisted and not yet reviewed by native speakers.

## Installation

**Requirements**
- Windows 10 (1809) or Windows 11, 64-bit. You do not need to install .NET, because it is bundled.
- About **45 GB** of free disk space per ForeverCore server. An SSD is recommended.
- **16 GB RAM** or more is recommended.
- Internet access, and your own "legal" game client.

**Install**
1. Download the setup or the portable ZIP from the [release page](https://github.com/OxideGer/RealmForge-Releases/releases/tag/v1.1.0) and check it against the SHA256SUMS file:
   ```powershell
   Get-FileHash RealmForge-1.1.0-win-x64-setup.exe
   ```
2. Run the setup. It installs for your user only and needs no administrator rights. You can also unzip the portable
   edition anywhere and start `RealmForge.App.exe`.
3. Open **Quick Install**, choose a project and follow the stages.

RealmForge is not code-signed yet, so Windows SmartScreen may show a warning.

More: [Install](INSTALL.md) · [User Guide](USER_GUIDE.md) ·
[Troubleshooting](TROUBLESHOOTING.md) · [Release Notes](RELEASE_NOTES.md)

## Security and privacy

- **No telemetry.** RealmForge sends nothing about you or your PC anywhere.
- **No administrator rights** for the app itself. Single operations (an installer, the hosts entry, trusting the
  certificate) ask Windows for elevation, and you confirm each one.
- **Local only.** The servers bind to `127.0.0.1`; nothing is opened to your network or the internet.
- **Secrets stay secret.** Database passwords are encrypted with DPAPI and never written to logs.
- **Processes are started safely** with argument lists, never through a shell string.

## Help and downloads

- Download only from the [releases of this page](https://github.com/OxideGer/RealmForge-Releases/releases/tag/v1.1.0) and compare the file with the SHA256SUMS file.
- If your antivirus reports a file, do not run it. Tell us the file name and the name of the detection on Discord.
- Questions and feedback: [ForeverCore Discord](https://discord.gg/vXBKZTMGVr)
- Like the app? [Buy me a coffee](https://www.paypal.com/paypalme/tempritscher/1) ☕

More apps: [ForeverLan](https://github.com/OxideGer/ForeverLan-Releases) · [Server Manager](https://github.com/OxideGer/ServerManager-Releases)

## License

RealmForge is freeware: free to use, not open source. See the [license](LICENSE.txt).
The server projects, tools and game clients it installs keep their own licenses. RealmForge does not ship or download
any game client; you need your own legal copy. World of Warcraft is a trademark of Blizzard Entertainment, Inc.
RealmForge is not affiliated with or endorsed by Blizzard Entertainment.

This repository holds downloads and documentation. The source code is not public. "Source code" on the release page only contains these pages.
