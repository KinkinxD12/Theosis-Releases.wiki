# Boss configuration

`enabled`, `tick_period_ticks`, and `disabled_worlds` control lifecycle. `random_spawn_minutes` sets the scheduling interval range; it does not guarantee a successful encounter each interval. `spawn` controls placement distances/height. `lava_safety` handles spawn rejection and bounded rescue searches.

`arcane_lantern` defines sanctuary/barrier geometry and checking frequency. `kits` configures individual boss abilities. `loot`, `bossbar`, `announce`, and `geyser_compatibility` control rewards and presentation. `structure_bosses` controls the ship, swamp-base, and Nether-fortress encounters, their offsets/rarities/abilities and announcement.

`ai.disengage` tunes disengagement. `dimension_caps`, `rarity_weights`, `rarity_by_tier`, and `mob_types` define available rarity/type pools and constraints; they are not one universal spawn probability. `troll` adds special encounter types through a percentage chance. `scaling` sets rarity health/damage multipliers. `phase50` controls the half-health transition. See [[Bosses-and-Variants]].

## Complete bundled defaults

These are parsed from the reviewed source defaults. YAML comments are omitted; values and nesting are retained. Your installed configuration may differ.

### `bosses.yml`

```yaml
bosses:
  enabled: true
  tick_period_ticks: 10
  disabled_worlds: []
  lava_safety:
    enabled: true
    prevent_spawns_below_lava: true
    rescue_radius: 18
    vertical_search: 10
    search_attempts: 96
    player_search_radius: 96.0
    player_destination_radius: 8
    rescue_cooldown_ticks: 20
  arcane_lantern:
    enabled: true
    vertical_radius: 8
    barrier_margin_blocks: 4.0
    barrier_check_ticks: 4
  random_spawn_minutes:
    min: 30
    max: 55
  kits:
    slime:
      boss_size: 4
      minions_count: 3
      slam_cooldown_ms: 8500
      fang_cooldown_ms: 7500
      fang_count: 8
    magma_cube:
      size: 8
      slam_cooldown_ms: 6500
      slam_radius: 8.0
      slam_damage: 4.0
      ranged_buff_ticks: 80
      split_count: 4
      split_damage: 5.0
    ghast:
      scale: 1.8
      meteor_cooldown_ms: 9500
      meteor_count: 5
      wail_cooldown_ms: 18000
      wail_radius: 20.0
      wail_ticks: 60
      vortex_cooldown_ms: 15000
    zombie:
      scale: 1.45
      grasp_cooldown_ms: 7000
      phase2_minions: 3
    pillager:
      ravager_health: 58.0
      volley_cooldown_ms: 9200
      ice_freeze_ticks: 90
      ice_slow_ticks: 55
      phase2_skeletons: 3
    skeleton:
      volley_cooldown_ms: 9000
      volley_arrows: 4
      arrow_effects:
      - POISON
      - LEVITATION
      - FIRE
      effect_chance: 0.7
      poison_ticks: 60
      levitation_ticks: 32
      fire_ticks: 70
      teleport_cooldown_ms: 11000
      phase2_axe_minions: 3
    spider:
      scale: 1.65
      web_cooldown_ms: 8000
      web_ticks: 40
      vanish_cooldown_ms: 12000
      vanish_ticks: 60
      summon_cooldown_ms: 17000
      summon_count: 3
      max_minions: 5
    steve:
      lightning_cooldown_ms: 9000
      lightning_chance_percent: 35.0
      lightning_damage: 5.0
      heal_after_ms: 5000
      heal_fraction: 0.04
      block_climb:
        enabled: true
        minimum_height_gap: 1.6
        range_blocks: 3.5
        cooldown_ms: 1200
        lifetime_ticks: 600
        max_active_blocks: 8
    witch:
      health_multiplier: 0.85
      heal_threshold: 0.3
      heal_cooldown_ms: 24000
      heal_duration_ticks: 80
      heal_amplifier: 0
      rabbit_curse_cooldown_ms: 14000
      rabbit_curse_ticks: 80
      phase2_lightning_cooldown_ms: 7500
      phase2_lightning_damage: 5.0
      hex_cooldown_ms: 11000
      ritual_cooldown_ms: 9000
      ritual_radius: 3.2
      ritual_damage: 4.0
    blaze:
      scale: 1.5
      shield_cooldown_ms: 15000
      shield_ticks: 100
      shield_radius: 3.5
      flamethrower_cooldown_ms: 10000
      flamethrower_damage: 1.5
      supernova_radius: 8.0
      supernova_damage: 8.0
    zombified_piglin:
      scale: 1.35
      horde_cooldown_ms: 14000
      horde_count: 4
      fanatic_damage: 4.0
      non_gold_damage_multiplier: 2.0
      frenzy_per_stage: 0.07
    hoglin:
      scale: 1.6
      charge_cooldown_ms: 10000
      charge_damage: 7.0
      stomp_cooldown_ms: 8500
      stomp_radius: 6.0
      ranged_damage_reduction: 0.7
    phantom:
      size: 10
      dive_cooldown_ms: 12000
      dive_radius: 5.0
      dive_damage: 5.0
      orb_cooldown_ms: 8500
      orb_count: 3
      minion_count: 3
    vindicator:
      scale: 1.25
      shield_cooldown_ticks: 160
      bleed_damage: 0.75
      blink_min_distance: 10.0
      blink_damage: 5.0
      whirlwind_cooldown_ms: 9500
      whirlwind_damage: 5.0
  loot:
    theosis_item_chance: 0.8
    clear_vanilla_drops: false
    slime_child_item_chance: 0.12
  bossbar:
    radius_blocks: 64
  geyser_compatibility:
    enabled: true
    radar_interval_ms: 1000
  structure_bosses:
    enabled: true
    announce:
      radius_blocks: 96
      sound: ITEM_GOAT_HORN_SOUND_1
      sound_volume: 1.0
      sound_pitch: 0.72
      sound_category: HOSTILE
    ship:
      enabled: true
      type: SKELETON
      spawn_offset:
        x: 16
        y: 7
        z: 12
      spawn_search_radius: 10
      rarity_weights:
        RARE: 70
        EPIC: 30
      teleport_cooldown_ms: 9000
      slash_cooldown_ms: 5500
      summon_cooldown_ms: 15000
      summon_count: 2
      max_minions: 5
      keep_on_ship: true
      leash_margin_blocks: 3
      fall_tolerance_blocks: 4
    swamp_base:
      enabled: true
      type: VINDICATOR
      spawn_offset:
        x: 8
        y: 4
        z: 8
      spawn_search_radius: 8
      rarity_weights:
        RARE: 75
        EPIC: 25
      leap_cooldown_ms: 7500
      summon_cooldown_ms: 17000
      summon_count: 3
      max_minions: 5
    nether_for:
      enabled: true
      types:
      - WITHER_SKELETON
      - MAGMA_CUBE
      spawn_offset:
        x: 12
        y: 4
        z: 12
      spawn_search_radius: 10
      rarity_weights:
        RARE: 65
        EPIC: 35
      fireball_cooldown_ms: 6500
      magma_leap_cooldown_ms: 5200
      summon_cooldown_ms: 15000
      summon_count: 3
      max_minions: 6
  ai:
    disengage:
      enabled: true
      radius_blocks: 48
  announce:
    radius_blocks: 128
    actionbar: true
    sound: BLOCK_END_PORTAL_SPAWN
    sound_volume: 0.85
    sound_pitch: 0.65
    sound_category: HOSTILE
    beam_enabled: true
    beam_duration_ticks: 120
    beam_step_y: 2
  spawn:
    min_distance: 24
    max_distance: 64
    nether_max_y: 125
  dimension_caps:
    overworld: MYTHIC
    nether: MYTHIC
    end: MYTHIC
  rarity_weights:
    overworld:
      COMMON: 45
      UNCOMMON: 30
      RARE: 18
      EPIC: 7
    nether:
      UNCOMMON: 35
      RARE: 35
      EPIC: 30
    end:
      RARE: 35
      EPIC: 40
      MYTHIC: 25
  mob_types:
    overworld:
    - SLIME
    - SKELETON
    - ZOMBIE
    - PILLAGER
    - WITCH
    - SPIDER
    - ZOMBIFIED_PIGLIN
    - PHANTOM
    - VINDICATOR
    - STEVE
    nether:
    - WITHER_SKELETON
    - MAGMA_CUBE
    - GHAST
    - BLAZE
    - WITCH
    - ZOMBIFIED_PIGLIN
    - HOGLIN
    - ENDERMAN
    - SPIDER
    - STEVE
    end:
    - SHULKER
    - ENDERMAN
    - PHANTOM
    - STEVE
  troll:
    enabled: true
    chance_percent: 4.0
    types:
    - BEE
    - PANDA
    - POLAR_BEAR
    - SHEEP
  scaling:
    health_multiplier:
      COMMON: 1.8
      UNCOMMON: 2.0
      RARE: 2.5
      EPIC: 3.0
      MYTHIC: 3.0
    damage_multiplier:
      COMMON: 1.2
      UNCOMMON: 1.3
      RARE: 1.4
      EPIC: 1.6
      MYTHIC: 1.9
  phase50:
    enabled: true
    radius: 5.0
    knockback: 1.15
    speed_amp: 1
    strength_amp: 0
  rarity_by_tier:
    '1':
      COMMON: 100
    '2':
      COMMON: 70
      UNCOMMON: 30
    '3':
      UNCOMMON: 65
      RARE: 35
    '4':
      EPIC: 98
      MYTHIC: 2
    '5':
      MYTHIC: 85
      EPIC: 15
```
