# Bundle-owned native plugins

A MissionBundle can declare a native DLL through the existing `EML6_Load(PluginInfo*)` ABI. The DLL executes at startup and stays resident for the process lifetime, including when a different mission is selected.

## Layout

```
Mods/MissionBundles/edf41/
  bundle.json
  campaign/missions/...
  dlc1/missions/...
  dlc2/missions/...
  shared/     # mission resources as usual; can be declared as embedded_packages
  plugins/
    EDF41Compatibility.dll
```

## `bundle.json` field

Add alongside `packs`:

```json
"runtime_plugins": [
  {
    "path": "plugins/EDF41Compatibility.dll",
    "sha256": "<64 lower-case hex characters of the actual built DLL>",
    "required": true
  }
]
```

`runtime_plugins` is opt-in. Existing bundles without this field do not get plugin execution. No files are copied into global `Mods/Plugins`, and no extra global plugin installation is required. Max 64 entries. Only direct `plugins/*.dll` files are allowed in BOP1. ASI or arbitrary scripts, missing optional DLLs, and undeclared executables inside `shared/` remain blocked. Each required plugin must export supported `EML6_Load` and return a valid `PluginInfo`. Compute the SHA-256 after compiling the plugin and update the manifest; use `Get-FileHash` on Windows. The loader never creates an executable from source.

## When the DLL changes (since 1.2.3)

If a DLL does not match its `sha256`, the loader asks at startup whether to use the new version. **Yes** writes the new checksum into `bundle.json`, leaves the rest of the file alone and starts the game. **No** closes the game and changes nothing. Versions before 1.2.3 stop with `runtime plugin sha256 mismatch`.

This helps while you are building a plugin. Still ship a bundle with the right checksum, so players see the question only when a file really differs. In online play, every player needs the same plugin version.

## Guardrails

- Bundle tree, paths and DLL content validated during core preparation: no link/junction/reparse escape, path traversal, missing/duplicate/unsafe entries or wrong SHA-256.
- New `EDF6ML_MODULE_PLAN_V2` adds `BDL <absolute-path-hex>\t<sha256>` rows for declared plugins; V1 remains valid for other mods. Undeclared embedded plugins continue excluded from module plans.
- Managed plan preflight validates DLL digest, and runtime validates it again immediately before module load. Failure to load/initialize a required DLL rejects bootstrap rather than proceeding with partial enemy support.
- Plugin identity (path + SHA-256) is included in slot-independent selected pack/session content fingerprint for multiplayer parity, independent of local `MissionPackNN` choice.
- Native plugins are **global process code**. Hook and enemy class registrations remain until game exit. Disabling/removing bundle or updating DLL requires full game restart; do not attempt hot-unload or claim per-mission isolation.
- DLL's own dependencies must resolve normally by Windows loading rules; BOP1 does not package or auto-resolve arbitrary private DLL dependency trees.

## Runtime profiles

The diagnostic smoke profiles now route managed modules explicitly:

- `Full`: normal/global legacy modules plus bundle-owned BDL modules;
- `Legacy`: normal/package legacy DLL/ASI only, no BDL;
- `Mission`: BDL only, no dependency on legacy patch-source metadata;
- `Vfs` / `Bootstrap`: no managed plugin execution.

In Full, global legacy modules initialize first, followed by isolated package modules and then bundle-owned DLLs. Preflight rejects duplicate plugin ownership and standalone MPPP before runtime hook activation. Required bundle initialization must complete before hook commit. If initialization fails after mutation begins, EDF6 exits.

For the current qualification boundary, see [Release status](https://github.com/BarteY-repos/EDF6-Mod-Platform/releases/tag/v1.2.3).
