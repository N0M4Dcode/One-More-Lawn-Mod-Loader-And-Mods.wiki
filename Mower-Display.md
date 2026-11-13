# Mower Display

![Mower Display](https://raw.githubusercontent.com/N0M4Dcode/One-More-Lawn-Mod-Loader-And-Mods/main/mower-display.png)

**Live deck cameras and useful mowing information on a screen mounted to your mower.**

## Features

- Two live deck-side camera feeds with alignment guides.
- Works on the current standard tractor and zero-turn models.
- Zero-turn screen attaches to the front chassis rail.
- Vertical fuel and clipping-bag gauges with ten segments each.
- Live lawn coverage, blade height in centimetres, care percentage and radio track title.
- Blade-height lock with a padlock status icon.
- Screen switches off with the engine and returns when the mower starts, unless manually disabled.
- Feed resolution, anti-aliasing and refresh rate follow graphics settings.

## Bag-full warning

At **80%**, the bag segments turn orange. At **90%**, they turn red. At **100%**, they flash red with a BAG FULL warning and a repeating alarm: **4 seconds buzzing, 1 second silent**.

The alarm uses the game's SFX volume. It stops when the bag is emptied, the game is paused, you leave the mower, the engine stops, or the display is turned off.

## Controls

- **F6:** lock/unlock blade height. Prevents raising or lowering the deck; it does not stop the blades spinning.
- **F8:** toggle display power.
- **F9:** toggle alignment guides.

The height lock starts unlocked when the mod loads. The display is hidden in VR pending a dedicated mount.

**Leaderboard note:** this addon marks the modified run as a test run, which may affect leaderboard eligibility.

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
5. Check the final path: **One More Lawn/mods/deck-monitor/mod.json**. Avoid accidentally creating a mods/mods folder.
6. Launch the game through Steam. Open **Mods** on the main menu and enable **Mower Display** if needed. Restart after changing the switch.

Do not copy the whole extracted package into mods. The supplied mods folder already contains the correctly named addon folder. Do not overwrite loader.json when installing an addon.

## Updating

1. Close the game and back up your saves.
2. Copy your existing **mods/deck-monitor** folder somewhere outside mods as a backup.
3. Replace that addon folder with the version from the new download.
4. Leave your other mods and **mods/loader.json** alone. Restart the game.

## Disable or uninstall

To disable temporarily, switch **Mower Display** off in the Mods menu and restart.

To remove completely:

1. Fully close One More Lawn.
2. Delete only **mods/deck-monitor** from the game folder.
3. Launch normally through Steam.

Keep OML Mod Loader installed if you use other mods. Removing this addon does not delete your saves or restore earlier save data.

## Compatibility and support

This is an unofficial community alpha for the Windows Steam edition. Install manually into the game folder; these instructions use manual installation, not Vortex or Steam Workshop. Game updates can change compatibility. Only install mods from sources you trust.

Normal Steam launch is supported. Multiplayer, achievements and cloud-save behaviour have not been independently verified. If a mod fails to load, check **mods/loader.log** and include your game version, mod version, other installed mods and a description of the problem in your report. Do not post your saves or personal information publicly.
