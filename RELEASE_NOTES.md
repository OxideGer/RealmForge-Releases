# RealmForge 1.1.0 - release notes

**Build Your Core. Shape Your World.** From an empty PC to your own private server, guided step by step.

## New in 1.1.0
- New project **dev-ForeverCore**: the ForeverCore beta server by Tempritscher (OxideGer), with all 14 modules to choose from. New features arrive there first.
- Modules can depend on each other: the Source page names the missing module instead of letting CMake stop, and a project can start with its modules ticked.
- Database setup can import several files into one database and creates the bots' `playerbot` database for dev-ForeverCore.
- Settings folder `worldserver.conf.d`: the settings of every built module are activated once (never overwritten), and backup, restore and update include the folder.
- Fixed: a finished build could look unfinished for up to 15 minutes, because idle MSBuild processes kept its output open.
- Private database servers run without a binary log: smaller data folder, and triggers can be imported by the server account.

## Highlights
- Four projects: ForeverCore, TortoiseBots, TortoiseBots Forever and dev-ForeverCore, the beta server by Tempritscher
  (OxideGer) with all modules to choose from.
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
- dev-ForeverCore: fresh download, build with all 14 modules, five databases, two server starts with bots online.
- TortoiseBots Forever: build, database, server start with a bot spawned.
- TortoiseBots: build, database, data extraction, server start and stop.

202 automated tests: 195 run in the default suite, 7 are opt-in because they need a network, a database or real servers.

## Not tested or missing
Tests on a clean Windows installation, game login with a client, a fully automatic one-click run, scheduled backups and
code signing. Translations other than English and German are not reviewed by native speakers.
Game login on dev-ForeverCore and the Update Center for that project are not tested either.
Full list: [known issues](KNOWN_ISSUES.md).
