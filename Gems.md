# Gems and sockets

Gems provide effects when socketed into suitable equipment and used in the relevant context. Inserting a gem does not mean its effect applies to every equipment slot or attack type: runtime conditions still matter. There are **25 configured gem IDs**: 24 with tiers I–III, plus the single-tier Socket Core.

Combine equipment and a gem in the configured anvil to fill the first empty socket. Combine two gems of the same ID/tier to upgrade one tier. The vanilla-anvil base costs default to 3 levels for socketing and 5 for upgrading, with tier surcharges set to zero. Arcane Anvil upgrade pricing is configured separately. Amethyst can discount supported vanilla gem-anvil operations.

An ordinary stonecutter removes and **destroys the first installed gem**, leaving an empty socket; take the edited equipment back from the input slot. Socket Core adds capacity rather than installing an ordinary effect gem. Its effective cap currently reads `gems.runtime.sockets_max`, default 5; see [[Configuration-Notes]].

Effects have global bonus caps (PvP 25%, PvE 200%) and defensive reduction caps (PvP 60%, PvE 80%) in the bundled runtime settings. Individual effects also have their own conditions and limits. This does not imply every gem effect is a damage bonus or shares one cap.

Default cosmetic bases are randomized pottery sherds (`ALL_POTTERY_SHERDS`). Choosing a single material such as `SNORT_POTTERY_SHERD` makes equivalent new gems easier to stack; metadata still needs to match. See [[Resource-Pack]] for textures and fallback appearances.

## Catalog

Descriptions below are the bundled English lore with formatting removed. Braced values are supplied from the tier's settings.

## `theosis:ruby`

More damage during the night.  
+{night_bonus_damage_pct}% damage (night)

```yaml
theosis:ruby:
  enabled: true
  weight: 10
  runtime:
    enabled: true
    applies_to:
    - MELEE
    - PROJECTILE
  tiers:
    1:
      night_bonus_damage_pct: 5
    2:
      night_bonus_damage_pct: 10
    3:
      night_bonus_damage_pct: 15
```

## `theosis:onyx`

Execute weakened enemies.  
+{execute_bonus_damage_pct}% damage if target ≤ {execute_threshold_pct}% HP

```yaml
theosis:onyx:
  enabled: true
  weight: 8
  runtime:
    enabled: true
    applies_to:
    - MELEE
    - PROJECTILE
  tiers:
    1:
      execute_threshold_pct: 30
      execute_bonus_damage_pct: 10
    2:
      execute_threshold_pct: 35
      execute_bonus_damage_pct: 20
    3:
      execute_threshold_pct: 40
      execute_bonus_damage_pct: 30
```

## `theosis:amber`

Consecutive hits increase your damage.  
+{combo_bonus_per_stack_pct}% per stack (max {combo_max_stacks})  
Resets if you take too long.

```yaml
theosis:amber:
  enabled: true
  weight: 8
  runtime:
    enabled: true
    applies_to:
    - MELEE
  tiers:
    1:
      combo_bonus_per_stack_pct: 3
      combo_max_stacks: 5
      combo_timeout_ms: 2500
    2:
      combo_bonus_per_stack_pct: 5
      combo_max_stacks: 6
      combo_timeout_ms: 2500
    3:
      combo_bonus_per_stack_pct: 7
      combo_max_stacks: 7
      combo_timeout_ms: 2500
```

## `theosis:garnet`

Extra damage against armored targets.  
+{bonus_pct_per_armor_point}% per armor point  
Cap: {max_bonus_pct}%

```yaml
theosis:garnet:
  enabled: true
  weight: 7
  runtime:
    enabled: true
    applies_to:
    - MELEE
    - PROJECTILE
  tiers:
    1:
      bonus_pct_per_armor_point: 0.8
      max_bonus_pct: 40
    2:
      bonus_pct_per_armor_point: 1.2
      max_bonus_pct: 60
    3:
      bonus_pct_per_armor_point: 1.6
      max_bonus_pct: 80
```

## `theosis:jade`

You resist better when wounded.  
-{damage_reduction_pct}% damage if HP ≤ {tenacity_threshold_pct}%

```yaml
theosis:jade:
  enabled: true
  weight: 9
  runtime:
    enabled: true
  tiers:
    1:
      tenacity_threshold_pct: 50
      damage_reduction_pct: 10
    2:
      tenacity_threshold_pct: 60
      damage_reduction_pct: 15
    3:
      tenacity_threshold_pct: 70
      damage_reduction_pct: 20
```

## `theosis:sapphire`

Elemental resistance.  
-{element_reduction_pct}% Fire/Explosion

```yaml
theosis:sapphire:
  enabled: true
  weight: 9
  runtime:
    enabled: true
    elements:
    - FIRE
    - EXPLOSION
  tiers:
    1:
      element_reduction_pct: 8
    2:
      element_reduction_pct: 12
    3:
      element_reduction_pct: 16
```

## `theosis:hematite`

Reduces damage from critical hits received.  
-{crit_damage_reduction_pct}% critical damage

```yaml
theosis:hematite:
  enabled: true
  weight: 6
  runtime:
    enabled: true
  tiers:
    1:
      crit_damage_reduction_pct: 20
    2:
      crit_damage_reduction_pct: 35
    3:
      crit_damage_reduction_pct: 50
```

## `theosis:aquamarine`

Running consumes less hunger.  
-{sprint_hunger_reduction_pct}% hunger while sprinting

```yaml
theosis:aquamarine:
  enabled: true
  weight: 6
  runtime:
    enabled: true
  tiers:
    1:
      sprint_hunger_reduction_pct: 10
    2:
      sprint_hunger_reduction_pct: 20
    3:
      sprint_hunger_reduction_pct: 30
```

## `theosis:peridot`

Safer landings.  
-{fall_damage_reduction_pct}% fall damage  
Stomp PvE: {stomp_radius}m / {stomp_damage} damage

```yaml
theosis:peridot:
  enabled: true
  weight: 6
  runtime:
    enabled: true
    stomp:
      enabled: true
      min_fall_distance: 8.0
  tiers:
    1:
      fall_damage_reduction_pct: 15
      stomp_radius: 3.0
      stomp_damage: 2.0
    2:
      fall_damage_reduction_pct: 25
      stomp_radius: 4.0
      stomp_damage: 4.0
    3:
      fall_damage_reduction_pct: 35
      stomp_radius: 5.0
      stomp_damage: 6.0
```

## `theosis:quartz`

Precise miner.  
{double_drop_chance_pct}% double drop on ores

```yaml
theosis:quartz:
  enabled: true
  weight: 7
  runtime:
    enabled: true
    allow_silk_touch: false
  tiers:
    1:
      double_drop_chance_pct: 5
    2:
      double_drop_chance_pct: 10
    3:
      double_drop_chance_pct: 15
```

## `theosis:obsidian`

Reflects projectiles when blocking with shield.  
{reflect_chance_pct}% reflect chance

```yaml
theosis:obsidian:
  enabled: true
  weight: 5
  runtime:
    enabled: true
  tiers:
    1:
      reflect_chance_pct: 10
    2:
      reflect_chance_pct: 20
    3:
      reflect_chance_pct: 30
```

## `theosis:topaz`

Accurate shot at full charge.  
+{charged_bonus_damage_pct}% damage if force ≥ {full_charge_threshold}  
(Bow/Crossbow/Trident)

```yaml
theosis:topaz:
  enabled: true
  weight: 6
  runtime:
    enabled: true
  tiers:
    1:
      full_charge_threshold: 0.95
      charged_bonus_damage_pct: 10
      charged_velocity_bonus_pct: 0
      trident_bonus_damage_pct: 6
      trident_velocity_bonus_pct: 0
    2:
      full_charge_threshold: 0.93
      charged_bonus_damage_pct: 20
      charged_velocity_bonus_pct: 5
      trident_bonus_damage_pct: 12
      trident_velocity_bonus_pct: 5
    3:
      full_charge_threshold: 0.9
      charged_bonus_damage_pct: 30
      charged_velocity_bonus_pct: 10
      trident_bonus_damage_pct: 18
      trident_velocity_bonus_pct: 10
```

## `theosis:emerald`

Better trade deals.  
Hero of the Village for {merchant_buff_seconds}s

```yaml
theosis:emerald:
  enabled: true
  weight: 5
  runtime:
    enabled: true
  tiers:
    1:
      merchant_buff_seconds: 6
    2:
      merchant_buff_seconds: 10
    3:
      merchant_buff_seconds: 14
```

## `theosis:socket_core`

See the tier parameters below.

```yaml
theosis:socket_core:
  enabled: true
  weight: 2
  tiers:
    1:
      sockets_add: 1
```

## `theosis:magnetite`

See the tier parameters below.

```yaml
theosis:magnetite:
  enabled: true
  weight: 5
  runtime:
    enabled: true
    play_sound: true
  tiers:
    1:
      telekinesis_chance_pct: 35
    2:
      telekinesis_chance_pct: 65
    3:
      telekinesis_chance_pct: 100
```

## `theosis:cryonite`

See the tier parameters below.

```yaml
theosis:cryonite:
  enabled: true
  weight: 6
  runtime:
    enabled: true
  tiers:
    1:
      freeze_chance_pct: 10
      freeze_damage: 1.0
    2:
      freeze_chance_pct: 15
      freeze_damage: 1.5
    3:
      freeze_chance_pct: 20
      freeze_damage: 2.0
```

## `theosis:pyrite`

See the tier parameters below.

```yaml
theosis:pyrite:
  enabled: true
  weight: 6
  runtime:
    enabled: true
  tiers:
    1:
      heal_amount: 0.5
      cooldown_seconds: 10
    2:
      heal_amount: 1.0
      cooldown_seconds: 8
    3:
      heal_amount: 1.5
      cooldown_seconds: 6
```

## `theosis:lapis_core`

See the tier parameters below.

```yaml
theosis:lapis_core:
  enabled: true
  weight: 3
  runtime:
    enabled: true
  tiers:
    1:
      buff_seconds: 2
      cooldown_minutes: 30
    2:
      buff_seconds: 3
      cooldown_minutes: 20
    3:
      buff_seconds: 4
      cooldown_minutes: 15
```

## `theosis:amethyst`

See the tier parameters below.

```yaml
theosis:amethyst:
  enabled: true
  weight: 5
  runtime:
    enabled: true
  tiers:
    1:
      discharge_chance_pct: 8
      discharge_damage: 1.0
      discharge_radius: 2.5
    2:
      discharge_chance_pct: 12
      discharge_damage: 1.5
      discharge_radius: 3.0
    3:
      discharge_chance_pct: 16
      discharge_damage: 2.0
      discharge_radius: 3.5
```

## `theosis:citrine`

See the tier parameters below.

```yaml
theosis:citrine:
  enabled: true
  weight: 6
  runtime:
    enabled: true
  tiers:
    1:
      speed_bonus_pct: 10
    2:
      speed_bonus_pct: 15
    3:
      speed_bonus_pct: 20
```

## `theosis:malachite`

See the tier parameters below.

```yaml
theosis:malachite:
  enabled: true
  weight: 6
  runtime:
    enabled: true
  tiers:
    1:
      debuff_duration_reduction_pct: 20
    2:
      debuff_duration_reduction_pct: 35
    3:
      debuff_duration_reduction_pct: 50
```

## `theosis:smoky_quartz`

See the tier parameters below.

```yaml
theosis:smoky_quartz:
  enabled: true
  weight: 5
  runtime:
    enabled: true
  tiers:
    1:
      stealth_seconds: 2
      stealth_threshold_pct: 30
      cooldown_seconds: 25
    2:
      stealth_seconds: 3
      stealth_threshold_pct: 35
      cooldown_seconds: 22
    3:
      stealth_seconds: 4
      stealth_threshold_pct: 40
      cooldown_seconds: 18
```

## `theosis:sunstone`

See the tier parameters below.

```yaml
theosis:sunstone:
  enabled: true
  weight: 6
  runtime:
    enabled: true
  tiers:
    1:
      heal_per_food_point: 0.2
    2:
      heal_per_food_point: 0.35
    3:
      heal_per_food_point: 0.5
```

## `theosis:beryl`

See the tier parameters below.

```yaml
theosis:beryl:
  enabled: true
  weight: 6
  runtime:
    enabled: true
  tiers:
    1:
      aura_radius: 3.0
      duration_seconds: 2
      aura_chance_pct: 10
    2:
      aura_radius: 4.0
      duration_seconds: 3
      aura_chance_pct: 20
    3:
      aura_radius: 5.0
      duration_seconds: 4
      aura_chance_pct: 30
```

## `theosis:fluorite`

See the tier parameters below.

```yaml
theosis:fluorite:
  enabled: true
  weight: 5
  runtime:
    enabled: true
  tiers:
    1:
      potion_duration_bonus_pct: 10
    2:
      potion_duration_bonus_pct: 20
    3:
      potion_duration_bonus_pct: 30
```
