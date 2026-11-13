# RC Controller Display

![RC Controller Display](https://raw.githubusercontent.com/N0M4Dcode/One-More-Lawn-Mod-Loader-And-Mods/main/rc-controller-display.png)

**A larger, more readable live camera screen on your handheld RC mower controller.**

## Features

- Enlarges the existing controller screen with a mounted 4:3 display.
- Uses the game's native RC camera feed.
- Resolution, anti-aliasing and refresh rate follow graphics settings.
- Keeps the existing RC controls; no additional key bindings.

## Battery behaviour

This mod does not change battery drain. The game's RC battery lasts approximately **21 minutes at full throttle**, or **18 minutes with the blade running**. Switching RC power off recharges an empty battery in approximately **3 minutes 20 seconds**. Actual runtime depends on throttle and usage.

## Requirements

- One More Lawn, Windows Steam edition, on a compatible build.
- **OML Mod Loader 0.2.0** installed first. Download it separately from this repository’s Releases page.

## Back up your saves before using mods

Mods run in your normal game session and can affect save data. **Make a backup before your first modded launch and before updating mods.**

1. Fully close One More Lawn.
2. Press **Windows + R**, paste **%APPDATA%**, and press Enter.
3. Copy the entire **One More Lawn** folder to a safe location outside the original folder, such as Documents/One More Lawn Backups.
4. Give the copy a dated name, for example **One More Lawn - before mods - YYYY-MM-DD**. Keep it until you are happy with your modded saves.

The default Windows data folder is **%APPDATA%\One More Lawn**. Copy the entire folder, not just individual files: it contains the game's local profile data, saves and settings. If you deliberately use a custom data-folder override, back up that location instead.

**Uninstalling a mod does not undo changes already saved during a modded session.** To return to your backup, close the game, disable/remove the relevant mods, keep a separate copy of your current data folder, and restore the backed-up One More Lawn folder to %APPDATA%.

## Installation

1. Back up your saves and fully close the game.
2. Install OML Mod Loader if you have not already done so.
3. In Steam, right-click One More Lawn and choose **Manage > Browse local files**.
4. Extract this mod ZIP. Copy its **mods** folder into the game folder containing OneMoreLawn.exe. Merge folders when asked.
5. Check the final path: **One More Lawn/mods/rc-controller-screen/mod.json**. Avoid accidentally creating a mods/mods folder.
6. Launch the game through Steam. Open **Mods** on the main menu and enable **RC Controller Display** if needed. Restart after changing the switch.

Do not copy the whole extracted package into mods. The supplied mods folder already contains the correctly named addon folder. Do not overwrite loader.json when installing an addon.

## Updating

1. Close the game and back up your saves.
2. Copy your existing **mods/rc-controller-screen** folder somewhere outside mods as a backup.
3. Replace that addon folder with the version from the new download.
4. Leave your other mods and **mods/loader.json** alone. Restart the game.

## Disable or uninstall

To disable temporarily, switch **RC Controller Display** off in the Mods menu and restart.

To remove completely:

1. Fully close One More Lawn.
2. Delete only **mods/rc-controller-screen** from the game folder.
3. Launch normally through Steam.

Keep OML Mod Loader installed if you use other mods. Removing this addon does not delete your saves or restore earlier save data.

## Compatibility and support

This is an unofficial community alpha for the Windows Steam edition. Install manually into the game folder; these instructions use manual installation, not Vortex or Steam Workshop. Game updates can change compatibility. Only install mods from sources you trust.

Normal Steam launch is supported. Multiplayer, achievements and cloud-save behaviour have not been independently verified. If a mod fails to load, check **mods/loader.log** and include your game version, mod version, other installed mods and a description of the problem in your report. Do not post your saves or personal information publicly.
