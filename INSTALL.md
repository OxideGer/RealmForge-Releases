# Installing RealmForge 1.1.0

## Requirements
- Windows 10 (1809) or Windows 11, 64-bit. No .NET installation needed (it is bundled).
- Disk space for one ForeverCore server, measured on the test PC: source 5 GB, build 7 GB, update staging build 7 GB,
  game data 3.4 GB, databases 6.4 GB, about 1 GB per backup (5 kept by default) - plan for 45 GB or more; an SSD is recommended.
- 16 GB RAM or more is recommended; the loaded worldserver uses about 6 GB.
- Internet access for downloading tools and source code.
- Your own legal game client (for extracting game data).

## Installer
1. Check the download: `Get-FileHash RealmForge-1.1.0-win-x64-setup.exe` must match the line in
   `RealmForge-1.1.0-win-x64-SHA256SUMS.txt`.
2. Run the setup. It installs for your user only (`%LOCALAPPDATA%\Programs\RealmForge`) and does not need
   administrator rights. Windows SmartScreen may warn because RealmForge is not code-signed.

## Portable edition
Unzip `RealmForge-1.1.0-win-x64-portable.zip` anywhere and start `RealmForge.App.exe`.
Settings, logs and stored passwords still go to `%LOCALAPPDATA%\RealmForge`.

## Uninstall
Use "Apps" in Windows settings. This removes the program only. Your settings (`%LOCALAPPDATA%\RealmForge`), server
folders, databases and backups stay; delete them yourself if you no longer need them.

RealmForge has no remove button for these yet; remove them by hand if you no longer run the server:
- Login certificate: `certmgr.msc` → Trusted Root Certification Authorities → Certificates → "RealmForge Local CA" → Delete.
- Login address: in `C:\Windows\System32\drivers\etc\hosts` (as administrator) delete the line ending in `# RealmForge`.
