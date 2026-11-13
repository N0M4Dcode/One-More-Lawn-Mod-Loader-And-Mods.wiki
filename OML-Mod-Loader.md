# OML Mod Loader

![OML Mod Loader](https://raw.githubusercontent.com/N0M4Dcode/One-More-Lawn-Mod-Loader-And-Mods/main/oml-mod-loader.png)

**A simple mods-folder loader with an in-game Mods menu for One More Lawn.**

Install the loader once, then add individual mods to your game's mods folder. Enable or disable them from the **Mods** button beside **Options** on the main menu. Changes are saved and take effect after restarting the game.

## Features

- Loads separate community JavaScript mods from the mods folder.
- Main-menu switches for individual mods and a master enable/disable switch.
- Logs ordinary mod-loading errors without stopping other mods from loading.
- Checks the supported game build before installing.
- Backs up the original startup file and includes an uninstall script.
- Does not replace game.pak or the game executable.

**This download contains the loader only. Download Mower Display, RC Controller Display or Shed Wood Shader Fix separately.**

## Requirements

- One More Lawn, Windows Steam edition, on a compatible build.
- Windows PowerShell for the installer.
- No BepInEx or Node.js installation required.

## Back up your saves before using mods

Mods run in your normal game session and can affect save data. **Make a backup before your first modded launch and before updating mods.**

1. Fully close One More Lawn.
2. Press **Windows + R**, paste **%APPDATA%**, and press Enter.
3. Copy the entire **One More Lawn** folder to a safe location outside the original folder, such as Documents/One More Lawn Backups.
4. Give the copy a dated name, for example **One More Lawn - before mods - YYYY-MM-DD**. Keep it until you are happy with your modded saves.

The default Windows data folder is **%APPDATA%\One More Lawn**. Copy the entire folder, not just individual files: it contains the game's local profile data, saves and settings. If you deliberately use a custom data-folder override, back up that location instead.

**Uninstalling a mod does not undo changes already saved during a modded session.** To return to your backup, close the game, disable/remove the relevant mods, keep a separate copy of your current data folder, and restore the backed-up One More Lawn folder to %APPDATA%.

## Installation

1. Back up your saves using the steps above, then keep the game closed.
2. Download and extract the entire loader ZIP to a writable folder. Do not run the installer from inside the ZIP. Keep the payload and mods folders beside the scripts.
3. Right-click **Install.ps1** and choose **Run with PowerShell**. The installer detects your Steam library or asks for the game folder.
4. To locate the game folder, use Steam: **Library > right-click One More Lawn > Manage > Browse local files**. It is the folder containing **OneMoreLawn.exe**.
5. Once installation completes, launch normally through Steam. Look for **Mods** beside Options on the main menu.
6. Install your chosen addons using their own instructions.

If the installer reports access denied for a protected Steam folder, run PowerShell as administrator and invoke Install.ps1 from the extracted package folder. If Windows blocks scripts, use an execution method allowed on your PC; do not disable system-wide protection.

## Enable or disable mods

Open **Mods** on the main menu, change the switches, and restart the game. Settings are stored in **mods/loader.json**. Turning off the master switch stops addons loading but keeps the Mods menu available.

## Updating

1. Close the game and back up your saves.
2. Extract the new loader download and run its Install.ps1.
3. The installer can upgrade an unchanged supported installation. Existing addon files and loader.json preferences are retained. Update addons separately.

If it reports an unsupported build or conflicting edits, stop and check for a compatible release. Do not overwrite a newer game version with an old backup.

## Uninstallation

1. Fully close the game.
2. Run **Uninstall.ps1** from the extracted loader package.
3. The uninstaller verifies the installed file and backup, restores the original main.js, and removes unchanged loader/menu files.
4. Your mods folder, preferences and backups remain, but addons no longer load. You may keep them for later.

The original startup backup is stored at **resources/app/oml-mod-loader-backup/main.original.js**. If Steam has changed the game files since installation, the uninstaller may refuse to overwrite them. Follow its message; do not force an old backup over an updated build.

## Compatibility and support

This is an unofficial community alpha for the Windows Steam edition. Install manually into the game folder; these instructions use manual installation, not Vortex or Steam Workshop. Game updates can change compatibility. Only install mods from sources you trust.

Normal Steam launch is supported. Multiplayer, achievements and cloud-save behaviour have not been independently verified. If a mod fails to load, check **mods/loader.log** and include your game version, mod version, other installed mods and a description of the problem in your report. Do not post your saves or personal information publicly.
