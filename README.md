# smp-bundle

Bundled sources, verified Bukkit/Paper plugins, and prebuilt PatchBukkit binaries for running Paper/Bukkit plugins on PumpkinMC.

## Included Folders

- `Pumpkin/` — snapshot of `Pumpkin-MC/Pumpkin` commit `bb23c5da3` (`0.3.1+26.4.1-26.70`, MC `26.4.1`, protocol `779`, WIT `pumpkin:plugin@0.2.1/plugin`).
- `PatchBukkit/` — snapshot of `Pumpkin-MC/PatchBukkit` commit `f8d1154` (`0.2.2`, embedded Paper `26.3.build.205-stable`) with a 5-line patch in `PatchBukkit/rust/src/events/handler.rs` to compile against Pumpkin WIT `0.2.1` (`&data` -> `data` for `set_block_piston_extend`, `set_block_piston_retract`, `set_inventory_move_item`, `set_entity_damage_by_block`, `set_entity_damage_by_entity`).
- `plugins/` — 10 plugins verified to load and enable cleanly on `Pumpkin` nightly + `PatchBukkit` WIT `0.2.1` (`Booted headless Paper server (26.3-205-a90108f (MC: 26.3)) in 13.20s`, 0 errors on boot and shutdown):
  - `AxGraves-1.34.0.jar`
  - `AxInventoryRestore-3.21.0.jar`
  - `EssentialsX-2.22.2-dev+2-9e34175.jar`
  - `GSit-3.9.0.jar`
  - `LevelledMobs-4.5.3.2 b159.jar`
  - `LuckPerms-Bukkit-5.5.106.jar`
  - `mclogs-bukkit-26.4-3.4.0-all.jar`
  - `patpat-plugin-1.2.5.jar`
  - `SimpleTpa.jar`
  - `veinminer-paper-2.14.1.jar` (MC `26.3` build from Modrinth, SHA-256 `5b76ed309093ee12d139e5da0048d8e5b1ad0585c1d07fbc569ee0b19c462264`; the `26.4`/`26.4.1` build with the same filename throws `NoSuchMethodError: BlockPredicateArgument.blockPredicate()` on Paper `26.3`).

> `spark-1.10.204-bukkit.jar` is intentionally omitted because Paper already bundles the spark profiler.

## Prebuilt Artifacts (GitHub Release)

Download from the **Releases** tab (`v0.2.2-wit0.2.1`):

- `patchbukkit.dll` — Windows x86_64 (`x86_64-pc-windows-gnu`, WIT `0.2.1`)
- `libpatchbukkit.so` — Linux x86_64 (WIT `0.2.1`)
- `patchbukkit.jar` — Java bridge library (Paper `26.3.build.205-stable`, already embedded inside the `.dll` / `.so`)

## Deployment

1. Install **Java 25 or newer** (required by both PatchBukkit and `veinminer-paper-2.14.1.jar`).
2. Place `patchbukkit.dll` (Windows) or `libpatchbukkit.so` (Linux) into `<pumpkin-server>/plugins/`.
3. Place the `.jar` files from `plugins/` into `<pumpkin-server>/plugins/data/patchbukkit/patchbukkit-plugins/`.
4. Keep `download-dependencies = true` on first launch so Paper `26.3` build `205`, Veinminer's Kotlin libraries, and `JDA:5.2.2` (for `AxInventoryRestore`) download automatically.

## Notes

- Verified boot, enable, `/plugins`, and clean shutdown on Linux (`podman`, Temurin 25.0.5.1, Pumpkin `nightly`). Live player gameplay and Windows runtime were not executed here.
- `Pumpkin` inside this bundle targets MC `26.4.1` while the embedded headless Paper bridge targets `26.3` (kept on `26.3` for `GSit-3.9.0.jar`, whose NMS adapters stop at `v26_3`).
- `Essentials` logs a harmless warning if `Vault` is not installed.
- 3 custom plugin events have no PatchBukkit bridge handler yet: `PacketEntityInteractEvent` (`AxInventoryRestore`, `AxGraves`) and `PlayerStopPoseEvent` (`GSit`).
