# Variant configuration

`variants.enabled` gates the module. `allowed_spawn_reasons` limits conversion sources. World exclusions and creative/spectator targeting options are separate. Each of the nine variant sections specifies `enabled`, a fractional `chance`, and behavior parameters such as reach, damage, poison/web duration, minion counts, teleport range, and cooldown.

Variant chances apply to eligible spawn/conversion attempts, not every creature everywhere. `0.14` is 14%; a poison amplifier of 0 means level I. See [[Bosses-and-Variants]] for the variant catalog.

## Complete bundled defaults

These are parsed from the reviewed source defaults. YAML comments are omitted; values and nesting are retained. Your installed configuration may differ.

### `variants.yml`

```yaml
variants:
  enabled: true
  disabled_worlds: []
  allowed_spawn_reasons:
  - NATURAL
  - CHUNK_GEN
  - PATROL
  - REINFORCEMENTS
  - SPAWNER
  - SPAWNER_EGG
  ignore_creative: true
  ignore_spectator: true
  brute_creeper:
    enabled: true
    chance: 0.14
    tick_interval: 5
    target_search_interval: 20
    reach: 3.0
    cooldown_ms: 2000
    base_damage: 3.0
    knockback_h: 0.4
    knockback_y: 0.25
    tier_damage_multiplier:
      '1': 1.0
      '2': 1.1
      '3': 1.15
      '4': 1.2
      '5': 1.3
  enderman_warp:
    enabled: true
    chance: 0.19
    teleport_chance: 0.4
    cooldown_ms: 6000
    range: 10
  zombie_venom:
    enabled: true
    chance: 0.16
    poison_seconds: 4
    poison_amplifier: 0
    cooldown_ms: 2500
  phantom_grabber:
    enabled: true
    chance: 0.13
    cooldown_ms: 15000
    heights:
    - 10
    - 15
    - 20
  spider_web_trapper:
    enabled: true
    chance: 0.07
    cooldown_ms: 8000
    range: 6
    web_seconds: 3
    max_web_blocks: 6
  spider_brood:
    enabled: true
    chance: 0.05
    spiderlings: 3
    spiderling_type: CAVE_SPIDER
    spiderling_poison_seconds: 6
  arcane_archer:
    enabled: true
    chance: 0.08
    teleport_saves: 2
    teleport_range: 6
    teleport_cooldown_ms: 2500
    arrow_slowness_seconds: 3
    arrow_slowness_amplifier: 1
  mummified_leader:
    enabled: true
    chance: 0.08
    desert_only: true
    minions: 6
    cooldown_ms: 10000
  wither_knight:
    enabled: true
    chance: 0.12
    cooldown_ms: 3500
    knockup_velocity_y: 1.1
    wither_seconds: 3
    wither_amplifier: 0
```
