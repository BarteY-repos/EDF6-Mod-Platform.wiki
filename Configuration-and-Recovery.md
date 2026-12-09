# Configuration and recovery

Paths are relative to the EDF6 installation directory. See [Player guide](Player-Guide) for setup and [Release 1.0.0](https://github.com/BarteY-repos/EDF6-Mod-Platform/releases/tag/v1.0.0) for verification status.

## EDF6ML.ini: complete runtime option reference

Location: `EARTH DEFENSE FORCE 6/EDF6ML.ini` (alongside the game executable, **not** in `Mods/Plugins`). The file is optional; use a plain-text editor, keep the section and key names intact, save the file, exit the game completely, then relaunch. The `winmm.dll` bootstrap reads this file at startup. Do not confuse it with Network Fix's independent `Mods/Plugins/edf6_network_fix.ini`.

### `SmokeProfile` — exactly five accepted profiles

**Syntax:** `[Runtime]` / `SmokeProfile=full|bootstrap|vfs|legacy|mission`. **Default:** `full` when INI is absent, key is absent or value is empty. **Parsing:** ASCII case is normalized; a non-ASCII or unrecognized nonempty value resolves to **`bootstrap`**, NOT `full`. For predictable results always type a documented lower-case value, without quotes or trailing comments on the value line.

| Value | VFS/resource composition | Legacy host | Mission system | Intended purpose |
|---|---|---|---|---|
| `full` | Yes | Yes | Yes | Normal end-user/default behavior. |
| `bootstrap` | No | No | No | Isolate bootstrapping and WinMM forwarding from all feature subsystems. |
| `vfs` | Yes | No | No | Isolate provider/resource-mounting issues from legacy and MissionBundle hooks. |
| `legacy` | Yes | Yes | No | Test classic plugin/Patcher/legacy behavior without managed mission hooks. |
| `mission` | Yes | No | Yes | Test managed MissionBundle functionality without legacy host activation. |

*How to change:* (1) fully exit EDF6; (2) back up existing INI; (3) create/edit the following; (4) save UTF-8/ASCII plain text; (5) restart EDF6; (6) look for `smoke-profile <value>` and bootstrap result in `EDF6ModLoader.log`.

```ini
[Runtime]
SmokeProfile=full
SessionV3Experimental=0
```

*When to use `bootstrap`:* game fails during mod enumeration or provider preparation. If bootstrap reaches the menu but full fails, the difference narrows the investigation to features outside bootstrap. It does not identify the bad mod automatically. *When to use `vfs`:* resource-only mods vs legacy/plugin/mission interference. *When to use `legacy`:* compare a classic `Mods` installation with managed mission handling suppressed. *When to use `mission`:* isolate managed MissionBundle creation/slot logic from the legacy host. *When to return to `full`:* after temporary diagnosis; leaving a smoke profile in place can make intended mods disappear or disable essential compatibility features.

*Failure signals:* the log reports `bootstrap` after you typed a different value; check spelling, formatting and which game root you edited. If `full` fails while `vfs` works, do **not** assume the VFS alone is broken. Restoring the previous INI is the rollback. **Do not advertise smoke profiles as an in-game menu:** they are file-based developer/diagnostic controls. Source: `runtime/include/edf6ml/smoke_profile.hpp`, `runtime/src/win32_runtime.cpp::ReadSmokeProfile`.

### `SessionV3Experimental` — experimental session mechanism

**Syntax:** `[Runtime]` / `SessionV3Experimental=0` or `1`. **Default:** `0`; it is a loader/session toggle, not a Network Fix setting, player-count option or general packet-loss repair. The source parser recognizes `1`, `true`, `on`, `yes`, and `enabled` (case-insensitive); other values are OFF. **Do not infer that enabling it upgrades or repairs every multiplayer case.**

*How to operate safely:* begin with `0`; save loader logs and slot maps; run one vanilla offline startup. In an **explicit development qualification** only, switch to `1` on the intended test setup, restart the whole game, confirm the experimental path was selected in actual logs, then repeat a narrowly defined lobby/session-start test. Restore `0` and restart to roll back. Never enable Session V3 and Network Fix `HardReconnectV1` for the first time in the same test; otherwise a Ready/Play failure cannot be attributed.

*Scope and warnings:* custom MPxx selection involves host logical identity → client local physical slot translation. The previously observed wrong-mission/cutscene issue involved a missing proven barrier before native UserSync commit. An unsupported/mismatched session **must not** silently fall back to vanilla MP00, even when the game appears to continue; treat this as a test failure and retain both peers' logs. Current V3 remains **NOT release-qualified**. Source: `runtime/src/win32_runtime.cpp::ReadSessionV3Experimental`, `runtime/include/edf6ml/session_v3_*`, `runtime/asm/session_hooks.S`.

## Package enable/disable and order override: exact persistent state format

**File:** `Mods/.edf6ml/state/PACKAGE_STATE.json` (singular `PACKAGE`, not `PACKAGES`). Format `edf6ml-package-state-v1`:

```json
{
  "format": "edf6ml-package-state-v1",
  "overrides": {
    "example.texture-replacement": {
      "enabled": false,
      "load_order": 200
    }
  }
}
```

An override may include `enabled` only, `load_order` only, or both. The ID must still be valid and normalized. `enabled` must be a JSON Boolean, `load_order` an exact integer. An override is a **local user decision**; it does not rewrite the author's `mod.json`. Keep a copy of the prior state file before manual editing and **close the game** first. This example is a source-format explanation, **not** an endorsement of directly editing internal state as the normal consumer workflow. Prefer a qualified package control UI whenever an actual release provides it; the present source does not establish a separate general-purpose management GUI.

**How to disable an isolated package for troubleshooting:** close the game, move the original package **entirely outside** the game root, relaunch and compare behavior. This avoids editing hidden state but may break dependent packages; the planner then reports a missing enabled dependency. **Do not** indiscriminately delete `.edf6ml/state`, which also coexists with durable other state. A conflict UI's supported “Disable [package] and retry” action writes the exact package state override and triggers a replan. Source: `native_package.hpp::read_state`, `disable_package`.

## Native conflict dialog: meaning of every available action

The current Win32 conflict window has a resource path, semantic target, conflict kind and optional note. It offers an explicit **provider choice** for each participant, **Use current load order — current winner**, **Disable [package] and retry** only where the participant is disable-capable, and **Cancel**.

| Dialog action | Exact effect | When to choose | What happens next |
|---|---|---|---|
| `Use <provider>` | Saves an explicit winner for this conflict ID. | You know that provider contains the desired version of the clashing asset. | Current conflict resolved; preparation can continue. |
| `Use current load order` | Saves a decision to follow the current provider plan's load-order winner. | A tested mod load order intentionally determines the result. | Decision follows the shown current winner, not a promised universal merge. |
| `Disable <package> and retry` | Writes a local package enabled=false override, triggers planning retry. | The package is optional and can be removed from the collision. | May reveal dependency errors or another conflict; verify result. |
| `Cancel` or closing the dialog | Cancels this resolution attempt. | The consequences of selecting a winner are unknown. | Treat preparation as not accepted; inspect logs, change installed mods or revert. |

**Worked example:** two packages claim `Object/SOLDIER_EXAMPLE.SGO` and the resolver cannot safely compose their changes. Stop before selecting; identify which mod requires which fields and which one is optional. If only one is needed, pick that provider or disable the other. If both are essential, ask the authors for a semantic composition or compatible patch. Taking the last winner might silently remove one mod's functionality. **Do not press Cancel and assume the game applied both mods.** Source: `native_ui_win32.hpp::choose_conflict`, `resolve_conflicts`; `native_conflict_flow.hpp`.

## Failure messages — symptom, likely source, next safe action

| Message fragment / symptom | Likely meaning | Safe next action |
|---|---|---|
| `smoke-profile bootstrap` after specifying another profile | Invalid/unrecognized profile was parsed as bootstrap. | Inspect `[Runtime]` spelling; use `SmokeProfile=full`; restart. |
| `invalid package id`, `duplicate package id` | Illegal/duplicate normalized logical identity. | Give every package a unique stable `id`; restore original metadata. |
| `missing enabled dependency` / version `does not satisfy` | Dependent package cannot be activated. | Install/enable compatible dependency or disable dependent source. |
| `declared conflict with enabled package` | Manifest explicitly forbids coexistence. | Keep only one conflicting mod enabled or find a compatible revision. |
| `reserved package path` / `package case collision` / `link/junction` | Unsafe/ambiguous package tree. | Rebuild source package without `.edf6ml`, links, duplicated names or path escapes. |
| `semantic patch precondition mismatch` | Decoded baseline differs from patch author's expectation. | Do not remove the `old` check to silence it; compare actual baseline and patch version. |
| `semantic patch target mismatch` | Descriptor and patch JSON target different logical assets. | Match both names exactly after normalizing slashes/case. |
| `MissionBundle packs missing`, `pack root missing/unsafe` | No declared real pack directory or unsafe path. | Supply complete bundle structure and valid `packs[].root`. |
| `mode source parity conflict` / `preferred/parity conflict` | Donor/config/slot parity inconsistent. | Fix source metadata, not client-specific physical MPxx. |
| `mission payload missing` | `MISSION.AC` and/or `MISSION.RMPA` missing from a mission directory. | Include real compiled mission payload, not blank placeholder files. |
| Wrong player model in unrelated mission | Potential global embedded-resource collision (e.g., historical P501). | Disable suspect MissionBundle and collect before/after provider map; don't edit global `RESOURCE_MAP` by guesswork. |
| Client sees another mission / unexpected cutscene / Ready→Play | Cross-peer session translation/pre-commit fault. | Stop custom multiplayer, copy both peer logs/slot maps/saves; do not rename client MPxx or retry blindly. |
| Armor/weapons/progression vanish | Potential persistent native transition/save regression. | Stop, back up everything and restore known-good saves; do not re-run the mission. |
| Public custom room appears visible | Lobby safety acceptance failure. | Leave room immediately; preserve evidence; do not publish custom room publicly. |

## Safest end-to-end update and rollback procedure

1. Exit game; note current exact `EDF.dll`, `winmm.dll`, `Patcher.dll`, `EDF6MLCore.dll` identities and active mod list.
2. Copy `SAVE_DATA`, user source mods, config(s), plugin files and `.edf6ml` durable state to a dated **external backup**. Back up pre-existing log files as desired; the test harness may have its own exact transactional backup.
3. Install a **matched** prebuilt candidate, never an arbitrary mixture of generations of three DLLs. Preserve source mod folders and registry/state unless release migration says otherwise.
4. Use `SmokeProfile=full`, `SessionV3Experimental=0`, keep Network experimental switches OFF; launch a vanilla mission before a modded one. Record first load and warm restart.
5. If failure, collect logs and selected state **before** removing generated data. For runtime test-kit installations use the exact kit's Restore action, not a different version's script.
6. Restore all backed-up **owned** DLL/config/state files consistently. Preserve unrelated third-party tools and original save identity; do not blindly replace all `Mods` or delete the `shadow` folder.
7. Verify a normal vanilla launch, then add source mods one at a time. If saved weapons/armor changed unexpectedly, stop and restore saved progression from a known-good backup.

**Source audit references:** `SRC/ModPlatform/runtime/src/win32_runtime.cpp`; `SRC/ModPlatform/runtime/include/edf6ml/smoke_profile.hpp`, `session_v3_feature_flag.hpp`; `SRC/ModPlatform/core/include/edf6ml/native_package.hpp`, `native_mission_bundle.hpp`, `native_semantic_patch.hpp`, `native_ui_win32.hpp`, `native_provider_plan.hpp`; Product Authority Ledger V5 and R25K resource-isolation V6. Historical and pending status must be re-evaluated after any later source/build update.
