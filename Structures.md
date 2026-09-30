# Structures and world generation

Theosis places bundled NBT structures in eligible Overworld, Nether, and End locations. Generation depends on allowed worlds, enabled candidates, weights, biome/environment filters, spacing, terrain checks, and work budgets. A high candidate weight does not bypass those checks.

The bundled whitelist is `world`, `world_nether`, and `world_the_end`; replace these with your actual world names. Both new- and old-chunk generation are enabled by default. Attempt chances are 0.18 for new chunks and 0.006 for old chunks. Minimum distances default to 200 blocks from spawn and 800 blocks between structures.

Old-chunk generation allows attempts when eligible existing chunks are processed; it is not a guarantee that every unexplored or previously loaded area will receive a structure. Terrain/player-block heuristics are not a replacement for land-claim protection.

## Structure IDs

`NORMAL` is Bukkit's Overworld environment name. Keep internal IDs and NBT filenames exact.

| ID | Template | Environments | Enabled in selection | Weight | Height mode |
| --- | --- | --- | --- | --- | --- |
| `end_tower` | END_TOWER.nbt | THE_END | True | 8 | END_ISLAND |
| `tower_desert` | Tower_Desert.nbt | NORMAL | True | 20 | SURFACE |
| `tower_jungle` | Tower_Jungle.nbt | NORMAL | True | 20 | SURFACE |
| `tower` | Tower.nbt | NORMAL | True | 20 | SURFACE |
| `tower_frost` | Tower_Frost.nbt | NORMAL | True | 20 | SURFACE |
| `molino_medieval` | molino_medieval.nbt | NORMAL | True | 10 | SURFACE |
| `medieval_tower` | medieval_tower.nbt | NORMAL | True | 16 | SURFACE |
| `airship` | Airship.nbt | NORMAL | True | 30 | SURFACE |
| `swamp_base` | Swamp_base.nbt | NORMAL | True | 60 | SURFACE |
| `ship` | ship.nbt | NORMAL | True | 12 | SURFACE |
| `darktower` | Darktower.nbt | NETHER | True | 20 | SURFACE |
| `nether_for` | Nether_For.nbt | NETHER | True | 40 | SURFACE |

## Customization

`structures.worldgen.towers.<id>` controls automatic candidate selection. `structures.towers.<id>` defines the template, dimensions, allowed/excluded biomes or tags, height mode and offsets, support ratio, container filling, and loot settings. The two sections serve different purposes.

External biome IDs can be matched directly or grouped through `biome_compatibility.terralith`. Absent external biomes do not require installing Terralith. Template placement may replace blocks according to `post.replace_global`.

The bundled work budgets are one concurrent job, 6,000 post-processing blocks per tick, and 400 loot blocks per tick. They are configurable processing limits, not guaranteed server-performance numbers.

The ship, swamp base, and `nether_for` have separately configured structure-boss encounters. Lootr integration concerns marked Theosis containers, not ownership of every container in a structure's chunk.

For administrator approximate lookup, expand the hidden-command section in [[Commands]]. See [[Config-Structures]] for every template definition and worldgen setting.
