# Updating and Uninstalling

[[Back up saves first|Save-Backups]]. Fully close the game before file changes.

## Loader

Update: extract the new loader and run Install.ps1. Existing preferences and addon files are retained.

Remove: run Uninstall.ps1. The verified original startup file is restored. Addon folders and saves are retained but mods no longer load. If hashes/builds conflict, follow the installer message; do not force an old backup over a new build.

## Addons

Update: back up the specific addon folder outside mods, then replace it with the new version. Keep mods/loader.json.

Remove Mower Display: delete only mods/deck-monitor while the game is closed.

Remove RC Controller Display: delete only mods/rc-controller-screen while the game is closed.

To disable without removing files, use the main-menu Mods switch and restart. Uninstallation does not reverse already-saved changes.
