# Player and migration guide

This guide covers EDF6 Mod Platform 1.2.1.

## Install and start EDF6

1. Close EDF6.
2. Save a copy of the current loader files, `EDF6ML.ini` if present, your `Mods` tree and your game save data. Keep the existing slot and weapon registries, including backups.
3. If migrating from legacy MPPP, move `mppp.dll` and any `mppp_safe*.dll` out of the active game/plugin directories. Move standalone HAKKEN runtime DLLs out of those directories as well. Keep authored EWC/EMPC data for the input adapters.
4. From the same 1.2.1 release, copy `winmm.dll` to the game root, `Patcher.dll` to `Mods/Plugins/` and `EDF6MLCore.dll` to `Mods/.edf6ml/`.
5. Launch through Steam with the normal Full profile. Leave `SessionV3Experimental` off for single-PC use.

To roll back, close the game and restore the backed-up loader files and matching Mod Platform state. Keep a separate copy of saves made during testing before restoring an older save.

Download the [Windows x64 ZIP](https://github.com/BarteY-repos/EDF6-Mod-Platform/releases/tag/v1.2.1) or [build from source](Build-and-Contribute). Extract the release ZIP into the game directory preserving the folder structure. Source files are for building. Start the game normally through Steam.

## Mod locations

| Content | Location |
| --- | --- |
| Loose files | Game-relative paths under `Mods/` |
| Legacy text patches | `Mods/Patches/` |
| Legacy global plugins | `Mods/Plugins/` and supported ASI locations |
| Folder packages and `.edf6mod` archives | `Mods/Packages/` |
| MissionBundles | `Mods/MissionBundles/<bundle>/bundle.json` |

If dependency or semantic conflicts appear at startup, resolve them before proceeding. Removing a custom weapon with a pinned ordinal may block startup. Restore the missing weapon and preserve the registry so saves keep their expected references.

## Troubleshooting

`EDF6ModLoader.log` starts with the platform version, the commit and the SHA-256 of the three loaded DLLs. Include these lines in a bug report.

Check `EDF6ModLoader.log`, `Patcher.log` and, when present, `Mods/.edf6ml/state/CORE_LAST_ERROR.txt`. A preflight rejection can leave EDF6 running with the stack inactive. A required bundle plugin that fails initialization after startup mutation begins causes EDF6 to exit.

See the [authoring reference](Authoring-Reference) for package and bundle metadata, and the [release notes](https://github.com/BarteY-repos/EDF6-Mod-Platform/releases/tag/v1.2.1) for the in-game verification status.

## Updating, disabling and removing mods

Close EDF6 before changing files. Move a loose mod, package or bundle out of the installation to disable it, keeping dependencies and saves in mind. Restart EDF6 after changes. Keep stable package and bundle IDs when updating and preserve durable slot and weapon registries. See [Configuration and Recovery](Configuration-and-Recovery) for package overrides, startup conflicts and rollback.

## Multiplayer

Players using a custom pack should install matching MissionBundle content, versions and dependencies. Local MissionPack numbers can differ. Keep custom sessions among known peers, stop if the mission or pack differs, and avoid using new multiplayer saves to diagnose a mismatch. Session V3 defaults off, and two-PC verification for 1.2.1 is pending.
