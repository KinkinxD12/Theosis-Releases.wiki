# Structure configuration

`structures.enabled` gates the module. `biome_compatibility.terralith` maps external namespaced IDs into vanilla biome groups used by filters; keep IDs exact. `performance` bounds concurrent jobs and post-placement/loot work per tick. `post.replace_global` changes matching template blocks after placement, so review it carefully when designing templates.

`worldgen` controls exact allowed world names, new/old chunk processing, attempt chances/counts, margins, distance from spawn/other structures, terrain water/slope/air/support checks, and player-block heuristics. Its `towers` map enables and weights candidate IDs. The separate `structures.towers` map defines template files, environments, biome filters, placement height/offsets, support, containers, and loot. See [[Structures]] for the complete structure list. Terrain checks reduce unsuitable placement; they are not a land-claim permission system.

## Complete bundled defaults

These are parsed from the reviewed source defaults. YAML comments are omitted; values and nesting are retained. Your installed configuration may differ.

### `structures.yml`

```yaml
structures:
  enabled: true
  biome_compatibility:
    terralith:
      enabled: true
      DESERT:
      - terralith:ancient_sands
      - terralith:desert_canyon
      - terralith:desert_oasis
      - terralith:desert_spires
      - terralith:gravel_desert
      - terralith:lush_desert
      - terralith:sandstone_valley
      - terralith:red_oasis
      BADLANDS:
      - terralith:bryce_canyon
      - terralith:painted_mountains
      - terralith:savanna_badlands
      - terralith:warped_mesa
      - terralith:white_mesa
      JUNGLE:
      - terralith:amethyst_canyon
      - terralith:amethyst_rainforest
      - terralith:jungle_mountains
      - terralith:rocky_jungle
      - terralith:tropical_jungle
      FOREST:
      - terralith:cloud_forest
      - terralith:forested_highlands
      - terralith:lavender_forest
      - terralith:lush_valley
      - terralith:mirage_isles
      - terralith:shield
      - terralith:temperate_highlands
      - terralith:yosemite_lowlands
      BIRCH_FOREST:
      - terralith:birch_taiga
      DARK_FOREST:
      - terralith:moonlight_grove
      - terralith:moonlight_valley
      FLOWER_FOREST:
      - terralith:lavender_valley
      - terralith:sakura_grove
      - terralith:sakura_valley
      SNOWY_PLAINS:
      - terralith:alpha_islands_winter
      - terralith:frozen_cliffs
      - terralith:glacial_chasm
      - terralith:snowy_badlands
      - terralith:snowy_cherry_grove
      - terralith:snowy_maple_forest
      - terralith:snowy_shield
      - terralith:wintry_lowlands
      SNOWY_TAIGA:
      - terralith:alpine_grove
      - terralith:siberian_grove
      - terralith:siberian_taiga
      - terralith:wintry_forest
      PLAINS:
      - terralith:alpha_islands
      - terralith:blooming_plateau
      - terralith:blooming_valley
      - terralith:brushland
      - terralith:cold_shrubland
      - terralith:highlands
      - terralith:rocky_shrubland
      - terralith:shield_clearing
      - terralith:steppe
      - terralith:valley_clearing
      SAVANNA:
      - terralith:arid_highlands
      - terralith:ashen_savanna
      - terralith:fractured_savanna
      - terralith:hot_shrubland
      - terralith:savanna_slopes
      SWAMP:
      - terralith:orchid_swamp
      - terralith:ice_marsh
      DEEP_OCEAN:
      - terralith:deep_warm_ocean
      RIVER:
      - terralith:warm_river
      BEACH:
      - terralith:gravel_beach
  performance:
    max_concurrent_jobs: 1
    delay_ticks_after_place: 1
    post_blocks_per_tick: 6000
    loot_blocks_per_tick: 400
  post:
    replace_global:
    - from: STRUCTURE_BLOCK
      to: AIR
    - from: STONE
      to: AIR
  worldgen:
    enabled: true
    allowed_worlds:
    - world
    - world_nether
    - world_the_end
    spawn_in_new_chunks: true
    spawn_in_old_chunks: true
    chunk_chance_new: 0.18
    chunk_chance_old: 0.006
    attempts_per_chunk: 3
    origin_margin_blocks: 3
    min_distance_from_spawn_blocks: 200
    min_distance_between_structures_blocks: 800
    avoid_water_surface: true
    max_water_surface_ratio: 0.1
    reject_player_made_support: true
    disallowed_biomes:
    - RIVER
    - OCEAN
    - DEEP_OCEAN
    - COLD_OCEAN
    - DEEP_COLD_OCEAN
    - FROZEN_OCEAN
    - DEEP_FROZEN_OCEAN
    - LUKEWARM_OCEAN
    - DEEP_LUKEWARM_OCEAN
    - WARM_OCEAN
    - BEACH
    - STONY_SHORE
    site_samples: 12
    max_slope_blocks: 4
    nether_max_slope_blocks: 8
    air_checks: 90
    max_solid_hits: 18
    nether_air_checks: 180
    nether_max_solid_hits: 24
    nether_open_height_blocks: 20
    check_player_blocks: true
    player_block_samples: 60
    max_player_block_hits: 10
    towers:
      tower:
        enabled: true
        weight: 20
      tower_frost:
        enabled: true
        weight: 20
      tower_desert:
        enabled: true
        weight: 20
      molino_medieval:
        enabled: true
        weight: 10
      medieval_tower:
        enabled: true
        weight: 16
      end_tower:
        enabled: true
        weight: 8
      darktower:
        enabled: true
        weight: 20
      nether_for:
        enabled: true
        weight: 40
      tower_jungle:
        enabled: true
        weight: 20
      airship:
        enabled: true
        weight: 30
      swamp_base:
        enabled: true
        weight: 60
      ship:
        enabled: true
        weight: 12
  towers:
    end_tower:
      file: END_TOWER.nbt
      environments:
      - THE_END
      biome_tags:
      - THE_END
      - END_HIGHLANDS
      - END_MIDLANDS
      - SMALL_END_ISLANDS
      - END_BARRENS
      fill_containers: true
      y_mode: END_ISLAND
      y_offset: 1
      min_ground_y: 58
      require_top_block: END_STONE
      require_support_ratio: 0.66
      loot:
        enabled: true
        level: 3
        gems_max_tier: 2
    tower_desert:
      file: Tower_Desert.nbt
      environments:
      - NORMAL
      biome_tags:
      - DESERT
      - BADLANDS
      - ERODED_BADLANDS
      - WOODED_BADLANDS
      fill_containers: true
      y_mode: SURFACE
      y_offset: -1
      require_support_ratio: 0.55
      loot:
        enabled: true
        level: 2
        gems_max_tier: 1
    tower_jungle:
      file: Tower_Jungle.nbt
      environments:
      - NORMAL
      biome_tags:
      - JUNGLE
      - BAMBOO_JUNGLE
      - SPARSE_JUNGLE
      fill_containers: true
      y_mode: SURFACE
      y_offset: -1
      require_support_ratio: 0.55
      loot:
        enabled: true
        level: 2
        gems_max_tier: 2
    tower:
      file: Tower.nbt
      environments:
      - NORMAL
      biome_tags:
      - FOREST
      - BIRCH
      - BIRCH_FOREST
      - OLD_GROWTH_BIRCH_FOREST
      fill_containers: true
      y_mode: SURFACE
      y_offset: -1
      require_support_ratio: 0.55
      loot:
        enabled: true
        level: 2
        gems_max_tier: 1
    tower_frost:
      file: Tower_Frost.nbt
      environments:
      - NORMAL
      biome_tags:
      - FROZEN_PEAKS
      - SNOWY_PLAINS
      - SNOWY_TAIGA
      - SNOWY_SLOPES
      - FROZEN_RIVER
      - SNOWY_PLAINS
      - SNOWY_BEACH
      - ICE_SPIKES
      fill_containers: true
      y_mode: SURFACE
      y_offset: -1
      require_support_ratio: 0.55
      loot:
        enabled: true
        level: 2
        gems_max_tier: 1
    molino_medieval:
      file: molino_medieval.nbt
      environments:
      - NORMAL
      biome_tags:
      - FLOWER_FOREST
      - MUSHROOM_FIELDS
      - SAVANNA
      - WINDSWEPT_SAVANNA
      - DARK_FOREST
      fill_containers: true
      y_mode: SURFACE
      y_offset: 1
      require_support_ratio: 0.55
      loot:
        enabled: true
        level: 2
        gems_max_tier: 1
    medieval_tower:
      file: medieval_tower.nbt
      environments:
      - NORMAL
      biome_tags:
      - PLAINS
      - OLD_GROWTH_PINE_TAIGA
      - OLD_GROWTH_SPRUCE_TAIGA
      - MEADOW
      - WINDSWEPT_FOREST
      fill_containers: true
      y_mode: SURFACE
      y_offset: -1
      require_support_ratio: 0.55
      loot:
        enabled: true
        level: 2
        gems_max_tier: 1
    airship:
      file: Airship.nbt
      environments:
      - NORMAL
      excluded_biome_tags:
      - SWAMP
      fill_containers: true
      ignore_global_disallowed_biomes: true
      y_mode: SURFACE
      y_offset: 72
      require_support_ratio: 0.0
      loot:
        enabled: true
        level: 2
        gems_max_tier: 2
    swamp_base:
      file: Swamp_base.nbt
      environments:
      - NORMAL
      biome_tags:
      - SWAMP
      - MANGROVE_SWAMP
      chunk_chance_new: 0.3
      chunk_chance_old: 0.04
      min_distance_between_structures_blocks: 300
      fill_containers: true
      y_mode: SURFACE
      y_offset: -3
      require_support_ratio: 0.2
      support_search_depth: 6
      allow_water_surface: true
      loot:
        enabled: true
        level: 2
        gems_max_tier: 2
    ship:
      file: ship.nbt
      environments:
      - NORMAL
      biome_tags:
      - DEEP_OCEAN
      - DEEP_COLD_OCEAN
      - DEEP_FROZEN_OCEAN
      - DEEP_LUKEWARM_OCEAN
      - WARM_OCEAN
      - FROZEN_OCEAN
      fill_containers: true
      y_mode: SURFACE
      y_offset: -1
      require_support_ratio: 0.0
      ignore_global_disallowed_biomes: true
      allow_water_surface: true
      loot:
        enabled: true
        level: 2
        gems_max_tier: 1
    darktower:
      file: Darktower.nbt
      environments:
      - NETHER
      biome_tags:
      - NETHER_ALL
      fill_containers: true
      y_mode: SURFACE
      y_offset: 0
      require_support_ratio: 0.3
      loot:
        enabled: true
        level: 2
        gems_max_tier: 2
    nether_for:
      file: Nether_For.nbt
      environments:
      - NETHER
      biome_tags:
      - NETHER_ALL
      fill_containers: true
      y_mode: SURFACE
      y_offset: 0
      require_support_ratio: 0.35
      loot:
        enabled: true
        level: 2
        gems_max_tier: 2
```
