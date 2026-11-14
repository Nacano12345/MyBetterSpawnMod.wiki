# Configuration

The config is a NeoForge COMMON config:

```text
config/betterspawn-common.toml
```

In a development run this is `run/config/betterspawn-common.toml`.

Restart the game/server after changing values.

## `[general]`

| Key | Default | Meaning |
|---|---|---|
| `respawnPolicy` | `COMMAND_OVER_BED` | `COMMAND_OVER_BED`: command slot > bed/anchor. `BED_OVER_COMMAND`: bed/anchor > command. |
| `commandSpawnMode` | `DEFAULT` | `DEFAULT`: exact command position. `BED_ANCHOR`: small safe search around it. `WORLDSPAWN`: dimension template search centered on it. |
| `noPersonalSpawnBehavior` | `BACK_TO_OVERWORLD` | If the death dimension has no global spawn either: go to the Overworld, or stay in the death dimension / leave it to vanilla. |
| `syncVanillaNbt` | `true` | When `/betterspawn spawnpoint set` runs, also write the vanilla respawn NBT for compatibility. |

## `[search]`

| Key | Default | Meaning |
|---|---|---|
| `fallbackMaxDepth` | `3` | Maximum fallback-chain depth. |
| `searchTimeoutTicks` | `200` | Soft deadline for one resolution. |
| `maxChunkLoads` | `64` | Default chunk-generation budget per resolution. |

Each method/template can also override `max_chunk_loads`.

## `[debug]`

| Key | Default | Meaning |
|---|---|---|
| `enableGotoDim` | `true` | Enables `/gotodim` and `/betterspawn gotodim`. |
| `enableDiagnosticLogs` | `false` | Emits detailed `[diag]` logs for the respawn chain, personal spawns, `gotodim`, verify, slot recording, and create-screen injection. |

## `[experimental]`

| Key | Default | Meaning |
|---|---|---|
| `enableSpawnDimensionSelector` | `true` | Shows the spawn-dimension button in the singleplayer/LAN create-world screen. |
| `overrideVanillaCommands` | `false` | Experimental: route `/spawnpoint` and `/setworldspawn` through BetterSpawn, preserving vanilla syntax and accepting an optional trailing dimension. Requires a restart. |

## Command spawn modes

`commandSpawnMode` applies when a command spawn slot wins the respawn priority chain.

- `DEFAULT`: use the exact recorded command position, matching vanilla `/spawnpoint`.
- `BED_ANCHOR`: search a small safe area around the recorded position, like a bed/anchor.
- `WORLDSPAWN`: run the dimension's spawn template using the command position as the search center.
  Fixed and platform methods use the command coordinates; the normal fallback chain applies.

The default is `DEFAULT`.

## Offline player data

`/betterspawn offline` edits `playerdata/<uuid>.dat` directly. It reads and preserves the
whole player-data compound and writes through a temporary file. Online players are rejected
so live data is not overwritten. Player suggestions enumerate only files that already contain
a BetterSpawn root.

## Respawn priority

With `COMMAND_OVER_BED`:

```text
command slot
> bed / anchor slot
> player world spawn for the death dimension
> world spawn for the death dimension
> (fallback) Overworld world spawn if configured
```

With `BED_OVER_COMMAND`, the first two swap. Bed/anchor and command slots are global to the
player and may point to a different dimension than the death dimension. Each slot is
validated on respawn; an invalid slot falls through to the next layer.

## Vanilla compatibility

- Vanilla `/setworldspawn` changes the Overworld `level.dat` spawn. The mod treats
  `level.dat` as authoritative for the Overworld and syncs its stored data on startup.
- Vanilla `/spawnpoint` and bed/anchor interactions are mirrored into the mod's player slots
  through `PlayerSetSpawnEvent`.
- The Overworld global spawn is written through the version-specific server spawn-data API
  (`setDefaultSpawnPos` on older branches, `setRespawnData` on 1.21.11), which updates
  `level.dat`, notifies clients, and maintains spawn-chunk tickets.
- With `overrideVanillaCommands`, the vanilla command roots themselves are replaced after
  Brigadier merges the same argument nodes; the syntax remains compatible.
