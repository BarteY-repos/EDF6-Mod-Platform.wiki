# Mod authoring reference

This is the current quick authoring entry point. Parser/source behavior in `SRC/ModPlatform` is authoritative.

## Create and test your first mod

Start with one resource whose in-game effect you can recognize. Put it at its original game-relative path in a folder under Mods/Packages and add the minimal mod.json from [Package and MissionBundle schemas](Package-and-Bundle-Schemas). Launch EDF6, verify the resource in a relevant mission, then close the game. To distribute it, ZIP the contents with mod.json at the archive root and rename the archive with the .edf6mod extension. Test the archive separately from the folder copy.

For a mission mod, start with one authored mission and a donor mode configuration, then add dependencies and shared assets as needed. The [schema reference](Package-and-Bundle-Schemas) describes each field, legacy imports and semantic patch operations. Keep the logical IDs stable when publishing updates.

## Modern package

Recommended package schema remains `edf6mod-package-v3`. Folder packages live under `Mods/Packages/<package>/`; `.edf6mod` is the ZIP distribution form with root-level `mod.json`. Direct-layout resources use game-relative logical paths.

HF5.47 additionally hardened archive namespace handling and source-snapshot content identity; do not rely on filesystem aliasing, temp-name collisions or same-size/same-mtime replacement behavior.

## MissionBundle

Logical bundle format: `edf6-mission-bundle-v1`. Bundles live under `Mods/MissionBundles/<bundle>/`, contain one or more logical packs and may supply overrides, embedded required packages and legacy-import metadata. Physical `MissionPackNN` allocation is local state; logical bundle/pack identity is the portable identity.

Embedded ordinary resources follow MissionBundle scoping rules. Global semantic behavior is separate. HF5.45 made provider-local WEAPONTEXT fallback scope-aware.

### Authored missions and runtime plugins

Use the authored `M...` or `DM...` mission IDs accepted by discovery. For optional pre-mission behavior, supply both `BEFORE.BVM` and `BEFORE.RMPA` in the same authored mission directory. Discovery and PackView staging require the pair together.

A bundle can declare required native plugins through `runtime_plugins`. See [Bundle-owned plugins](Bundle-Plugins) for the manifest, pinning and load order.

## Semantic patches

Semantic patches operate on decoded SGO/DSGO data through the native semantic engine. HF5.47 ensures semantic-patch BOM handling and parse/cache identity use a consistent source snapshot.

## Weapons

Established custom weapon IDs receive stable physical WEAPONTABLE ordinals through `WEAPON_INDEX_REGISTRY.json`. WEAPONTEXT composition follows corresponding WEAPONTABLE identity. Provider reorder/update was runtime-qualified on the HF5.48 parent; HF5.49 still requires runtime requalification.

Removing/disable of an established custom weapon remains intentionally fail-closed if it would retire a pinned ordinal. Do not add automatic compaction or save rewriting without a separately proven tombstone/stand-in design.

## Legacy MML

HF5.49 binds MML parsing and cache identity to the same captured source bytes and uses MML cache V2. Unsupported MML constructs should fail/diagnose rather than be guessed.

## Legacy compatibility

Compatibility exists for loose resources, legacy MissionPack layouts, BlueAmulet-style plugin loading, supported ASI behavior, Patcher text syntax and the implemented MML subset. It is feature-specific, not a guarantee that every historical mod is valid.


## HAKKEN EWC / EMPC compatibility

HF5.49 can consume legacy FevGrave/HAKKEN inputs directly rather than requiring the HAKKEN runtime DLLs. Supported compatibility inputs include `WeaponTableRef`, `WeaponTextTableRef<LANG>` / `WeaponTextRef<LANG>`, `ModeListRef`, `ModeTextRef<LANG>`, safe legacy HAKKEN slot ledgers, and matching HAKKEN `*_DATA.xml` + `PRISTINE XML DATA` pairs for the supported global tables.

The compatibility layer is an **input adapter**. After import, data enters the ordinary EDF6ML provider/MissionBundle/semantic-composition pipeline. Do not install `HAKKEN_BootBuild.dll` or `HAKKEN_PackBuild.dll` alongside EDF6ML; the loader deliberately rejects that double-owner configuration.

Weapon-ledger gaps or retired entries that would require HAKKEN's stand-in/compaction/save-rewrite behavior remain unsupported and fail closed. Restore the missing weapon or migrate from a contiguous state.

For patched-base XML, keep the matching pristine XML copy. EDF6ML computes a strict semantic three-way delta so unrelated current mods can coexist; same-target divergent edits are reported as conflicts instead of last-wins replacement.
