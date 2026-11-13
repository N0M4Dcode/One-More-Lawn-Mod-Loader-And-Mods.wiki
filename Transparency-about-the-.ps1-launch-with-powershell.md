### What does the PowerShell installer do?

The scripts are readable text. You can open them in Notepad before running them.

**Install.ps1** starts the installer, which:

- Finds your One More Lawn Steam installation or asks you to select its folder.
- Checks the game's `main.js` against the supported version before making changes.
- Backs up the original file to `resources/app/oml-mod-loader-backup/main.original.js`.
- Adds startup and settings-request hooks to `main.js` so the loader and Mods menu can work.
- Copies `oml-mod-loader.cjs` and `oml-mod-menu.js` into `resources/app`.
- Creates the `mods` folder and default configuration when needed.
- Records installation details and file hashes for verification and removal.

It does **not** download or run remote code, install background services, change your PowerShell execution policy, or modify `game.pak`, the game executable, Steam ownership checks, or your save files.

The **mods themselves** run inside the game and can affect gameplay and saves. Back up your saves before using them.

**Uninstall.ps1** checks the installed startup file and original backup, restores the original `main.js`, and removes unchanged loader/menu files. Your mods, preferences, saves and backups remain.

If the game files have changed or the build is unsupported, the installer/uninstaller refuses to overwrite conflicting files.

Administrator access is only needed if Windows prevents writing to your Steam installation folder.