# Perks

Perks are implemented item abilities, controlled by `perks.yml`. They have equipment-category and rarity restrictions, configurable levels/weights, and ability-specific runtime settings. Their trigger may be passive equipment use, an attack, mining, movement, blocking, or sneaking; read the entry's in-game description and settings together.

Use the Arcane Chisel for survival editing, or the administrator hub/command for administrative editing. Loot generation has its own hard/category limits and retry budget, so a maximum perk count is not a promise that every item receives that many compatible perks.

The following **99 entries** come directly from the bundled registry. Descriptions reproduce the bundled English player-facing text with formatting removed; placeholders represent values filled by the plugin. The accompanying YAML is the exact configuration and is the reference for tunable numbers. These are existing ability IDs, not a way to script arbitrary new abilities.

See [[Config-Perks]] for global settings and [[Configuration-Notes]] for the additional code-registered Last Stand entry.

## Catalog

| ID | Minimum rarity | Maximum level | Categories |
| --- | --- | --- | --- |
| `theosis:lava_walk` | UNCOMMON | 3 | BOOTS |
| `theosis:step_high` | UNCOMMON | 5 | BOOTS |
| `theosis:torch_placer` | UNCOMMON | 1 | PICKAXE, SHOVEL, HOE, AXE |
| `theosis:aqua_gills` | RARE | 3 | HELMET |
| `theosis:area_miner` | COMMON | 25 | PICKAXE, SHOVEL |
| `theosis:auto_feed` | EPIC | 1 | HELMET |
| `theosis:chest_elytra` | MYTHIC | 1 | CHESTPLATE |
| `theosis:nightwatch` | RARE | 1 | HELMET |
| `theosis:berserker_haste` | COMMON | 3 | SWORD, AXE |
| `theosis:reapers_harvest` | UNCOMMON | 3 | SWORD |
| `theosis:executors_bounty` | RARE | 1 | SWORD |
| `theosis:blind_spot` | RARE | 1 | SWORD |
| `theosis:venomous_veins` | UNCOMMON | 3 | SWORD |
| `theosis:shattering_thrust` | COMMON | 2 | SWORD |
| `theosis:echo_strike` | UNCOMMON | 2 | SWORD |
| `theosis:gravity_well` | RARE | 1 | SWORD |
| `theosis:gale_force` | EPIC | 3 | SWORD |
| `theosis:kinetic_parry` | UNCOMMON | 1 | SWORD |
| `theosis:void_tether` | EPIC | 1 | SWORD |
| `theosis:enemy_sense` | RARE | 1 | HELMET |
| `theosis:flight_boots` | MYTHIC | 1 | BOOTS |
| `theosis:thorns_lite` | COMMON | 3 | CHESTPLATE |
| `theosis:soulbound` | UNCOMMON | 1 | HELMET, CHESTPLATE, LEGGINGS, BOOTS, SWORD, AXE, PICKAXE, SHOVEL, HOE, BOW, CROSSBOW, TRIDENT, MACE, POLEARM |
| `theosis:flame_touch` | UNCOMMON | 1 | PICKAXE, SHOVEL, AXE |
| `theosis:fire_ward` | UNCOMMON | 3 | CHESTPLATE, LEGGINGS |
| `theosis:clarity` | COMMON | 3 | HELMET |
| `theosis:crit_axe` | COMMON | 3 | AXE |
| `theosis:max_health` | COMMON | 3 | HELMET, CHESTPLATE, LEGGINGS, BOOTS |
| `theosis:harvester` | RARE | 2 | HOE |
| `theosis:lifesteal_absorb` | COMMON | 4 | SWORD, AXE, TRIDENT, MACE, POLEARM |
| `theosis:lightweight` | COMMON | 2 | PICKAXE, SHOVEL, HOE |
| `theosis:reflect_projectiles` | COMMON | 1 | SHIELD |
| `theosis:shield_bash` | UNCOMMON | 1 | SHIELD |
| `theosis:ward_aura` | COMMON | 1 | SHIELD |
| `theosis:fortress_step` | COMMON | 2 | SHIELD |
| `theosis:endurance_mount` | UNCOMMON | 1 (code default) | HORSE_ARMOR |
| `theosis:war_mount` | COMMON | 1 (code default) | HORSE_ARMOR |
| `theosis:pegasus_mount` | MYTHIC | 1 | HORSE_ARMOR |
| `theosis:gravity_crush` | RARE | 1 | MACE |
| `theosis:guard_break` | RARE | 1 | MACE |
| `theosis:overheat` | RARE | 1 | MACE |
| `theosis:hemorrhage` | RARE | 3 | BOW |
| `theosis:splitshot` | UNCOMMON | 3 | BOW |
| `theosis:quiver_mastery` | EPIC | 3 | BOW |
| `theosis:hunters_aim` | RARE | 2 | BOW |
| `theosis:hawk_eye` | UNCOMMON | 2 | BOW |
| `theosis:swiftstep` | COMMON | 2 | LEGGINGS |
| `theosis:paso_agil` | RARE | 1 | LEGGINGS |
| `theosis:enderblock` | UNCOMMON | 1 | LEGGINGS |
| `theosis:light_step` | COMMON | 3 | LEGGINGS |
| `theosis:herbal_ward` | COMMON | 1 | LEGGINGS |
| `theosis:swift_leggings` | COMMON | 1 | LEGGINGS |
| `theosis:sturdy_grip` | COMMON | 1 | PICKAXE, SHOVEL, AXE, HOE |
| `theosis:campfire_spirit` | COMMON | 1 | CHESTPLATE, LEGGINGS |
| `theosis:iron_stomach` | COMMON | 1 | HELMET |
| `theosis:quick_hands` | COMMON | 1 | SHOVEL |
| `theosis:spring_legs` | COMMON | 1 | LEGGINGS |
| `theosis:second_wind` | UNCOMMON | 1 | LEGGINGS |
| `theosis:guard_breaker` | RARE | 1 | AXE, MACE |
| `theosis:vacuum_pop` | COMMON | 1 | PICKAXE, SHOVEL, AXE |
| `theosis:rhythm_miner` | UNCOMMON | 1 | PICKAXE, SHOVEL, AXE |
| `theosis:prospector_ping` | UNCOMMON | 1 | PICKAXE, SHOVEL, AXE |
| `theosis:dura_negate` | UNCOMMON | 1 | PICKAXE, SHOVEL, AXE, HOE |
| `theosis:tool_affinity` | COMMON | 1 | PICKAXE, SHOVEL, AXE |
| `theosis:knockback_brace` | COMMON | 1 | CHESTPLATE |
| `theosis:threat_ping` | COMMON | 1 | CHESTPLATE |
| `theosis:harpoon_tug` | UNCOMMON | 1 | TRIDENT, POLEARM |
| `theosis:glancing_plate` | UNCOMMON | 1 | CHESTPLATE |
| `theosis:adrenal_pulse` | COMMON | 1 | CHESTPLATE |
| `theosis:cleanse_stitch` | UNCOMMON | 1 | CHESTPLATE |
| `theosis:mark_prey` | COMMON | 1 | TRIDENT |
| `theosis:wet_work` | COMMON | 1 | TRIDENT |
| `theosis:tendon_nick` | COMMON | 1 | TRIDENT |
| `theosis:ricochet_recall` | UNCOMMON | 1 | TRIDENT |
| `theosis:lunge` | UNCOMMON | 1 | TRIDENT |
| `theosis:keep_distance` | COMMON | 1 | TRIDENT |
| `theosis:precise_strike` | COMMON | 1 | TRIDENT |
| `theosis:piercing_tip` | UNCOMMON | 1 | TRIDENT |
| `theosis:parry_step` | UNCOMMON | 1 | TRIDENT, POLEARM |
| `theosis:impale` | RARE | 1 | TRIDENT, POLEARM |
| `theosis:aqua_lance` | COMMON | 1 | TRIDENT |
| `theosis:hunters_mark` | COMMON | 1 | TRIDENT, POLEARM |
| `theosis:reel_step` | UNCOMMON | 1 | TRIDENT, POLEARM |
| `theosis:anchor_plate` | UNCOMMON | 1 | CHESTPLATE |
| `theosis:abyssal_ward` | MYTHIC | 1 | HELMET |
| `theosis:seismic_slam` | COMMON | 3 | MACE |
| `theosis:pressure_point` | COMMON | 1 | TRIDENT |
| `theosis:windstep` | COMMON | 1 | BOOTS |
| `theosis:deep_focus` | EPIC | 1 | HELMET |
| `theosis:martial_whirlwind` | RARE | 1 | POLEARM |
| `theosis:warsteed` | RARE | 1 | POLEARM |
| `theosis:storm_javelin` | RARE | 3 | POLEARM |
| `theosis:piercing_gale` | COMMON | 3 | POLEARM |
| `theosis:thunder_charge` | RARE | 3 | POLEARM |
| `theosis:foragers_spear` | COMMON | 3 | POLEARM |
| `theosis:guardian_thrust` | RARE | 3 | POLEARM |
| `theosis:beacon_point` | EPIC | 2 | POLEARM |
| `theosis:cave_light` | COMMON | 1 | POLEARM |
| `theosis:voidpiercer` | MYTHIC | 1 | POLEARM |

## `theosis:lava_walk`

- **Level 1:** Lava Walk I: walk over a small lava area.
- **Level 2:** Lava Walk II: walk over a medium lava area.
- **Level 3:** Lava Walk III: walk over a large lava area.

<details>
<summary>Default settings</summary>

```yaml
theosis:lava_walk:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 3
  weight: 10
  categories:
  - BOOTS
  worlds_blacklist: []
  dimensions_allow:
  - OVERWORLD
  - NETHER
  - END
  settings:
    radius_per_level:
      '1': 2
      '2': 4
      '3': 5
    revert_ticks: 120
    hot_floor_immunity: true
    source_lava_only: true
```

</details>

## `theosis:step_high`

- **Level 1:** Step Assist, step up 1 block without jumping.
- **Level 2:** Step Assist II - step up 2 blocks without jumping.
- **Level 3:** Step Assist III - step up 3 blocks without jumping.
- **Level 4:** Step Assist IV - step up 4 blocks without jumping.
- **Level 5:** Step Assist V - step up 5 blocks without jumping.

<details>
<summary>Default settings</summary>

```yaml
theosis:step_high:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 5
  weight: 12
  categories:
  - BOOTS
  worlds_blacklist: []
  dimensions_allow:
  - OVERWORLD
  - NETHER
  - END
  settings:
    step_height_add: 0.4
  levels:
    1:
      step_height_add: 0.4
    2:
      step_height_add: 1.5
    3:
      step_height_add: 2.5
    4:
      step_height_add: 3.5
    5:
      step_height_add: 4.5
  rarity_level_caps:
    COMMON: 1
    UNCOMMON: 1
    RARE: 2
    EPIC: 3
    MYTHIC: 5
  rarity_level_weights:
    COMMON:
      1: 100
    UNCOMMON:
      1: 100
    RARE:
      1: 85
      2: 15
    EPIC:
      1: 76
      2: 22
      3: 2
    MYTHIC:
      1: 650
      2: 250
      3: 70
      4: 25
      5: 5
```

</details>

## `theosis:torch_placer`

- **Level 1:** Places torches. Consumes %s durability

<details>
<summary>Default settings</summary>

```yaml
theosis:torch_placer:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 12
  categories:
  - PICKAXE
  - SHOVEL
  - HOE
  - AXE
  worlds_blacklist: []
  dimensions_allow:
  - OVERWORLD
  - NETHER
  - END
  settings:
    durability_cost: 3
    require_not_sneaking: true
    consume_torch_item: false
    cooldown_ms: 500
    suppress_marked_torch_drops: true
    ignore_interactable_blocks: true
    drop_suppress_window_ms: 1500
    play_sound: true
```

</details>

## `theosis:aqua_gills`

- **Level 1:** Breathe underwater I.
- **Level 2:** Breathe underwater III.
- **Level 3:** Breathe underwater III.

<details>
<summary>Default settings</summary>

```yaml
theosis:aqua_gills:
  enabled: true
  min_rarity: RARE
  max_level: 3
  weight: 10
  categories:
  - HELMET
  worlds_blacklist: []
  dimensions_allow:
  - OVERWORLD
  - NETHER
  - END
  settings:
    refresh_ticks: 5
    effect_duration_ticks: 300
    ambient: true
    show_particles: false
    show_icon: false
    dolphins_grace_amplifier_level_2: 0
    night_vision_amplifier_level_3: 0
```

</details>

## `theosis:area_miner`

- **Combo:** Excavation: ({width}×{depth}) (SHIFT=1×1)

<details>
<summary>Default settings</summary>

```yaml
theosis:area_miner:
  enabled: true
  min_rarity: COMMON
  max_level: 25
  weight: 10
  categories:
  - PICKAXE
  - SHOVEL
  worlds_blacklist: []
  dimensions_allow:
  - OVERWORLD
  - NETHER
  - END
  settings:
    max_extra_blocks: 120
  conflicts_with:
  - theosis:flame_touch
```

</details>

## `theosis:auto_feed`

- **Level 1:** Auto‑eat at 4 hunger shanks.

<details>
<summary>Default settings</summary>

```yaml
theosis:auto_feed:
  enabled: true
  min_rarity: EPIC
  max_level: 1
  weight: 10
  categories:
  - HELMET
  worlds_blacklist: []
  dimensions_allow:
  - OVERWORLD
  - NETHER
  - END
  settings:
    refresh_ticks: 5
    trigger_food_level: 8
    eat_cooldown_ms: 250
    include_hotbar: true
    include_offhand: true
    prefer_small_waste: true
    play_sound: true
```

</details>

## `theosis:chest_elytra`

- **Level 1:** Glide like an Elytraw (without wearing an Elytra)

<details>
<summary>Default settings</summary>

```yaml
theosis:chest_elytra:
  enabled: true
  min_rarity: MYTHIC
  max_level: 1
  weight: 4
  categories:
  - CHESTPLATE
  settings:
    activation_mode: DOUBLE_JUMP
    refresh_ticks: 5
    cooldown_ms: 700
    pending_activation_ms: 450
    double_jump_require_airborne: true
    check_upward_velocity: false
    max_upward_velocity_to_activate: 0.25
    apply_boost_on_activate: true
    boost_forward: 0.2
    boost_up: 0.01
    play_sound: false
```

</details>

## `theosis:nightwatch`

- **Level 1:** Grants night vision while worn.

<details>
<summary>Default settings</summary>

```yaml
theosis:nightwatch:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 10
  categories:
  - HELMET
  worlds_blacklist: []
  settings:
    refresh_ticks: 10
    remove_grace_ticks: 30
```

</details>

## `theosis:berserker_haste`

- **Level 1:** Light rage: Haste I + Strength I (4s, CD 12s)
- **Level 2:** Berserker rage: Haste II + Strength II (4s, CD 10s)
- **Level 3:** Maximum rage: Haste III + Strength III (4s, CD 8s)

<details>
<summary>Default settings</summary>

```yaml
theosis:berserker_haste:
  enabled: true
  min_rarity: COMMON
  max_level: 3
  weight: 12
  categories:
  - SWORD
  - AXE
  worlds_blacklist: []
  settings:
    duration_ticks_level_1: 80
    duration_ticks_level_2: 80
    duration_ticks_level_3: 80
    cooldown_seconds_level_1: 12
    cooldown_seconds_level_2: 10
    cooldown_seconds_level_3: 8
    play_sound: true
    rarity_level_caps:
      COMMON: 1
      UNCOMMON: 1
      RARE: 2
      EPIC: 2
      MYTHIC: 3
```

</details>

## `theosis:reapers_harvest`

- **Level 1:** Critical hits can harvest extra XP (I)
- **Level 2:** Critical hits can harvest extra XP (II)
- **Level 3:** Critical hits can harvest extra XP (III)

<details>
<summary>Default settings</summary>

```yaml
theosis:reapers_harvest:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 3
  weight: 8
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    proc_chance: 0.24
    xp_amount_level_1: 2
    xp_amount_level_2: 4
    xp_amount_level_3: 6
    require_crit: true
    play_sound: true
    cooldown_ms: 0
```

</details>

## `theosis:executors_bounty`

- **Level 1:** If you start combat against an untouched target, you can double its loot.

<details>
<summary>Default settings</summary>

```yaml
theosis:executors_bounty:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 7
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    require_full_health_target: true
    double_drop_chance: 0.2
    bonus_gold_nuggets_max: 3
```

</details>

## `theosis:blind_spot`

- **Level 1:** Attacking from behind can apply Blindness and Nausea.

<details>
<summary>Default settings</summary>

```yaml
theosis:blind_spot:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 7
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    behind_angle_deg: 60.0
    proc_chance: 0.25
    blindness_ticks: 60
    confusion_ticks: 80
    cooldown_ms: 6000
    play_sound: true
```

</details>

## `theosis:venomous_veins`

- **Level 1:** Your slashes can poison and slow the target (I)
- **Level 2:** Your slashes can poison and slow the target (II)
- **Level 3:** Your slashes can poison and slow the target (III)

<details>
<summary>Default settings</summary>

```yaml
theosis:venomous_veins:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 3
  weight: 9
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    proc_chance_by_level:
      1: 0.18
      2: 0.26
      3: 0.34
    poison_ticks_by_level:
      1: 100
      2: 140
      3: 180
    poison_ticks: 100
    poison_amplifier: 0
    fallback_poison_damage_per_second: 1.0
    slowness_ticks_by_level:
      1: 60
      2: 90
      3: 120
    slowness_ticks: 60
    slowness_amplifier: 0
    play_sound: true
```

</details>

## `theosis:shattering_thrust`

- **Level 1:** Your thrusts deal more damage to armored enemies (I)
- **Level 2:** Your thrusts deal more damage to armored enemies (II)

<details>
<summary>Default settings</summary>

```yaml
theosis:shattering_thrust:
  enabled: true
  min_rarity: COMMON
  max_level: 2
  weight: 9
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    bonus_damage_level_1: 1.5
    bonus_damage_level_2: 3.0
    bonus_true_damage_no_armor: 2.5
```

</details>

## `theosis:echo_strike`

- **Level 1:** Your strikes can echo and repeat half the impact (I)
- **Level 2:** Your strikes can echo and repeat half the impact (II)

<details>
<summary>Default settings</summary>

```yaml
theosis:echo_strike:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 2
  weight: 8
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    proc_chance_level_1: 0.16
    proc_chance_level_2: 0.24
    delay_ticks_level_1: 10
    delay_ticks_level_2: 8
    echo_damage_multiplier: 0.5
    play_sound: true
```

</details>

## `theosis:gravity_well`

- **Level 1:** Every few strikes, you tear your enemies apart.

<details>
<summary>Default settings</summary>

```yaml
theosis:gravity_well:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 6
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    hits_required: 4
    pull_radius: 4.0
    pull_strength: 0.35
    cooldown_ms: 12000
    affect_players: true
    particles: true
    play_sound: true
```

</details>

## `theosis:gale_force`

- **Level 1:** Holding left-click unleashes a sweeping gale (I)
- **Level 2:** Holding left-click unleashes a sweeping gale (II)
- **Level 3:** Holding left-click unleashes a sweeping gale (III)

<details>
<summary>Default settings</summary>

```yaml
theosis:gale_force:
  enabled: true
  min_rarity: EPIC
  max_level: 3
  weight: 5
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    proc_chance_level_1: 0.15
    proc_chance_level_2: 0.25
    proc_chance_level_3: 0.35
    range_level_1: 6.0
    range_level_2: 8.0
    range_level_3: 10.0
    damage_multiplier_level_1: 0.3
    damage_multiplier_level_2: 0.45
    damage_multiplier_level_3: 0.6
    knockback_level_1: 0.3
    knockback_level_2: 0.5
    knockback_level_3: 0.7
    show_actionbar: true
    particles: true
    play_sound: true
```

</details>

## `theosis:kinetic_parry`

- **Level 1:** If you counterattack right after taking damage, you gain speed and haste.

<details>
<summary>Default settings</summary>

```yaml
theosis:kinetic_parry:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 7
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    window_ms: 400
    duration_ticks: 60
    speed_amplifier: 1
    haste_amplifier: 0
    cooldown_ms: 12000
    show_actionbar: true
    play_sound: true
```

</details>

## `theosis:void_tether`

- **Level 1:** Shift + right-click tethers enemies or pulls you towards a block.

<details>
<summary>Default settings</summary>

```yaml
theosis:void_tether:
  enabled: true
  min_rarity: EPIC
  max_level: 1
  weight: 4
  categories:
  - SWORD
  worlds_blacklist: []
  settings:
    max_range: 16.0
    pull_strength: 1.15
    damage_on_pull: 2.0
    block_pull_strength: 1.4
    cooldown_ms: 14000
    show_actionbar: true
    particles: true
    play_sound: true
```

</details>

## `theosis:enemy_sense`

- **Level 1:** Sneak for 3s to mark nearby enemies for 5s. CD: 3s

<details>
<summary>Default settings</summary>

```yaml
theosis:enemy_sense:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 8
  categories:
  - HELMET
  allowed_roll_rarities:
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    charge_ticks: 60
    bedrock_charge_ticks: 20
    bedrock_move_tolerance: 1.25
    bedrock_radar_period_ticks: 5
    cooldown_ticks: 60
    glow_ticks: 100
    radius_level_1: 24.0
```

</details>

## `theosis:flight_boots`

- **Level 1:** Allows you to fly, but consumes hunger.

<details>
<summary>Default settings</summary>

```yaml
theosis:flight_boots:
  enabled: true
  min_rarity: MYTHIC
  max_level: 1
  weight: 2
  categories:
  - BOOTS
  worlds_blacklist: []
  allowed_roll_rarities:
  - MYTHIC
  settings:
    refresh_ticks: 10
    hunger_drain_every_ticks: 1
    hunger_drain_amount: 1
    disable_allowflight_fall_y: -0.8
    disable_allowflight_min_fall_distance: 3.0
    recent_flight_window_ticks: 10
    recent_flight_fall_damage_multiplier: 0.6
    small_fall_distance_threshold: 4.0
    small_fall_extra_multiplier: 0.5
```

</details>

## `theosis:thorns_lite`

- **Level 1:** 10% chance to reflect damage to the attacker.
- **Level 2:** 15% chance to reflect damage to the attacker.
- **Level 3:** 20% chance to reflect damage to the attacker.

<details>
<summary>Default settings</summary>

```yaml
theosis:thorns_lite:
  enabled: true
  min_rarity: COMMON
  max_level: 3
  weight: 10
  categories:
  - CHESTPLATE
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    chance_per_level:
    - 0.1
    - 0.15
    - 0.2
    damage_min: 1.0
    damage_max: 2.0
    damage_bonus_per_level: 0.0
    affect_players: true
    affect_mobs: true
    ignore_projectiles: false
    cooldown_ms: 0
    particles: true
    sound: true
```

</details>

## `theosis:soulbound`

- **Level 1:** Returns to you after death.

<details>
<summary>Default settings</summary>

```yaml
theosis:soulbound:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 6
  categories:
  - HELMET
  - CHESTPLATE
  - LEGGINGS
  - BOOTS
  - SWORD
  - AXE
  - PICKAXE
  - SHOVEL
  - HOE
  - BOW
  - CROSSBOW
  - TRIDENT
  - MACE
  - POLEARM
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  settings:
    play_sound: true
    show_actionbar: true
```

</details>

## `theosis:flame_touch`

- **Level 1:** Smelts certain blocks when mining.

<details>
<summary>Default settings</summary>

```yaml
theosis:flame_touch:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 7
  conflicts_with:
  - theosis:area_miner
  categories:
  - PICKAXE
  - SHOVEL
  - AXE
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  settings:
    play_sound: true
    particles: true
    ignore_if_silk_touch: false
```

</details>

## `theosis:fire_ward`

- **Level 1:** Fire damage reduction I
- **Level 2:** Fire damage reduction II
- **Level 3:** Fire damage reduction III

<details>
<summary>Default settings</summary>

```yaml
theosis:fire_ward:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 3
  weight: 8
  categories:
  - CHESTPLATE
  - LEGGINGS
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  - MYTHIC
  rarity_level_ranges:
    UNCOMMON:
      min: 1
      max: 1
    RARE:
      min: 1
      max: 1
    EPIC:
      min: 2
      max: 2
    MYTHIC:
      min: 2
      max: 3
  settings:
    level1_damage_multiplier: 0.85
    level2_damage_multiplier: 0.75
    level3_damage_multiplier: 0.65
    level1_burn_tick_reduction_pct: 25
    level2_burn_tick_reduction_pct: 50
    level3_burn_tick_reduction_pct: 75
    play_sound: false
    worlds_blacklist: []
```

</details>

## `theosis:clarity`

- **Level 1:** Void Guard I
- **Level 2:** Void Guard II
- **Level 3:** Void Guard III

<details>
<summary>Default settings</summary>

```yaml
theosis:clarity:
  enabled: true
  min_rarity: COMMON
  max_level: 3
  weight: 8
  categories:
  - HELMET
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  - EPIC
  rarity_level_ranges:
    COMMON:
      min: 1
      max: 1
    UNCOMMON:
      min: 1
      max: 1
    RARE:
      min: 3
      max: 3
    EPIC:
      min: 2
      max: 2
  settings:
    resistance_amplifier: 0
    level1_duration_ticks: 60
    level2_duration_ticks: 80
    level3_duration_ticks: 100
    level1_cooldown_ms: 12000
    level2_cooldown_ms: 10000
    level3_cooldown_ms: 8000
    particles: true
    play_sound: true
    worlds_blacklist: []
```

</details>

## `theosis:crit_axe`

- **Level 1:** [%crit_chance%%] chance to deal [%crit_damage%%] critical damage
- **Level 2:** [%crit_chance%%] chance to deal [%crit_damage%%] critical damage
- **Level 3:** [%crit_chance%%] chance to deal [%crit_damage%%] critical damage

<details>
<summary>Default settings</summary>

```yaml
theosis:crit_axe:
  enabled: true
  min_rarity: COMMON
  max_level: 3
  weight: 7
  categories:
  - AXE
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  - EPIC
  - MYTHIC
  rarity_level_ranges:
    COMMON:
      min: 1
      max: 1
    UNCOMMON:
      min: 1
      max: 1
    RARE:
      min: 2
      max: 2
    EPIC:
      min: 2
      max: 2
    MYTHIC:
      min: 3
      max: 3
  settings:
    level1_crit_chance_min: 8
    level1_crit_chance_max: 18
    level2_crit_chance_min: 10
    level2_crit_chance_max: 24
    level3_crit_chance_min: 12
    level3_crit_chance_max: 30
    level1_crit_damage_min: 45
    level1_crit_damage_max: 120
    level2_crit_damage_min: 70
    level2_crit_damage_max: 180
    level3_crit_damage_min: 100
    level3_crit_damage_max: 280
    crit_damage_hard_cap: 400
    pvp_max_extra_multiplier: 0.5
    damage_roll_bias_power: 5.0
    particles: true
    sound: true
    worlds_blacklist: []
```

</details>

## `theosis:max_health`

- **Level 1:** +%extra_hearts% ❤ max health while worn.
- **Level 2:** +%extra_hearts% ❤ max health while worn.
- **Level 3:** +%extra_hearts% ❤ max health while worn.

<details>
<summary>Default settings</summary>

```yaml
theosis:max_health:
  enabled: true
  min_rarity: COMMON
  max_level: 3
  weight: 10
  categories:
  - HELMET
  - CHESTPLATE
  - LEGGINGS
  - BOOTS
  worlds_blacklist: []
  settings:
    refresh_ticks: 20
    debug_logs: false
    total_hearts_hard_cap: 20.0
    piece_hearts_hard_cap: 5.0
    level_bonus_hearts: 0.0
    rarity_hearts:
      COMMON:
        min: 2.0
        max: 2.0
      UNCOMMON:
        min: 2.0
        max: 4.0
      RARE:
        min: 2.0
        max: 6.0
      EPIC:
        min: 4.0
        max: 6.0
      MYTHIC:
        min: 2.0
        max: 8.0
```

</details>

## `theosis:harvester`

- **Level 1:** Harvests ripe crops in area (R%radius%, max %max_break%) and replants them.
- **Level 2:** Harvests ripe crops in larger area (R%radius%, max %max_break%) and replants them.

<details>
<summary>Default settings</summary>

```yaml
theosis:harvester:
  enabled: true
  min_rarity: RARE
  max_level: 2
  weight: 8
  categories:
  - HOE
  worlds_blacklist: []
  settings:
    shift_disables: true
    include_center: true
    auto_replant: true
    max_break: 12
    radius_per_level:
      1: 1
      2: 2
    allowed_rarities:
    - RARE
```

</details>

## `theosis:lifesteal_absorb`

- **Level 1:** %proc_chance%% chance to steal %steal_pct%% of health.
- **Level 2:** %proc_chance%% chance to steal %steal_pct%% of health.
- **Level 3:** %proc_chance%% chance to steal %steal_pct%% of health.
- **Level 4:** %proc_chance%% chance to steal %steal_pct%% of health.

<details>
<summary>Default settings</summary>

```yaml
theosis:lifesteal_absorb:
  enabled: true
  min_rarity: COMMON
  max_level: 4
  weight: 9
  categories:
  - SWORD
  - AXE
  - TRIDENT
  - MACE
  - POLEARM
  worlds_blacklist: []
  settings:
    max_absorption_hearts_cap: 10.0
    max_proc_hearts_cap: 4.0
    min_proc_hearts: 0.5
    feedback:
      actionbar: true
      particles: true
      sound: true
    absorption_decay:
      enabled: true
      tick_rate: 20
      hearts_per_tick: 99.0
      grace_ms_after_proc: 7000
    level1_proc_chance_min: 18
    level1_proc_chance_max: 28
    level1_steal_pct_min: 4.0
    level1_steal_pct_max: 7.0
    level2_proc_chance_min: 22
    level2_proc_chance_max: 34
    level2_steal_pct_min: 6.0
    level2_steal_pct_max: 10.0
    level3_proc_chance_min: 26
    level3_proc_chance_max: 40
    level3_steal_pct_min: 8.0
    level3_steal_pct_max: 14.0
    level4_proc_chance_min: 30
    level4_proc_chance_max: 46
    level4_steal_pct_min: 10.0
    level4_steal_pct_max: 18.0
```

</details>

## `theosis:lightweight`

- **Level 1:** %chance%% chance to ignore durability loss on use.
- **Level 2:** %chance%% chance to ignore durability loss on use.

<details>
<summary>Default settings</summary>

```yaml
theosis:lightweight:
  enabled: true
  min_rarity: COMMON
  max_level: 2
  weight: 10
  categories:
  - PICKAXE
  - SHOVEL
  - HOE
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  settings:
    chance_by_level:
      '1': 0.25
      '2': 0.4
    rarity_level_caps:
      COMMON: 1
      UNCOMMON: 1
      RARE: 2
```

</details>

## `theosis:reflect_projectiles`

- **Level 1:** Blocking can reflect projectiles.

<details>
<summary>Default settings</summary>

```yaml
theosis:reflect_projectiles:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - SHIELD
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  - EPIC
  settings:
    cooldown_ticks: 40
    velocity_mult: 1.0
    durability_cost:
      enabled: true
      percent_of_max: 0.02
      min_damage: 1
      max_damage_per_proc: 8
```

</details>

## `theosis:shield_bash`

- **Level 1:** Sprint + block use to perform a shield bash.

<details>
<summary>Default settings</summary>

```yaml
theosis:shield_bash:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 8
  categories:
  - SHIELD
  worlds_blacklist: []
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  - MYTHIC
  settings:
    cooldown_ticks: 80
    stun_ticks: 10
    range: 3.0
    cone_deg: 80.0
    knockback: 0.9
    durability_cost:
      enabled: true
      percent_of_max: 0.02
      min_damage: 1
      max_damage_per_proc: 8
```

</details>

## `theosis:ward_aura`

- **Level 1:** While blocking, nearby allies gain Resistance.

<details>
<summary>Default settings</summary>

```yaml
theosis:ward_aura:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 7
  categories:
  - SHIELD
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - RARE
  - MYTHIC
  settings:
    tick_period: 10
    radius: 4.0
    resistance_amp: 0
    give_ticks: 40
    durability_cost:
      enabled: true
      percent_of_max: 0.02
      min_damage: 1
      every_ticks_while_active: 40
      max_damage_per_tick: 4
```

</details>

## `theosis:fortress_step`

- **Level 1:** While blocking, gain knockback resistance.
- **Level 2:** While blocking, gain strong knockback resistance and slight speed.

<details>
<summary>Default settings</summary>

```yaml
theosis:fortress_step:
  enabled: true
  min_rarity: COMMON
  max_level: 2
  weight: 8
  categories:
  - SHIELD
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  - EPIC
  incompatible_with:
  - theosis:shield_bash
  - theosis:last_stand
  settings:
    rarity_level_caps:
      COMMON: 1
      UNCOMMON: 1
      RARE: 2
      EPIC: 2
    tick_period: 5
    knockback_resist_by_level:
      '1': 0.25
      '2': 0.4
    move_speed_bonus_by_level:
      '1': 0.3
      '2': 0.7
```

</details>

## `theosis:endurance_mount`

- **Level 1:** Increases mount endurance with health boost, regeneration, and fall protection.

<details>
<summary>Default settings</summary>

```yaml
theosis:endurance_mount:
  enabled: true
  min_rarity: UNCOMMON
  max_rarity: EPIC
  weight: 12
  categories:
  - HORSE_ARMOR
  exclusive_group: mount_signature
  worlds_blacklist: []
  settings:
    tick_interval: 10
    regen_level: 1
    cancel_fall_damage: true
```

</details>

## `theosis:war_mount`

- **Level 1:** Mounted combat stance: boosts mount speed/resistance and rider strength.

<details>
<summary>Default settings</summary>

```yaml
theosis:war_mount:
  enabled: true
  min_rarity: COMMON
  max_rarity: RARE
  weight: 14
  categories:
  - HORSE_ARMOR
  exclusive_group: mount_signature
```

</details>

## `theosis:pegasus_mount`

- **Level 1:** Enables aerial flight for mounts, but flying drains the horse's health.

<details>
<summary>Default settings</summary>

```yaml
theosis:pegasus_mount:
  enabled: true
  min_rarity: MYTHIC
  max_rarity: MYTHIC
  max_level: 1
  weight: 4
  categories:
  - HORSE_ARMOR
  exclusive_group: mount_signature
  worlds_blacklist: []
  allowed_roll_rarities:
  - MYTHIC
  settings:
    tick_interval: 1
    jump_boost: 1.2
    repeat_jump_boost: 1.15
    down_speed: 0.25
    air_accel: 0.9
    max_horizontal_speed: 5.4
    flight:
      double_jump_window_ms: 450
      min_horse_health_left: 4.0
      relaunch_cooldown_ticks: 100
      startup_grace_ticks: 40
      drain_every_ticks: 20
      drain_health_base: 1.0
      drain_health_sprinting: 2.0
      fatigue_step_seconds: 4
      fatigue_extra_per_step: 0.5
```

</details>

## `theosis:gravity_crush`

- **Level 1:** Critical mace hits emit a gravity pulse that pulls nearby enemies.

<details>
<summary>Default settings</summary>

```yaml
theosis:gravity_crush:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 8
  categories:
  - MACE
  worlds_blacklist: []
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  exclusive_group: mace_signature
  settings:
    radius: 4.0
    pull_strength: 0.35
    slow_ticks: 40
    slow_amp: 1
    cooldown_ticks: 80
    require_vanilla_crit: true
```

</details>

## `theosis:guard_break`

- **Level 1:** Fully charged mace hits inflict Slowness and Weakness.

<details>
<summary>Default settings</summary>

```yaml
theosis:guard_break:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 8
  categories:
  - MACE
  worlds_blacklist: []
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  exclusive_group: mace_signature
  settings:
    cooldown_threshold: 0.95
    slow_amp: 1
    weak_amp: 1
    duration_ticks: 60
```

</details>

## `theosis:overheat`

- **Level 1:** Rapid mace hits build heat, granting a short power surge.

<details>
<summary>Default settings</summary>

```yaml
theosis:overheat:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 8
  categories:
  - MACE
  worlds_blacklist: []
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  exclusive_group: mace_signature
  settings:
    hits_required: 3
    time_window_ticks: 120
    buff_ticks: 80
    buff_damage_mult: 1.2
    buff_attack_speed_mult: 1.1
    burn_ticks: 40
    cooldown_ticks: 160
```

</details>

## `theosis:hemorrhage`

- **Level 1:** Arrows have a %chance%% chance to inflict Bleed I.
- **Level 2:** Arrows have a %chance%% chance to inflict Bleed II.
- **Level 3:** Arrows have a %chance%% chance to inflict Bleed III.

<details>
<summary>Default settings</summary>

```yaml
theosis:hemorrhage:
  enabled: true
  min_rarity: RARE
  max_level: 3
  weight: 8
  categories:
  - BOW
  worlds_blacklist: []
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  settings:
    proc_chance_by_level:
      '1': 0.2
      '2': 0.3
      '3': 0.4
    tick_period_ticks: 20
    duration_ticks_by_level:
      '1': 60
      '2': 80
      '3': 100
    damage_per_tick_by_level:
      '1': 0.5
      '2': 0.75
      '3': 1.0
    max_stacks: 2
    refresh_instead_of_stack: false
```

</details>

## `theosis:splitshot`

- **Level 1:** Fires 2 arrows in a spread.
- **Level 2:** Fires 3 arrows in a spread.
- **Level 3:** Fires 4 arrows in a spread.

<details>
<summary>Default settings</summary>

```yaml
theosis:splitshot:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 3
  weight: 8
  categories:
  - BOW
  worlds_blacklist: []
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  - MYTHIC
  settings:
    cooldown_ticks: 8
    arrows_by_level:
      '1': 2
      '2': 3
      '3': 4
    spread_deg:
      '1': 5.0
      '2': 8.0
      '3': 11.0
    main_arrow_damage_mult: 1.0
    extra_arrow_damage_mult: 0.65
    extra_arrow_velocity_mult: 1.0
    extra_inaccuracy: 0.4
    consume_only_one_arrow: true
```

</details>

## `theosis:quiver_mastery`

- **Level 1:** %chance%% chance to not consume any arrow type.
- **Level 2:** %chance%% chance to not consume any arrow type.
- **Level 3:** %chance%% chance to not consume any arrow type.

<details>
<summary>Default settings</summary>

```yaml
theosis:quiver_mastery:
  enabled: true
  min_rarity: EPIC
  max_level: 3
  weight: 6
  categories:
  - BOW
  worlds_blacklist: []
  allowed_roll_rarities:
  - EPIC
  - MYTHIC
  settings:
    save_ammo_chance_by_level:
      '1': 0.35
      '2': 0.6
      '3': 0.85
    works_with_normal: true
    works_with_spectral: true
    works_with_tipped: true
```

</details>

## `theosis:hunters_aim`

- **Level 1:** Arrows gain light target correction against mobs.
- **Level 2:** Arrows gain stronger target correction against mobs.

<details>
<summary>Default settings</summary>

```yaml
theosis:hunters_aim:
  enabled: true
  min_rarity: RARE
  max_level: 2
  weight: 7
  categories:
  - BOW
  worlds_blacklist: []
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  settings:
    require_full_draw: true
    mobs_only: true
    tick_period: 1
    max_assist_range_by_level:
      '1': 30.0
      '2': 42.0
    assist_cone_deg_by_level:
      '1': 28.0
      '2': 42.0
    steering_strength_by_level:
      '1': 0.95
      '2': 1.6
    play_shot_sound: false
    show_tracking_particles: false
```

</details>

## `theosis:hawk_eye`

- **Level 1:** Hawk Eye: zoomed vision when aiming with a bow.
- **Level 2:** Hawk Eye: precise long-range aiming.

<details>
<summary>Default settings</summary>

```yaml
theosis:hawk_eye:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 2
  weight: 8
  categories:
  - BOW
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  - EPIC
  settings:
    tick_period: 1
    activate_after_draw_ticks: 8
    fake_zoom_night_vision: true
    apply_slowness: true
    mobs_only: true
    while_aiming_slowness_amp_by_level:
      '1': 1
      '2': 2
    show_target_glow_by_level:
      '1': false
      '2': true
    max_mark_range_by_level:
      '1': 20.0
      '2': 28.0
```

</details>

## `theosis:swiftstep`

- **Level 1:** Speed %speed_level% while worn.
- **Level 2:** Speed %speed_level% while worn.

<details>
<summary>Default settings</summary>

```yaml
theosis:swiftstep:
  enabled: true
  min_rarity: COMMON
  max_level: 2
  weight: 9
  categories:
  - LEGGINGS
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - EPIC
  settings:
    rarity_level_caps:
      COMMON: 1
      UNCOMMON: 1
      EPIC: 2
    movement_speed_scalar_by_level:
      '1': 0.2
      '2': 0.4
    refresh_ticks: 20
```

</details>

## `theosis:paso_agil`

- **Level 1:** Your steps feel lighter; sprinting consumes less hunger.

<details>
<summary>Default settings</summary>

```yaml
theosis:paso_agil:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 8
  categories:
  - LEGGINGS
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - RARE
  - EPIC
  settings:
    ignore_hunger_loss_chance: 0.4
```

</details>

## `theosis:enderblock`

- **Level 1:** Ender pearls no longer damage you.

<details>
<summary>Default settings</summary>

```yaml
theosis:enderblock:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 8
  categories:
  - LEGGINGS
  worlds_blacklist: []
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - MYTHIC
  settings:
    damage_cancel_window_ms: 1500
```

</details>

## `theosis:light_step`

- **Level 1:** You move more quietly. (Stealth I)
- **Level 2:** Your steps are barely heard. (Stealth II)
- **Level 3:** Sculk hears you less. (Stealth III)

<details>
<summary>Default settings</summary>

```yaml
theosis:light_step:
  enabled: true
  min_rarity: COMMON
  max_level: 3
  weight: 8
  categories:
  - LEGGINGS
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  - EPIC
  - MYTHIC
  settings:
    rarity_level_caps:
      COMMON: 1
      UNCOMMON: 1
      RARE: 2
      EPIC: 2
      MYTHIC: 3
    player_muffle_radius: 10.0
    player_muffle_every_ms: 220
    player_muffle_volume_by_level:
      '1': 0.18
      '2': 0.12
    sculk_ignore_chance_level3: 1.0
```

</details>

## `theosis:herbal_ward`

- **Level 1:** Plants no longer hurt you (berries, cactus, powder snow).

<details>
<summary>Default settings</summary>

```yaml
theosis:herbal_ward:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - LEGGINGS
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  settings: {}
```

</details>

## `theosis:swift_leggings`

- **Level 1:** +5% speed out of combat.

<details>
<summary>Default settings</summary>

```yaml
theosis:swift_leggings:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 9
  categories:
  - LEGGINGS
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  settings:
    speed_scalar: 0.05
    combat_tag_seconds: 8
    refresh_ticks: 20
```

</details>

## `theosis:sturdy_grip`

- **Level 1:** Tools lose 5% less durability.

<details>
<summary>Default settings</summary>

```yaml
theosis:sturdy_grip:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 9
  categories:
  - PICKAXE
  - SHOVEL
  - AXE
  - HOE
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  settings:
    reduce_percent: 0.05
```

</details>

## `theosis:campfire_spirit`

- **Level 1:** Light passive healing near a campfire. (Stacks with a second piece)

<details>
<summary>Default settings</summary>

```yaml
theosis:campfire_spirit:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - CHESTPLATE
  - LEGGINGS
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  settings:
    tick_period: 20
    campfire_radius_blocks: 8
    heal_hearts_per_proc: 1.0
    cooldown_ms: 8000
    combo_heal_multiplier: 1.75
    combo_cooldown_multiplier: 0.65
```

</details>

## `theosis:iron_stomach`

- **Level 1:** Food restores +0.5 extra saturation.

<details>
<summary>Default settings</summary>

```yaml
theosis:iron_stomach:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - HELMET
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  settings:
    extra_saturation: 0.5
```

</details>

## `theosis:quick_hands`

- **Level 1:** +10% speed when digging soft blocks with a shovel.

<details>
<summary>Default settings</summary>

```yaml
theosis:quick_hands:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 9
  categories:
  - SHOVEL
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  settings:
    haste_amp: 0
    haste_ticks: 10
```

</details>

## `theosis:spring_legs`

- **Level 1:** Double jump (with cooldown).

<details>
<summary>Default settings</summary>

```yaml
theosis:spring_legs:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 10
  categories:
  - LEGGINGS
  worlds_blacklist: []
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  settings:
    refresh_ticks: 10
    cooldown_ms: 6000
    hunger_cost: 1
    jump_up: 0.8
    jump_forward: 0.25
```

</details>

## `theosis:second_wind`

- **Level 1:** When very low HP, gain Speed and Regen. (Long CD)

<details>
<summary>Default settings</summary>

```yaml
theosis:second_wind:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 7
  categories:
  - LEGGINGS
  worlds_blacklist: []
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  settings:
    trigger_health_pct: 0.25
    cooldown_ms: 90000
    speed_ticks: 60
    regen_ticks: 60
    speed_amp: 0
    regen_amp: 0
```

</details>

## `theosis:guard_breaker`

- **Level 1:** Your hits can break shield guard.

<details>
<summary>Default settings</summary>

```yaml
theosis:guard_breaker:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 6
  categories:
  - AXE
  - MACE
  worlds_blacklist: []
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  settings:
    proc_chance: 0.25
    cooldown_ms: 2500
    shield_cooldown_ticks: 40
    knockback: 0.35
```

</details>

## `theosis:vacuum_pop`

- **Level 1:** Chance: 20% to attract nearby drops and XP. CD: 1s

<details>
<summary>Default settings</summary>

```yaml
theosis:vacuum_pop:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 10
  categories:
  - PICKAXE
  - SHOVEL
  - AXE
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    proc_chance: 0.2
    radius: 3.5
    cooldown_ms: 1000
    affect_items: true
    affect_xp: true
    play_sound: true
    particles: true
```

</details>

## `theosis:rhythm_miner`

- **Level 1:** Breaking several blocks in a row grants Haste I for 2s. CD: 12s

<details>
<summary>Default settings</summary>

```yaml
theosis:rhythm_miner:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 8
  categories:
  - PICKAXE
  - SHOVEL
  - AXE
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    blocks_required: 8
    window_ms: 4000
    duration_ticks: 100
    haste_amplifier: 1
    cooldown_ms: 10000
    play_sound: true
    particles: true
    show_actionbar: true
```

</details>

## `theosis:prospector_ping`

- **Level 1:** Can detect nearby ores when mining stone, deepslate, or netherrack.

<details>
<summary>Default settings</summary>

```yaml
theosis:prospector_ping:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 7
  categories:
  - PICKAXE
  - SHOVEL
  - AXE
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    proc_chance: 0.15
    search_radius: 6
    cooldown_ms: 900
    play_sound: true
    particles: true
    show_actionbar: true
```

</details>

## `theosis:dura_negate`

- **Level 1:** Works for all blocks.

<details>
<summary>Default settings</summary>

```yaml
theosis:dura_negate:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 10
  categories:
  - PICKAXE
  - SHOVEL
  - AXE
  - HOE
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    play_sound: true
    show_actionbar: false
```

</details>

## `theosis:tool_affinity`

- **Level 1:** Grants a thematic bonus based on the tool.

<details>
<summary>Default settings</summary>

```yaml
theosis:tool_affinity:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 9
  categories:
  - PICKAXE
  - SHOVEL
  - AXE
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    axe:
      sapling_chance: 0.4
      apple_chance: 0.3
      play_sound: true
    shovel:
      flint_chance: 0.6
      play_sound: true
    pickaxe:
      extra_cobble_chance: 0.2
      mini_xp_chance: 0.3
      mini_xp_amount: 1
      play_sound: true
```

</details>

## `theosis:knockback_brace`

- **Level 1:** Increases your knockback resistance.

<details>
<summary>Default settings</summary>

```yaml
theosis:knockback_brace:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - CHESTPLATE
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    refresh_ticks: 20
    knockback_resistance: 0.45
```

</details>

## `theosis:threat_ping`

- **Level 1:** When taking damage, marks the attacker for a few seconds. CD: 8s

<details>
<summary>Default settings</summary>

```yaml
theosis:threat_ping:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 9
  categories:
  - CHESTPLATE
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    glowing_ticks: 60
    cooldown_ms: 8000
    affect_players: true
    affect_mobs: true
    play_sound: true
    show_actionbar: true
```

</details>

## `theosis:harpoon_tug`

- **Level 1:** Hitting with a trident can pull the target and apply Slowness I. CD: 7s

<details>
<summary>Default settings</summary>

```yaml
theosis:harpoon_tug:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 8
  categories:
  - TRIDENT
  - POLEARM
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    proc_chance: 1.0
    pull_strength: 1.15
    slow_ticks: 40
    slow_amplifier: 1
    cooldown_ms: 1000
    affect_players: true
    affect_mobs: true
    play_sound: true
    particles: true
```

</details>

## `theosis:glancing_plate`

- **Level 1:** The first projectile after cooldown deals less damage. CD: 10s

<details>
<summary>Default settings</summary>

```yaml
theosis:glancing_plate:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 8
  categories:
  - CHESTPLATE
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    damage_multiplier: 0.8
    cooldown_ms: 10000
    reduce_knockback: false
    knockback_multiplier: 0.65
    play_sound: true
    show_actionbar: true
```

</details>

## `theosis:adrenal_pulse`

- **Level 1:** If your health drops low, you gain Speed I for 2s. CD: 35s

<details>
<summary>Default settings</summary>

```yaml
theosis:adrenal_pulse:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - CHESTPLATE
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    health_threshold_pct: 0.4
    speed_ticks: 40
    speed_amplifier: 0
    cooldown_ms: 35000
    play_sound: true
    show_actionbar: true
```

</details>

## `theosis:cleanse_stitch`

- **Level 1:** Periodically removes 1 negative effect. CD: 30s

<details>
<summary>Default settings</summary>

```yaml
theosis:cleanse_stitch:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 7
  categories:
  - CHESTPLATE
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    refresh_ticks: 20
    cooldown_ms: 30000
    play_sound: true
    show_actionbar: true
```

</details>

## `theosis:mark_prey`

- **Level 1:** Hitting with a trident can mark the target with Glowing. CD: 10s

<details>
<summary>Default settings</summary>

```yaml
theosis:mark_prey:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 9
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    proc_chance: 0.25
    glowing_ticks: 60
    cooldown_ms: 10000
    affect_players: false
    affect_mobs: true
    play_sound: true
    show_actionbar: true
```

</details>

## `theosis:wet_work`

- **Level 1:** In water or rain, trident hits grant Speed I. CD: 8s

<details>
<summary>Default settings</summary>

```yaml
theosis:wet_work:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 9
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    speed_ticks: 20
    speed_amplifier: 0
    cooldown_ms: 8000
    play_sound: true
    show_actionbar: true
```

</details>

## `theosis:tendon_nick`

- **Level 1:** Hitting with a trident can apply Weakness I to the target. CD: 8s

<details>
<summary>Default settings</summary>

```yaml
theosis:tendon_nick:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    proc_chance: 0.2
    weakness_ticks: 40
    weakness_amplifier: 0
    cooldown_ms: 8000
    affect_players: false
    affect_mobs: true
    play_sound: true
    show_actionbar: true
```

</details>

## `theosis:ricochet_recall`

- **Level 1:** Trident can be recovered more easily when proc-ed. CD: 12s

<details>
<summary>Default settings</summary>

```yaml
theosis:ricochet_recall:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 7
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    proc_chance: 0.2
    cooldown_ms: 12000
    play_sound: true
    show_actionbar: true
```

</details>

## `theosis:lunge`

- **Level 1:** Hitting while sprinting performs a lunging strike with extra damage. CD: 6s

<details>
<summary>Default settings</summary>

```yaml
theosis:lunge:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 8
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    bonus_damage: 2.0
    dash_strength: 1.05
    max_vertical_boost: 0.18
    cooldown_ms: 1000
    play_sound: true
    particles: true
    show_actionbar: true
```

</details>

## `theosis:keep_distance`

- **Level 1:** If the enemy is too close, your hit knocks them back. CD: 3s

<details>
<summary>Default settings</summary>

```yaml
theosis:keep_distance:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 9
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    max_distance: 2.0
    horizontal_knockback: 0.55
    vertical_boost: 0.1
    cooldown_ms: 3000
    play_sound: true
    particles: true
    show_actionbar: true
```

</details>

## `theosis:precise_strike`

- **Level 1:** If you haven't taken damage recently, your next strike deals extra damage. CD: 8s

<details>
<summary>Default settings</summary>

```yaml
theosis:precise_strike:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    no_damage_window_ms: 3000
    bonus_damage: 1.0
    cooldown_ms: 8000
    play_sound: true
    particles: true
    show_actionbar: true
```

</details>

## `theosis:piercing_tip`

- **Level 1:** Every few trident hits, you pierce armored targets better.

<details>
<summary>Default settings</summary>

```yaml
theosis:piercing_tip:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 8
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    hits_required: 4
    bonus_damage_vs_armor: 1.0
    require_target_armor: true
    cooldown_ms: 10000
    play_sound: true
    particles: true
```

</details>

## `theosis:parry_step`

- **Level 1:** If hit right after attacking, you reduce some damage and repel the attacker.

<details>
<summary>Default settings</summary>

```yaml
theosis:parry_step:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 7
  categories:
  - TRIDENT
  - POLEARM
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    parry_window_ms: 500
    damage_multiplier: 0.85
    knockback_strength: 0.45
    affect_projectiles: true
    cooldown_ms: 18000
    play_sound: true
    particles: true
```

</details>

## `theosis:impale`

- **Level 1:** Causes light bleeding for a few seconds.

<details>
<summary>Default settings</summary>

```yaml
theosis:impale:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 6
  categories:
  - TRIDENT
  - POLEARM
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  worlds_blacklist: []
  settings:
    proc_chance: 0.2
    bleed_ticks: 3
    bleed_damage: 1.0
    interval_ticks: 20
    affect_players: false
    affect_mobs: true
    cooldown_ms: 14000
    play_sound: true
    particles: true
```

</details>

## `theosis:aqua_lance`

- **Level 1:** In water or rain, your trident strikes deal extra damage.

<details>
<summary>Default settings</summary>

```yaml
theosis:aqua_lance:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    bonus_damage: 1.0
    cooldown_ms: 9000
    play_sound: true
    particles: true
```

</details>

## `theosis:hunters_mark`

- **Level 1:** Hunter's Feast; the prey may drop extra loot. Looting improves the result.

<details>
<summary>Default settings</summary>

```yaml
theosis:hunters_mark:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - TRIDENT
  - POLEARM
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    mark_window_ms: 6000
    proc_chance: 0.14
    looting_bonus_proc_chance_per_level: 0.05
    max_proc_chance: 0.28
    bonus_multiplier_base: 1.0
    bonus_multiplier_per_looting_level: 0.1
    play_sound: true
    particles: true
```

</details>

## `theosis:reel_step`

- **Level 1:** Sometimes your strike resets distance, pulling the target slightly and making you back up.

<details>
<summary>Default settings</summary>

```yaml
theosis:reel_step:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 7
  categories:
  - TRIDENT
  - POLEARM
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    proc_chance: 0.22
    target_pull_strength: 0.2
    player_backstep_strength: 0.18
    cooldown_ms: 5000
    play_sound: true
    particles: true
```

</details>

## `theosis:anchor_plate`

- **Level 1:** Shulker projectiles can no longer make you levitate.

<details>
<summary>Default settings</summary>

```yaml
theosis:anchor_plate:
  enabled: true
  min_rarity: UNCOMMON
  max_level: 1
  weight: 7
  categories:
  - CHESTPLATE
  allowed_roll_rarities:
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    refresh_ticks: 2
    protect_window_ms: 3000
    play_sound: true
    particles: true
```

</details>

## `theosis:abyssal_ward`

- **Level 1:** Guardians and Elder Guardians no longer affect you, and mining fatigue dissipates.

<details>
<summary>Default settings</summary>

```yaml
theosis:abyssal_ward:
  enabled: true
  min_rarity: MYTHIC
  max_level: 1
  weight: 3
  categories:
  - HELMET
  allowed_roll_rarities:
  - MYTHIC
  worlds_blacklist: []
  settings:
    refresh_ticks: 5
    play_sound: true
    particles: true
```

</details>

## `theosis:seismic_slam`

- **Level 1:** When performing a mace smash, you generate a shockwave that hits nearby enemies.

<details>
<summary>Default settings</summary>

```yaml
theosis:seismic_slam:
  enabled: true
  min_rarity: COMMON
  max_level: 3
  weight: 7
  categories:
  - MACE
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  - EPIC
  - MYTHIC
  worlds_blacklist: []
  exclusive_group: mace_signature
  settings:
    rarity_level_caps:
      COMMON: 1
      UNCOMMON: 1
      RARE: 2
      EPIC: 2
      MYTHIC: 3
    min_fall_distance: 1.5
    cooldown_ms: 6000
    affect_players: false
    affect_mobs: true
    play_sound: true
    particles: true
    shockwave_radius_by_level:
      '1': 2.5
      '2': 3.5
      '3': 4.5
    splash_damage_by_level:
      '1': 1.5
      '2': 2.5
      '3': 3.5
    knockback_by_level:
      '1': 0.4
      '2': 0.55
      '3': 0.75
```

</details>

## `theosis:pressure_point`

- **Level 1:** Trident strikes deal more damage to targets that are already weakened.

<details>
<summary>Default settings</summary>

```yaml
theosis:pressure_point:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 7
  categories:
  - TRIDENT
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    bonus_damage: 1.0
    require_negative_effect: true
    cooldown_ms: 5000
    play_sound: true
    particles: true
```

</details>

## `theosis:windstep`

- **Level 1:** Landing from a certain height cushions the fall and grants a speed boost.

<details>
<summary>Default settings</summary>

```yaml
theosis:windstep:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 8
  categories:
  - BOOTS
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    trigger_fall_distance: 3.0
    full_negate_max_distance: 7.0
    large_fall_damage_multiplier: 0.6
    speed_ticks: 40
    speed_amplifier: 0
    cooldown_ms: 10000
    play_sound: true
    particles: true
```

</details>

## `theosis:deep_focus`

- **Level 1:** Deep darkness dissipates and Warden damage is reduced.

<details>
<summary>Default settings</summary>

```yaml
theosis:deep_focus:
  enabled: true
  min_rarity: EPIC
  max_level: 1
  weight: 5
  categories:
  - HELMET
  allowed_roll_rarities:
  - EPIC
  - MYTHIC
  worlds_blacklist: []
  settings:
    refresh_ticks: 5
    warden_damage_multiplier: 0.75
    play_sound: true
    particles: true
```

</details>

## `theosis:martial_whirlwind`

- **Level 1:** Shift + right click, deal area damage.

<details>
<summary>Default settings</summary>

```yaml
theosis:martial_whirlwind:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 3
  categories:
  - POLEARM
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  worlds_blacklist: []
  exclusive_group: polearm_active_shift_right_click
  settings:
    cooldown_ms: 35000
    radius: 3.0
    damage: 6.0
    knockback: 1.25
    affect_players: true
    particles: true
    play_sound: true
    show_cooldown_message: true
```

</details>

## `theosis:warsteed`

- **Level 1:** Shift + right click, summon an ally into battle.

<details>
<summary>Default settings</summary>

```yaml
theosis:warsteed:
  enabled: true
  min_rarity: RARE
  max_level: 1
  weight: 3
  categories:
  - POLEARM
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  worlds_blacklist: []
  exclusive_group: polearm_active_shift_right_click
  settings:
    cooldown_ms: 40000
    duration_ticks: 600
    speed_multiplier: 1.3
    melee_damage_multiplier: 1.2
    particles: true
    play_sound: true
    show_cooldown_message: true
```

</details>

## `theosis:storm_javelin`

- **Level 1:** Shift + right-click launches an electric shock (I)
- **Level 2:** Shift + right-click launches an electric shock (II)
- **Level 3:** Shift + right-click launches an electric shock (III)

<details>
<summary>Default settings</summary>

```yaml
theosis:storm_javelin:
  enabled: true
  min_rarity: RARE
  max_level: 3
  weight: 4
  categories:
  - POLEARM
  exclusive_group: polearm_active_shift_right_click
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  worlds_blacklist: []
  settings:
    rarity_level_caps:
      RARE: 1
      EPIC: 2
      MYTHIC: 3
    cooldown_ms_level_1: 30000
    cooldown_ms_level_2: 28000
    cooldown_ms_level_3: 25000
    damage_level_1: 5.0
    damage_level_2: 7.0
    damage_level_3: 9.0
    radius_level_1: 1.5
    radius_level_2: 2.2
    radius_level_3: 3.0
    range_level_1: 10.0
    range_level_2: 13.0
    range_level_3: 16.0
    strikes_level_1: 4
    strikes_level_2: 6
    strikes_level_3: 8
    minimum_cooldown_ms: 750
    max_range_cap: 24.0
    max_radius_cap: 6.0
    max_strikes_cap: 8
    visual_lightning: true
    affect_players: true
    particles: true
    play_sound: true
    show_cooldown_message: true
```

</details>

## `theosis:piercing_gale`

- **Level 1:** The blade cuts through the air and reaches enemies hiding behind.
- **Level 2:** The blade cuts through the air with greater force, reaching enemies behind the target.
- **Level 3:** The blade cuts through the air and punishes those hiding behind.

<details>
<summary>Default settings</summary>

```yaml
theosis:piercing_gale:
  enabled: true
  min_rarity: COMMON
  max_level: 3
  weight: 9
  categories:
  - POLEARM
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    rarity_level_caps:
      COMMON: 1
      UNCOMMON: 2
      RARE: 3
    chance_level_1: 0.12
    chance_level_2: 0.18
    chance_level_3: 0.25
    secondary_damage_multiplier_level_1: 0.35
    secondary_damage_multiplier_level_2: 0.45
    secondary_damage_multiplier_level_3: 0.55
    line_range_level_1: 3.0
    line_range_level_2: 4.0
    line_range_level_3: 5.0
    line_width: 0.85
    affect_players: false
    particles: true
    play_sound: true
```

</details>

## `theosis:thunder_charge`

- **Level 1:** Every 5 attacks, your spear releases lightning with electric area damage.
- **Level 2:** Every 5 attacks, thunder strikes harder and in a larger area.
- **Level 3:** Thunder travels through your weapon, punishing enemies with the fury of the sky.

<details>
<summary>Default settings</summary>

```yaml
theosis:thunder_charge:
  enabled: true
  min_rarity: RARE
  max_level: 3
  weight: 5
  categories:
  - POLEARM
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  worlds_blacklist: []
  settings:
    rarity_level_caps:
      RARE: 1
      EPIC: 2
      MYTHIC: 3
    hits_required: 5
    damage_level_1: 4.0
    damage_level_2: 6.0
    damage_level_3: 8.0
    radius_level_1: 1.5
    radius_level_2: 2.2
    radius_level_3: 3.0
    affect_players: true
    particles: true
    play_sound: true
    show_charge_actionbar: true
```

</details>

## `theosis:foragers_spear`

- **Level 1:** When hunting, it can double food and simple drops (I)
- **Level 2:** When hunting, it has a higher chance to double simple drops (II)
- **Level 3:** When hunting, it has a higher chance to double simple drops (III)

<details>
<summary>Default settings</summary>

```yaml
theosis:foragers_spear:
  enabled: true
  min_rarity: COMMON
  max_level: 3
  weight: 8
  categories:
  - POLEARM
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  worlds_blacklist: []
  settings:
    rarity_level_caps:
      COMMON: 1
      UNCOMMON: 2
      RARE: 3
    chance_level_1: 0.12
    chance_level_2: 0.18
    chance_level_3: 0.25
    fishing_chance_level_1: 0.1
    fishing_chance_level_2: 0.15
    fishing_chance_level_3: 0.22
    max_extra_items_per_kill: 3
    max_extra_items_per_fish: 1
    allow_fishing_bonus: true
    check_offhand: true
    play_sound: true
    duplicate_materials:
    - BEEF
    - PORKCHOP
    - CHICKEN
    - MUTTON
    - RABBIT
    - COD
    - SALMON
    - TROPICAL_FISH
    - PUFFERFISH
    - LEATHER
    - RABBIT_HIDE
    - RABBIT_FOOT
    - FEATHER
    - WHITE_WOOL
    - BLACK_WOOL
    - BROWN_WOOL
    - GRAY_WOOL
    - LIGHT_GRAY_WOOL
    - INK_SAC
    - GLOW_INK_SAC
    - SCUTE
    allowed_mobs:
    - COW
    - PIG
    - CHICKEN
    - SHEEP
    - RABBIT
    - GOAT
    - MOOSHROOM
    - COD
    - SALMON
    - TROPICAL_FISH
    - PUFFERFISH
    - SQUID
    - GLOW_SQUID
    - TURTLE
```

</details>

## `theosis:guardian_thrust`

- **Level 1:** Upon taking damage, creates a particle barrier and pushes enemies (I)
- **Level 2:** The barrier reduces more damage and pushes with greater force (II)
- **Level 3:** A steadfast spear can be as protective as a shield (III)

<details>
<summary>Default settings</summary>

```yaml
theosis:guardian_thrust:
  enabled: true
  min_rarity: RARE
  max_level: 3
  weight: 5
  categories:
  - POLEARM
  allowed_roll_rarities:
  - RARE
  - EPIC
  - MYTHIC
  worlds_blacklist: []
  settings:
    rarity_level_caps:
      RARE: 1
      EPIC: 2
      MYTHIC: 3
    cooldown_ms_level_1: 22000
    cooldown_ms_level_2: 18000
    cooldown_ms_level_3: 14000
    damage_reduction_level_1: 0.18
    damage_reduction_level_2: 0.24
    damage_reduction_level_3: 0.3
    radius_level_1: 2.5
    radius_level_2: 3.2
    radius_level_3: 4.0
    knockback_level_1: 0.9
    knockback_level_2: 1.15
    knockback_level_3: 1.4
    affect_players: false
    max_radius_cap: 6.0
    particles: true
    play_sound: true
```

</details>

## `theosis:beacon_point`

- **Level 1:** Shift + right click saves a temporary location. Use again to return (I)
- **Level 2:** Shift + right click saves a temporary location. Use again to return (II)

<details>
<summary>Default settings</summary>

```yaml
theosis:beacon_point:
  enabled: true
  min_rarity: EPIC
  max_level: 2
  weight: 3
  exclusive_group: polearm_active_shift_right_click
  categories:
  - POLEARM
  allowed_roll_rarities:
  - EPIC
  - MYTHIC
  worlds_blacklist: []
  settings:
    rarity_level_caps:
      EPIC: 1
      MYTHIC: 2
    mark_duration_ms_level_1: 45000
    mark_duration_ms_level_2: 70000
    cooldown_ms_level_1: 60000
    cooldown_ms_level_2: 30000
    prevent_use_in_recent_combat: true
    recent_combat_seconds: 10
    recent_combat_players_only: false
    play_sound: true
```

</details>

## `theosis:cave_light`

- **Level 1:** While holding the spear, it softly illuminates the darkness.

<details>
<summary>Default settings</summary>

```yaml
theosis:cave_light:
  enabled: true
  min_rarity: COMMON
  max_level: 1
  weight: 7
  categories:
  - POLEARM
  allowed_roll_rarities:
  - COMMON
  - UNCOMMON
  - RARE
  - EPIC
  worlds_blacklist: []
  settings:
    light_level: 11
    refresh_ticks: 12
    only_dark_places: true
    max_existing_light: 8
    check_offhand: false
```

</details>

## `theosis:voidpiercer`

- **Level 1:** In the End, Shift + left click launches an ender pearl

<details>
<summary>Default settings</summary>

```yaml
theosis:voidpiercer:
  enabled: true
  min_rarity: MYTHIC
  max_level: 1
  weight: 2
  categories:
  - POLEARM
  allowed_roll_rarities:
  - MYTHIC
  worlds_blacklist: []
  exclusive_group: polearm_active_shift_right_click
  settings:
    cooldown_ms: 12000
    end_only: true
    trigger_left_click: true
    trigger_right_click: true
    pearl_velocity: 3.5
    pearl_upward_bonus: 0.05
    pearl_max_y_velocity: 1.35
    void_protection_ms: 5000
    void_damage_multiplier: 0.0
    void_push_up: true
    particles: true
    play_sound: true
```

</details>

## `theosis:last_stand` — registered without a bundled YAML entry

The registered descriptor defaults are **Shield**, **Uncommon**, **maximum level 2**, and **weight 7**. The English in-game descriptions are:


- Blocking a lethal/heavy hit can trigger a Last Stand.
- Stronger Last Stand with higher damage reduction.

See [[Configuration-Notes]] for why this is listed separately from the 99 YAML entries.
