# Main configuration

`plugin` selects debugging and server/fallback locale. `debug.ghost_listener` is a diagnostic listener switch. `compat` contains the Folia-support option. `resource_pack` controls the global model preference, not delivery. `worlds` supplies global disabled worlds and the separate perk exception.

`modules` gates internal systems; see [[Systems]] for additional enable conditions. `loot` contains naming and optional mob-drop controls; consult [[Configuration-Notes]] before treating its flags as universal. `anvil.mode` routes vanilla-anvil handling. `arcane_anvil` sets station durability, wear, XP costs, and recipe materials. `anvil_assistance` chooses a named vanilla-anvil cost preset: cost multiplier, prior-work penalty multiplier, maximum cost, rename handling, and Too Expensive bypass.

`tiers` covers armor/milestone requirements, notifications, and separate combat multipliers. `enchant_library` controls storage capacity, withdrawal cap, default access, and accepted shelves. `arcane_decomposition_table` sets timings, yields, and vanilla-anvil tome cost. `chisel_arcane_settings` controls resonance storage, operation costs, rarity deposit values, inscription limits, and awakening profiles/output limits. See [[Crafting-and-Stations]], [[Tiers]], and [[Loot-and-Rarities]] for step-by-step behavior.

## Complete bundled defaults

These are parsed from the reviewed source defaults. YAML comments are omitted; values and nesting are retained. Your installed configuration may differ.

### `config.yml`

```yaml
plugin:
  debug: false
  default_locale: en_us
  fallback_locale: es_mx
debug:
  ghost_listener: true
compat:
  folia_support: true
resource_pack:
  prefer_namespaced_item_models: true
worlds:
  disabled_worlds: []
  perks_enabled_in_disabled_worlds: true
modules:
  perks: true
  gems: true
  structures: true
  bosses: true
  tiers: true
  variants: true
  enchant_library: true
  arcane_decomposition_table: true
  chisel_arcane: true
  arcane_lantern: true
loot:
  enabled: true
  apply_to_chests: true
  apply_to_mobs: true
  name_personality: true
  force_rarity_color_on_name: true
  locale: en_us
  vanilla_mob_drops:
    enabled: false
    require_player_kill: true
    hostile_only: true
    allow_spawner_mobs: false
    overworld:
      min_rarity: COMMON
      max_rarity: RARE
      chance_percent: 1.5
    nether:
      min_rarity: UNCOMMON
      max_rarity: EPIC
      chance_percent: 0.8
    end:
      min_rarity: RARE
      max_rarity: MYTHIC
      chance_percent: 0.4
anvil:
  mode: VANILLA
arcane_anvil:
  enabled: true
  durability: 25
  break_chance_per_use: 0.12
  use_vanilla_break_animation: true
  xp_costs:
    extract_enchant: 10
    upgrade_gem:
      level_1: 5
      level_2: 10
      level_3: 20
  recipe:
    ingredient_1: ANVIL
    ingredient_2: ENDER_EYE
anvil_assistance:
  enabled: true
  preset: VANILLA
  presets:
    VANILLA:
      bypass_too_expensive: false
      cost_multiplier: 1.0
      prior_penalty_multiplier: 1.0
      max_cost: 39
      affect_rename: true
    FRIENDLY:
      bypass_too_expensive: true
      cost_multiplier: 0.5
      prior_penalty_multiplier: 0.25
      max_cost: -1
      affect_rename: true
    RPG:
      bypass_too_expensive: true
      cost_multiplier: 0.25
      prior_penalty_multiplier: 0.0
      max_cost: -1
      affect_rename: true
    CHAOTIC:
      bypass_too_expensive: true
      cost_multiplier: 0.1
      prior_penalty_multiplier: 0.0
      max_cost: -1
      affect_rename: true
tiers:
  enabled: true
  treat_vanilla_as_common: true
  requirements:
    tier2:
      armor_pieces_required: 3
      allowed_rarities:
      - COMMON
      - UNCOMMON
      - RARE
    tier5:
      mythic_pieces_required: 4
  notify:
    actionbar: true
    chat: true
    particles: true
    sound: UI_TOAST_CHALLENGE_COMPLETE
  combat:
    enabled: true
    use_effective_armor_tier_for_defense: true
    boss_uses_progression_multiplier: true
    mob_damage_taken_multiplier:
      '1': 1.0
      '2': 0.92
      '3': 0.84
      '4': 0.76
      '5': 0.68
    mob_damage_multiplier:
      '1': 1.0
      '2': 1.05
      '3': 1.1
      '4': 1.15
      '5': 1.2
    player_damage_multiplier:
      '1': 1.0
      '2': 1.1
      '3': 1.15
      '4': 1.2
      '5': 1.25
    affect_players: false
enchant_library:
  enabled: true
  capacity: 3000
  max_withdraw_level: 10
  public_by_default: true
  allow_bookshelf_and_chiseled_bookshelf: true
arcane_decomposition_table:
  enabled: true
  process_ticks: 80
  process_ticks_by_tier:
    tier_1: 80
    tier_2: 120
    tier_3: 160
  extra_ticks_per_gem_by_tier:
    tier_1: 8
    tier_2: 16
    tier_3: 24
  output_per_gem:
    tier_1: 3
    tier_2: 2
    tier_3: 1
  anvil:
    level_cost: 12
chisel_arcane_settings:
  enabled: true
  max_storage: 100000
  costs:
    remove_perk: 250
    upgrade_perk: 750
    inscribe_perk: 2000
  rarity_points:
    COMMON: 2
    UNCOMMON: 4
    RARE: 8
    EPIC: 16
    MYTHIC: 64
  max_perks_by_rarity:
    COMMON: 2
    UNCOMMON: 3
    RARE: 3
    EPIC: 4
    MYTHIC: 6
  awakening:
    enabled: true
    apply_random_name: true
    profiles:
      NO_DUST:
        level_cost: 30
        rarity_weights:
          COMMON: 80
          UNCOMMON: 20
          RARE: 1
      CRUDE:
        level_cost: 20
        rarity_weights:
          COMMON: 65
          UNCOMMON: 30
          RARE: 5
      REFINED:
        level_cost: 12
        rarity_weights:
          COMMON: 25
          UNCOMMON: 60
          RARE: 15
      PURE:
        level_cost: 6
        rarity_weights:
          COMMON: 0
          UNCOMMON: 45
          RARE: 55
    output_limits:
      COMMON:
        max_perks: 3
        max_perk_level: 1
        socket_min: 1
        socket_max: 3
      UNCOMMON:
        max_perks: 3
        max_perk_level: 1
        socket_min: 1
        socket_max: 3
      RARE:
        max_perks: 4
        max_perk_level: 2
        socket_min: 1
        socket_max: 3
```
