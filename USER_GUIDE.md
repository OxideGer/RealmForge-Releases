# RealmForge user guide (1.0.0)

RealmForge takes you from an empty Windows PC to a running WoW server. Open **Quick Install**: it shows every stage,
detects what is already done and leads you to the next one. Each stage has its own page:

1. **System check** - shows whether the PC is suited (advisory).
2. **Dependencies** - detects Git, CMake, Visual Studio C++ Build Tools, Boost, OpenSSL, MySQL, Ninja and installs
   missing ones through winget after you confirm. Some installers show their own Windows dialogs.
3. **Source & Modules** - downloads the project with git and lets you choose modules.
4. **Build Center** - compiles the server programs (the first build takes a while).
5. **Game Client** - checks your client and extracts dbc, maps, vmaps and mmaps (ForeverCore: about 11 minutes,
   TortoiseBots: about 45 minutes for the mmaps).
6. **Database** - sets up a private MySQL server only for this project, with generated passwords.
7. **Server** - writes the configs, creates the login certificate (Windows asks you to trust it), sets the login address
   in the hosts file (asks for administrator rights once) and starts/stops the servers. The first start applies all
   database updates and can take several minutes. TortoiseBots needs no certificate and no hosts entry.

Maintenance:
- **Update Center** - checks the source for new commits and updates safely: build next to the running server, stop,
  full backup, new programs, merged configs (your values stay), start; if the server does not start, everything is
  restored from that backup automatically.
- **Backup & Restore** - verified full backups (databases, configs, certificate, programs) and restore with a preview.
- **Server Manager** - installs the matching Server Manager edition from a ZIP you have and links it to your server.
- **Diagnostics** - read-only checks with explanations and a support report you review before sharing.

Accounts: create them in the worldserver console window, e.g. `bnetaccount create <email> <password>`
(see the Server page).
