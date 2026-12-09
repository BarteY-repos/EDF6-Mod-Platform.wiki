# Build and contribute

## Build on Windows

Use Windows x64, PowerShell 5.1 or later, and Zig 0.14.1 (the verified toolchain). Clone or download the [source](https://github.com/BarteY-repos/EDF6-Mod-Platform), then run BUILD_MOD_PLATFORM.cmd or run the following in PowerShell from the repository root.

```powershell
.\BUILD.ps1 -Target ModPlatform
```

If needed set EDF6_ZIG to the full executable path. The build writes the three DLLs under OUTPUT_MOD_PLATFORM and leaves the game directory alone. See [Player guide](Player-Guide) for installation and rollback.

## Change the platform

Work on a branch. Core preparation and composition live in SRC/ModPlatform/core. Startup, plugin loading, Patcher, and session integration live in SRC/ModPlatform/runtime. Start with the narrowest relevant source file. Rebuild, then test the change with a backed-up mod stack. For routing or mod changes, check an unchanged relaunch and a launch after changing the mod set. For lobby changes, record the game version, pack IDs and outcome on both peers.

Submit the change with a reproduction, expected behavior, observed result and relevant log excerpts. Leave binaries, generated caches, saves and personal paths out of commits. Check [LICENSE and credits](https://github.com/BarteY-repos/EDF6-Mod-Platform#license-and-credits) before contributing third-party material.
