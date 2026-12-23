# RealmForge 1.0.0 - release notes

RealmForge installs, builds, runs and maintains private WoW servers on Windows.

## Highlights
- Three projects: ForeverCore, TortoiseBots Forever and TortoiseBots (with the Tortoise WoW core).
- Quick Install: one guided list of all installation stages; resumes after interruptions.
- System check, resource calculator and dependency manager (detection + winget installs with confirmation).
- Source download with module selection, Build Center (CMake + MSVC/Ninja) with error hints.
- Private database server per project with generated, encrypted passwords.
- Game client check and full game data extraction.
- Server setup: configs, start/stop with readiness checks; for ForeverCore also login certificate and hosts entry.
- Update Center with staging build, pre-update backup and automatic rollback.
- Verified backups and restore; Diagnostics with a redacted support report.
- Server Manager page: installs the matching Server Manager edition from a ZIP you have, checks its SHA-256 (0.4.2 and
  1.0.0 are known), links it to your server and starts it.
- 30 languages; the Windows display language is used at the first start.

## Verified
On one Windows 11 PC, through RealmForge's own services:
- ForeverCore: build, data extraction, database, server start, backup, restore, update, forced rollback.
- TortoiseBots Forever: build, database, server start with a bot spawned.
- TortoiseBots: build, database, data extraction, server start and stop.

192 automated tests: 185 run in the default suite, 7 are opt-in because they need a network, a database or real servers.

## Not yet
Tests on a clean Windows installation, game login with a client, a fully automatic one-click run, scheduled backups and
code signing. Translations other than English and German are not reviewed by native speakers.
Full list: [known issues](KNOWN_ISSUES.md).
