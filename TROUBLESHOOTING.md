# Troubleshooting

Start with **Diagnostics**: it checks dependencies, disk, memory, build, configs, game data, database, ports and the
server logs, explains each problem and opens the page that fixes it.

| Problem | What to do |
|---|---|
| "Port … is used by another program" | Another server (e.g. a second installation) uses the port. Stop it first. |
| Server stops right after start | Diagnostics → log findings; also open `Server.log` / `Bnet.log` via "Open server folder". |
| "could not connect to MySQL" | Database page → start MySQL. |
| "database structure not up to date" | Start the server once more; it applies the updates itself (Updates.EnableDatabases). |
| "game data could not be loaded" | Game Client page → extract again; check that DataDir points to the extracted folder. |
| SSL/certificate error | Server page → create the login certificate again. |
| Update failed | The result text says what happened. After a failed start everything was restored from the pre-update backup. |
| Build fails | Build Center shows the first errors and a hint; the full log is linked there. |
| SmartScreen warning | RealmForge is not code-signed; check the SHA-256 checksum before starting. |

Logs: `%LOCALAPPDATA%\RealmForge\logs`. For help, create a support report (Diagnostics), read it, remove anything you
do not want to share, then send it.
