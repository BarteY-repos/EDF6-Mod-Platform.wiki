# Package and MissionBundle schemas

Use the authoring examples with actual game assets you have permission to distribute. For a first mod see the [Authoring reference](Authoring-Reference). For native bundle plugins see [Bundle plugins](Bundle-Plugins).

## `mod.json` v3: field-by-field authoring manual

**Location:** root of `Mods/Packages/<folder>/mod.json`, or the *root of the archive* for `Mods/Packages/<name>.edf6mod`. A folder package may also operate without this file through legacy inference; for a new mod, include it to get stable identity and explicit policy. Minimal working *metadata shape*:

```json
{
  "schema": "edf6mod-package-v3",
  "id": "example.texture-replacement",
  "name": "Example Texture Replacement",
  "version": "1.0.0",
  "layout": "direct",
  "enabled": true,
  "load_order": 100,
  "strict_conflicts": false,
  "dependencies": [],
  "conflicts": [],
  "semantic_patches": []
}
```

*Important:* This JSON alone is not a functioning mod. Put real supported EDF6 resources under the package root with their correct game-relative paths and verify their actual effect in a mission.

| Field | Accepted meaning and default | Author's procedure | Frequent mistake / observable result |
|---|---|---|---|
| `schema` | Exactly `edf6mod-package-v3` for v3. | Copy literal as written. | v2 uses different field names; an invented schema is rejected. |
| `id` | Required stable package ID, 1–128 characters, first alphanumeric; subsequent ASCII letters/digits/`.`/`_`/`-`; normalized lowercase. | Pick a permanent unique ID, not an install-dependent path. | Spaces, slashes, duplicates or empty ID fail validation. |
| `name` | Display name; falls back to `id`. | Human-readable name; change without changing package identity. | Renaming `id` rather than `name` makes a new package identity. |
| `version` | Nonempty string up to 64 characters; default `0`. | Increment when distributing changed content; use consistent numeric dotted form. | `""` invalid; version comparisons are not an unconstrained full SemVer implementation. |
| `layout` | Current supported value `direct`, default `direct`. | Put `MAP/...`, `OBJECT/...`, etc. directly beneath the mod folder. | `nested`, `root`, or invented layout is rejected. |
| `enabled` | Boolean, default `true`. | Use `false` to ship an initially disabled mod; use state overrides for local choices. | Writing `"false"` as a string is not the intended boolean representation. |
| `load_order` | Signed exact integer (the parser checks integral numeric value); otherwise discovered default order. | Specify a deterministic order only when needed; compare resource winners in generated plan. | Not a dependency mechanism; higher order is not a safe answer to semantic conflicts. |
| `strict_conflicts` | Boolean, default `false`. | Set `true` when ambiguous/nonmergeable overlap must fail instead of silently selecting a provider. | `false` is not a guarantee all resources can be merged. |
| `dependencies` | Array; items are an ID string or `{ "id": "...", "version": "..." }`; default empty. | Declare any required separately installed package. | Missing/disabled dependency or mismatched version stops planning. |
| `conflicts` | Array of package IDs, either strings or `{ "id": "..." }`; default empty. | Declare packages that cannot operate together. | Active declared conflict blocks planning rather than showing a safe merged result. |
| `semantic_patches` | Array of objects `{ "target": "...SGO", "patch": "relative.json" }`; default empty. | Put a valid `edf6ml-sgo-semantic-patch-v1` JSON file at the relative patch path. | Wrong target, duplicate logical target, missing file or reserved path is rejected. |

**Package identity and version examples:** `"dependencies": ["example.foundation"]` means any enabled version; `{ "id": "example.foundation", "version": ">=1.2,<2.0" }` means a range supported by the built-in comparator. Supported operators in the source are `==`, `>=`, `<=`, `>` and `<`, with comma-separated terms; without an operator, a spec is an exact version-string match. For unambiguous project interoperability use simple dotted numeric versions and explicitly test the real installed pair. Dependency IDs are normalized case-insensitively in the package planner.

**`load_order` vs dependencies:** order determines precedence when there are multiple providers; a dependency declares a hard requirement. Example: a high-order graphics mod may win a texture collision, but loading it later **does not** satisfy a missing font/resource dependency. Failure to load should first be investigated as a missing/disabled dependency, not by setting a very high order.

**Strict vs non-strict conflicts:** the planner can automatically compose certain SGO/DSGO and RAB resources. When it cannot, a non-strict opaque resource may use an ordered winner; a strict overlap may stop or require resolution. `strict_conflicts` is a policy flag, not a switch to magically combine incompatible game assets. Test actual provider routes and in-game output.

**Folder vs archive:** extract the archive contents conceptually to the root: `mod.json` at archive root, `MAP/`, `OBJECT/`, etc. adjacent. Do not include a spurious enclosing folder **inside** `.edf6mod`. The native ZIP path validates total uncompressed size (up to 8 GiB) and member count (up to 100,000), plus traversal/reparse/case-folding hazards. These are parser bounds, not recommended single-mod sizes. Backup and **replace the source archive** to update; do not edit cached extracted files under `.edf6ml`. Source: `core/include/edf6ml/native_package.hpp` (`from_v3`, `parse_dependencies`, `parse_semantic_patches`, `validate_tree`).

## Semantic patch language: every supported operation

Use a file referenced in `mod.json`'s `semantic_patches`, with **exact** top-level fields:

```json
{
  "format": "edf6ml-sgo-semantic-patch-v1",
  "target": "Object/GUIDE_EXAMPLE.SGO",
  "operations": [
    {"op": "set", "path": "/variables[@name=\"State\"]/value", "old": 1, "new": 2}
  ]
}
```

`target` must match the descriptor `target` after source path normalization and must point at a recognized SGO/DSGO-like resource (`.sgo`, `.dsgo`, or `_sgo`). `baseline_semantic_sha256` optionally pins the expected decoded semantic baseline; `result_semantic_sha256` optionally verifies the final semantic result. Those hashes cover canonical semantic JSON, **not necessarily the original binary file hash**. `operations` is required as an array. `path` has slash-separated keys (`/metadata/version`), numeric array indices (`/rows[3]`) and typed selectors (`/variables[@name="State"]`); exact names/tokens matter. An `old` precondition, when supplied, rejects a different existing value. Use it to avoid accidental patches after game or mod updates.

| `op` | Required values / path | Precise behavior | Error / safe use |
|---|---|---|---|
| `set` | `path`, `new`; optional `old` | Replaces existing node/value (`/` can replace whole document). | Missing path or mismatched `old` rejects; use for a known scalar change. |
| `replace` | Same as `set` | Alias with the same implementation as `set`. | Not a merge or text regex replace. |
| `add` | Object-key `path`, `new` | Inserts a new key into an object. | Rejects existing key; not for array insertion. |
| `remove` | Existing `path`; optional `old` | Deletes a named object key or one addressed list member. | Select carefully; deleting required native fields may break gameplay. |
| `add-record` | Selector-ending array `path`, `new` | Appends a record only if selector token does not already identify a record. | Rejects duplicate selector identity; new record must fit decoded schema. |
| `remove-record` | Selector-ending array `path`; optional `old` | Deletes the addressed record, optionally asserting the full old value. | Not a remove-all operation. |
| `add-set-item` | Array `path`, `new` | Appends unique value to set-like array. | Rejects preexisting equal value. |
| `remove-set-item` | Array `path`, `old` | Removes exactly one equal value. | Rejects zero or multiple equal matches. |
| `ensure-mode-row` | **Only** target `DefaultPackage/CONFIG.SGO`, path `/variables[@name="ModeList"]/value`, `new` | Specialized ModeList row ensure operation, with native-specific validation. | Not a generic append; do not use against arbitrary `CONFIG.SGO` fields. |

**Unsupported/rejected behavior:** `replace-array-ambiguous` is explicitly forbidden. An unknown `op` is rejected. Pointer/array selectors are not guaranteed unique unless the author chooses a truly identifying field; an occurrence selector is available internally but can be brittle after upstream row reordering. Prefer stable selectors (for example, a record's `@name`) over numbered positions. Every operation executes in order; a later failure means composition should be treated as failed, **not** partially ready for a live mission. Source: `native_semantic_patch.hpp::apply`, `segment_steps`, `selector_index`.

## MissionBundle: each schema field, authored/imported variants and installation lifecycle

**Location:** `Mods/MissionBundles/<bundle-folder>/bundle.json`. A valid JSON file is necessary, not sufficient: the pack directories, mission files, config donor and referenced resources must exist and pass code validation.

| Field | What the source expects | Practical instructions and consequences |
|---|---|---|
| `format` | `edf6-mission-bundle-v1` (current format) or legacy `"1"`; absent defaults to current. | Specify current format in newly authored bundles. Do not invent schema names. |
| `id` | Unique nonempty stable bundle ID, validated by bundle parser. | Never use local `MP07` as logical identity; use `org.example.mission-campaign`. |
| `name` | Required nonempty display string. | Keep friendly wording independent of internal ID. |
| `version` | Nonempty string, default `0`. | Change declared version with meaningful content updates; peers that report same declared version with divergent bytes are an unsupported configuration. |
| `packs` | Required **nonempty array** of pack objects. | Each pack must have distinct ID and a real safe pack directory. |
| `override` | Optional bundle-relative shared override folder path; absent may auto-detect `override/`. | Contains bundle-wide overrides, which obey scoped precedence; do not use as blanket permission to overwrite vanilla globally. |
| `dependencies` | Optional array of objects with `id`, `scope` (only `global`), `path`, `required` (default true), `sha256` (optional). | Declare real external/shared prerequisites; avoid pointing out of bundle root. |
| `embedded_packages` | Optional array of objects `id`, `path`, `required` (must be `true`); must point at real folder with matching `mod.json`. | Used for parent-bundle shared assets. A colliding ordinary resource is scoped to the bundle by the loader; runtime qualification is pending. |
| `packs[].id` | Stable distinct pack ID within bundle. | Network/session identity includes this ID rather than the machine's MPxx. |
| `packs[].name` | Optional display name; defaults to pack ID. | Choose clear names for the player-facing mission-pack list. |
| `packs[].description` | Optional string (since 1.1.0). | Shown as the game mode description, the same text in every language. Without it the bundle name and pack ID are shown. |
| `packs[].root` | Safe relative pack folder, default pack ID. | Place the actual mission/config/override files here; do not point to `../`. |
| `packs[].preferred_slot` | Optional source-supported local physical slot 03–99. | Preference is local only and can lose to existing slot history/reservations. Never prescribe a global slot for every client. |
| `packs[].slot_parity` | `odd` or `even` (or absent). | Must match preferred slot and mode donor source slot parity when present. |
| `packs[].mode_config` | Optional object `path`, `source_slot`, optional `sha256`. | For authored source rebasing this can be required; `source_slot` 03–99 is the **donor config's embedded slot**, not the new local slot. Wrong donor/parity causes validation failure. |
| `packs[].mode_template` | Optional; the only value is `vanilla_by_parity`. | Uses the mode settings of the base campaign from the player's own game files, so no donor CONFIG is shipped. Cannot be combined with `mode_config`. |
| `packs[].mode_limits` | Optional object (since 1.2.1), only with `mode_template` and without `legacy_import`. | The pack's own weapon drop, online limits and enemy factors per difficulty. See "Weapon, armor and enemy limits of a pack" below. |
| `packs[].legacy_import` | Optional object `mission_root`, `variants[]`. | Import existing structured legacy mission files rather than pretending a modern authored `missions/` tree exists. Requires `mode_config`. |
| `legacy_import.variants[]` | One or two OFFLINE/ONLINE objects with `mode`, `list`, `image`, nonempty `txt[]`, optional localized `display`. | Variant metadata must be backed by genuine LIST/TXT/RAB and MISSION payloads. |
| `variants[].txt[]` | Objects `{ "locale":"EN", "path":"..." }` etc.; locale is exactly two characters. | Include real language resources; parser will check paths. Do not claim the language itself is automatically translated. |
| `variants[].display` | Optional map from two-letter locale to `{ "name", "description" }`. | Allows localized pack display metadata if complete/valid for declared entries. |

**Pack modes and payloads.** In the **authored** path, create `packs/<pack-root>/missions/Mxxxx/` with real `MISSION.AC` **and** `MISSION.RMPA` for every authored mission directory, plus any native assets. A `mode_config` donor is needed by the authored pack view builder when authored missions exist. In the **legacy-import** path, refer to actual mission root and OFFLINE/ONLINE list/text/image metadata; do not copy metadata-only examples into a runtime bundle. Both paths must be tested for content, load, clear and save. `pack.json` is optional when present and its `id` must agree with the enclosing pack's declared ID.

**Mission texts and thumbnails (since 1.1.0).** An authored mission's `mission.json` holds its `title` and `description`. Two optional fields add more:

```json
{
  "title": "First contact",
  "description": "Shown where no translation is given.",
  "localized": {
    "JA": { "title": "...", "description": "..." },
    "KR": { "title": "..." }
  },
  "thumbnail": { "path": "THUMBNAIL.DDS", "sha256": "<64 hex digits>", "width": 440, "height": 220 }
}
```

- `localized` accepts `EN`, `JA`, `KR`, `CN` and `SC`. A missing language or field falls back to the top-level `title` or `description`.
- `thumbnail.path` is a plain `.dds` file name in the mission folder. The file must be a complete DXT1 (BC1) 2D texture that matches `sha256`; the game's own images are 440×220. `width` and `height` are optional and must match the file. An invalid thumbnail stops the preparation, and the error names the bundle, pack and mission.
- A mission without a thumbnail keeps the donor's image.

**Weapon, armor and enemy limits of a pack (since 1.2.1).** `mode_limits` names only what differs from the base campaign. A difficulty or field that is left out keeps the campaign's values.

```json
"mode_template": "vanilla_by_parity",
"mode_limits": {
  "NORMAL": {
    "weapon_drop": [30, 50, 10],
    "weapon_limit": [30, 50],
    "armor_limit": [500, 2000],
    "enemy_hp": 1.5,
    "enemy_attack": 0.8
  },
  "INFERNO": { "weapon_limit": [0, 0] }
}
```

The difficulties are `EASY`, `NORMAL`, `HARD`, `HARDEST` and `INFERNO`. In each pair the first number is for the first mission of the pack and the second for the last one; the game interpolates for the missions between them.

| Field | Value | Meaning |
|---|---|---|
| `weapon_drop` | Two or three whole numbers, 0 to 250 | Highest weapon level that drops in the first and in the last mission. The optional third number is how many levels below it still drop, the same in every mission; without it the campaign's width stays. `[30, 50, 10]` drops levels 20-30 in the first mission and 40-50 in the last. |
| `weapon_limit` | Two whole numbers, 1 to 250, or `[0, 0]` | Highest weapon level allowed online. `[0, 0]` is no limit. |
| `armor_limit` | Two whole numbers, 1 to 1000000, or `[0, 0]` | Highest number of armor boxes counted online. `[0, 0]` is no limit. |
| `enemy_hp`, `enemy_attack` | 0.01 to 100 | Multiplies the campaign's own factor for that difficulty. |

- Keep the drop range below the strongest weapons: the highest level in the base game is 95, and a narrow range above it drops nothing.
- A wrong entry stops the preparation, and the error names the pack, the difficulty and the field.
- Versions before 1.2.1 do not read `mode_limits`: the pack plays with the campaign's values and no message. Every player needs 1.2.1.

**What the loader does on a successful preparation:** discovers manifest and file layout; validates identities/dependencies; considers old loose MissionPack slots and the local persistent allocation history; allocates eligible local MPxx; rebases supported CONFIG/mission list metadata; prepares files/routes under transactional internal state; exposes the logical bundle/pack to the session layer; launches EDF6 normally. Preparation finishing without error means generation construction succeeded, **not** that every mission event, translation or multiplayer transition is correct.

**Physical slot example:** Player A may see a bundle's `intro` pack at MP07; Player B may see that same logical `bundle-id@version/intro` at MP09. That is not by itself a mismatch. Copying MP07 over B's local slot history is wrong; compatibility requires the session mapping to translate. Use matching bundle content on both PCs. Two-PC verification for 1.2.1 is pending.

**Bundle asset isolation:** When an ordinary asset from a bundle’s embedded package collides with another provider or a vanilla resource, EDF6ML scopes the embedded asset to its parent bundle. A unique embedded asset can be visible globally.

## Legacy authoring compatibility: exact v2 manifest, MML and Patcher language

### Legacy `edf6mod-package-v2` manifest

The v2 schema is **not** the v3 schema with different spelling; it uses an explicit entry list. Authors receiving an old v2 mod should preserve that format until migration is explicitly tested. At package root:

```json
{
  "schema": "edf6mod-package-v2",
  "provider_id": "example.legacy-provider",
  "display_name": "Example old-format mod",
  "version": "1.0",
  "enabled": true,
  "load_order": 10,
  "strict_conflicts": false,
  "entries": [
    {
      "package_path": "MAP/CUSTOM_STAGE.RAB",
      "virtual_path": "MAP/CUSTOM_STAGE.RAB",
      "kind": "resource",
      "source_location": "mods"
    }
  ]
}
```

This example deliberately has no real `.RAB` payload: it is a manifest illustration, **not a ready-to-install mod**. The actual file must exist. `provider_id` is the v2 identifier; `display_name` is its visible name; `entries` is mandatory. For each entry, `package_path` is where bytes live **inside the package**; `virtual_path` is the game-relative logical claim (if omitted, the source defaults to the payload filename, which may be an unsuitable path for real assets). `sha256` is an optional exact payload digest; if present it must match. `kind` defaults to `resource`, `source_location` defaults to `mods`. The same `enabled`, integer `load_order`, and `strict_conflicts` concepts still apply. A wrong `package_path`, wrong SHA or unknown schema fails. Do not blindly rename `provider_id` to `id` without also changing to a tested v3 direct layout. Source: `native_package.hpp::from_v2`.

### EDFMultiModLoader `mod_config_data.json`: every implemented top-level operation

This compatibility adapter is deliberately bounded. The source scans supported locations for `mod_config_data.json` and applies known transforms to vanilla-derived decoded documents. It does not claim to reproduce every fork of EDFMultiModLoader.

| Entry | Input form | Operation | Important limitations |
|---|---|---|---|
| `DataReplacementTable` | Array of `{ "File": "ImportTextTable-EN.json", "Find": ..., "Replace": ... }` | Replaces matching decoded semantic values within a supported import target. | An unknown `File` is rejected; a no-match replacement emits a warning. |
| `NewToAddTextTableEntries` | Object keyed by `CN`, `EN`, `JA`, `KR`, `SC`, each an array of typed string rows (`type`,`name`,`value`). | Adds named localized text entries. | Duplicate names or malformed/non-string values are not silently normalized. |
| `NewToAddSoldierWeaponCategory` | Array of native typed-pointer category records. | Adds new category records to default configuration. | Requires correct typed layout and category ID/label; not an arbitrary JSON object append. |
| `NewToAddWeaponCatalog-Ranger` | Array of catalog slot objects. | Adds weapon catalog IDs to Ranger's relevant slot. | The named class, slot, and IDs must exist/validate. |
| `NewToAddWeaponCatalog-WingDiver` | Same. | Adds Wing Diver catalog IDs. | Same constraints. |
| `NewToAddWeaponCatalog-AirRaider` | Same. | Adds Air Raider catalog IDs. | Same constraints. |
| `NewToAddWeaponCatalog-Fencer` | Same. | Adds Fencer catalog IDs. | Same constraints. |
| `NewToAddWeaponTables` | Nested class/category object with rows containing `Name`, `Data`, `Text`. | Appends weapon data and corresponding localization text to supported targets. | A malformed row or wrong native field semantics is not corrected automatically. |
| `NewToAddModeList` | Array. | **Deferred / unsupported as an effective feature.** | A nonempty array logs a deferred warning; do not assume its mission row was added. |

The allowed `DataReplacementTable.File` targets include `ImportDefaultData.json`, `ImportWeaponTable.json`, localized `ImportTextTable-{CN,EN,JA,KR,SC}.json` and `ImportWeaponTextTable-{CN,EN,JA,KR,SC}.json`; `ImportTextTable-CS.json` is accepted as an SC alias. A source mod that relies on an unrecognized import file is **not** compatibility-proven. The adapter detects some incompatible overlapping MML edits and uses internal generated cache output. **Migration walkthrough:** (1) back up the original source; (2) run it unmodified under a supported test profile; (3) compare desired individual text/category/catalog/weapon effects to vanilla; (4) inspect MML warnings; (5) test each changed result in-game; (6) convert only after equivalent output is demonstrated. Source: `core/include/edf6ml/native_mml.hpp::execute_one` and `build`.

### Legacy Patcher text grammar: exact supported command categories

**Warning:** memory patches can crash the process or corrupt gameplay state. These grammar examples explain compatibility with existing mods; they are *not* instructions to modify arbitrary binary versions or bypass the runtime's exact-build checks. The platform's `Patcher.dll` is the intended compatibility owner. Its text parser accepts line comments after `;`, labels, address expressions, byte patterns, allocations and typed writes. The target address context and resolved symbols come from the active supported game module/hook environment.

| Construct | Format accepted by parser | Meaning / limitation |
|---|---|---|
| `aob` | `aob Symbol 48 8B ?? ??` | Find the **first** matching module byte pattern; `?` supports wildcard nibble matching. Invalid/not-found pattern is a parse error. |
| `alloc` | `alloc Symbol 128` or `alloc Symbol 0x80 NearAddress` | Create a named allocation, optionally near an address. Unprefixed size is decimal, `0x` is hexadecimal; zero is invalid. |
| `label` | `label Symbol` | Bind current address to a reusable symbol. |
| Address context | `Symbol:` or `1234ABCD:` followed by writes; `Symbol+10`, `Symbol-10` are supported address expressions | The deltas are hexadecimal in this address parser; do not confuse with decimal allocation sizes. |
| Raw bytes | `90 90` or `[90 90]` | Write literal hex bytes at current address and advance by number of bytes. |
| Integer types | `u8/u16/u32/u64!value`, `s8/s16/s32/s64!value`, `p8.../n8...` | Typed integer writes; bounds are checked. `p` restricts to nonnegative signed range, `n` to nonpositive signed range. |
| Float | `float!1.5` or `f32!1.5` | IEEE 32-bit floating point write. |
| Double | `double!1.5` or `f64!1.5` | IEEE 64-bit floating point write. |
| Relative pointer | `rel32!Symbol` or `rel64!Symbol` | Encodes a relative displacement to a resolved target. |
| Absolute pointer | `abs64!Symbol` | Encodes a 64-bit absolute target. |

**Parser acceptance is not safe runtime execution:** the byte pattern may match an unexpected part of a changed EDF build, two plugins may claim the same patch, and a syntactically valid write can have incorrect gameplay consequences. For troubleshooting, enable **one known-good patch corpus at a time**, preserve the original `.txt` and plugin versions, observe `Patcher` errors with line numbers, and roll back rather than manually modifying `EDF.dll` on disk. Do not copy the examples into a real patch file without verified target addresses. Source: `runtime/include/edf6ml/patcher_legacy_parser.hpp::Parse`, `patch_executor.hpp`.

### Compatibility assurance and unsupported constructs

The current loader's compatibility targets include loose `Mods` resources, direct loose MissionPackNN, legacy BlueAmulet `EML6_Load` plugins, supported ASI loading, older Patcher `.txt` syntax, native MML subset, v2 archives/folders and v3 packages. They are **independent feature categories** and must not be bundled into a single “100% old mods work” assertion. A third-party mod can rely on undocumented hooks, arbitrary addresses or destructive resource overwrites that cannot be reconstructed from flattened files. Where sources are not available, keep the original mod and its installer backups. A native conflict or unrecognized feature should be reported and resolved, not silently skipped.

---


The following recipes explain actual supported controls, expected behavior, how to verify a result, and how to reverse it. **The names `guide.*`, sample archive names, simulated log extracts, and demonstration data are illustrative, not shipped mods.** A JSON file that parses successfully is not automatically a compatible EDF6 asset. No screenshots are required to perform these procedures. All paths below are relative to the **EDF6 game root**, unless otherwise specified.
