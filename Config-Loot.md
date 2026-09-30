# Loot profiles and enchantment caps

Each dimension profile has its own `enabled`, permitted materials, rarity weights, enchantment level/count ranges, and per-rarity perk/socket ranges. `theosis_items_per_chest` selects a target count of eligible items. `inject_when_no_eligible` and `inject_amount` control fallback generation when suitable gear is absent. These are source-generation settings, not retroactive chest refill rules.

`loot/enchants.yml` separately controls generated enchantment limits with `enabled`, `global_max_level`, and per-enchantment `caps`. The Arcane Library has its own withdrawal cap in `config.yml`; do not assume one file is a universal cap for every operation.

## Complete bundled defaults

These are parsed from the reviewed source defaults. YAML comments are omitted; values and nesting are retained. Your installed configuration may differ.

### `loot/overworld.yml`

```yaml
enabled: true
inject_when_no_eligible: true
inject_amount:
  min: 1
  max: 3
theosis_items_per_chest:
  min: 1
  max: 3
enchant_levels:
  min: 1
  max: 2
enchant_count:
  min: 1
  max: 2
rarity_weights:
  COMMON: 55
  UNCOMMON: 30
  RARE: 10
  EPIC: 0
  MYTHIC: 0
perk_count_by_rarity:
  COMMON:
    min: 1
    max: 2
  UNCOMMON:
    min: 2
    max: 3
  RARE:
    min: 1
    max: 3
  EPIC:
    min: 2
    max: 4
  MYTHIC:
    min: 2
    max: 4
socket_count_by_rarity:
  COMMON:
    min: 0
    max: 3
  UNCOMMON:
    min: 1
    max: 2
  RARE:
    min: 1
    max: 3
  EPIC:
    min: 2
    max: 3
  MYTHIC:
    min: 2
    max: 3
allowed_materials:
- WOODEN_SWORD
- STONE_SWORD
- COPPER_SWORD
- GOLDEN_SWORD
- IRON_SWORD
- WOODEN_SPEAR
- STONE_SPEAR
- COPPER_SPEAR
- GOLDEN_SPEAR
- IRON_SPEAR
- WOODEN_PICKAXE
- STONE_PICKAXE
- GOLDEN_PICKAXE
- COPPER_PICKAXE
- IRON_PICKAXE
- WOODEN_SHOVEL
- STONE_SHOVEL
- COPPER_SHOVEL
- GOLDEN_SHOVEL
- IRON_SHOVEL
- WOODEN_AXE
- STONE_AXE
- COPPER_AXE
- GOLDEN_AXE
- IRON_AXE
- WOODEN_HOE
- STONE_HOE
- COPPER_HOE
- GOLDEN_HOE
- IRON_HOE
- TURTLE_HELMET
- LEATHER_HELMET
- LEATHER_CHESTPLATE
- LEATHER_LEGGINGS
- LEATHER_BOOTS
- COPPER_HELMET
- COPPER_CHESTPLATE
- COPPER_LEGGINGS
- COPPER_BOOTS
- CHAINMAIL_HELMET
- CHAINMAIL_CHESTPLATE
- CHAINMAIL_LEGGINGS
- CHAINMAIL_BOOTS
- IRON_HELMET
- IRON_CHESTPLATE
- IRON_LEGGINGS
- IRON_BOOTS
- SHIELD
- LEATHER_HORSE_ARMOR
- GOLDEN_HORSE_ARMOR
- COPPER_HORSE_ARMOR
```

### `loot/nether.yml`

```yaml
enabled: true
inject_when_no_eligible: true
inject_amount:
  min: 2
  max: 3
theosis_items_per_chest:
  min: 2
  max: 3
enchant_levels:
  min: 3
  max: 6
enchant_count:
  min: 1
  max: 3
rarity_weights:
  COMMON: 0
  UNCOMMON: 45
  RARE: 35
  EPIC: 18
  MYTHIC: 2
perk_count_by_rarity:
  UNCOMMON:
    min: 2
    max: 3
  RARE:
    min: 2
    max: 3
  EPIC:
    min: 2
    max: 3
  MYTHIC:
    min: 3
    max: 4
socket_count_by_rarity:
  UNCOMMON:
    min: 1
    max: 2
  RARE:
    min: 1
    max: 2
  EPIC:
    min: 2
    max: 3
  MYTHIC:
    min: 2
    max: 3
allowed_materials:
- GOLDEN_SWORD
- GOLDEN_PICKAXE
- GOLDEN_SHOVEL
- GOLDEN_HOE
- GOLDEN_HELMET
- GOLDEN_CHESTPLATE
- GOLDEN_LEGGINGS
- GOLDEN_BOOTS
- GOLDEN_AXE
- GOLDEN_SPEAR
- IRON_SWORD
- IRON_PICKAXE
- IRON_SHOVEL
- IRON_HOE
- IRON_HELMET
- IRON_AXE
- IRON_CHESTPLATE
- IRON_LEGGINGS
- IRON_BOOTS
- IRON_SPEAR
- CHAINMAIL_HELMET
- CHAINMAIL_CHESTPLATE
- CHAINMAIL_LEGGINGS
- CHAINMAIL_BOOTS
- DIAMOND_SWORD
- DIAMOND_PICKAXE
- DIAMOND_HELMET
- DIAMOND_CHESTPLATE
- DIAMOND_LEGGINGS
- DIAMOND_BOOTS
- DIAMOND_AXE
- DIAMOND_SPEAR
- SHIELD
- TRIDENT
- IRON_HORSE_ARMOR
- GOLDEN_HORSE_ARMOR
- DIAMOND_HORSE_ARMOR
- COPPER_HORSE_ARMOR
```

### `loot/end.yml`

```yaml
enabled: true
inject_when_no_eligible: true
inject_amount:
  min: 2
  max: 3
theosis_items_per_chest:
  min: 2
  max: 3
enchant_levels:
  min: 7
  max: 10
enchant_count:
  min: 2
  max: 4
rarity_weights:
  COMMON: 0
  UNCOMMON: 0
  RARE: 10
  EPIC: 40
  MYTHIC: 30
perk_count_by_rarity:
  RARE:
    min: 2
    max: 3
  EPIC:
    min: 3
    max: 4
  MYTHIC:
    min: 3
    max: 5
socket_count_by_rarity:
  RARE:
    min: 1
    max: 2
  EPIC:
    min: 2
    max: 3
  MYTHIC:
    min: 2
    max: 3
allowed_materials:
- DIAMOND_SWORD
- DIAMOND_PICKAXE
- DIAMOND_SHOVEL
- DIAMOND_HOE
- DIAMOND_HELMET
- DIAMOND_CHESTPLATE
- DIAMOND_LEGGINGS
- DIAMOND_BOOTS
- DIAMOND_AXE
- DIAMOND_SPEAR
- NETHERITE_SWORD
- NETHERITE_PICKAXE
- NETHERITE_SHOVEL
- NETHERITE_HOE
- NETHERITE_AXE
- NETHERITE_HELMET
- NETHERITE_CHESTPLATE
- NETHERITE_LEGGINGS
- NETHERITE_BOOTS
- NETHERITE_SPEAR
- BOW
- CROSSBOW
- TRIDENT
- MACE
- SHIELD
- IRON_HORSE_ARMOR
- DIAMOND_HORSE_ARMOR
```

### `loot/enchants.yml`

```yaml
enabled: true
global_max_level: 10
caps:
  MENDING: 1
  INFINITY: 1
  SILK_TOUCH: 1
  AQUA_AFFINITY: 1
  FLAME: 1
  MULTISHOT: 1
  CHANNELING: 1
  BINDING_CURSE: 1
  VANISHING_CURSE: 1
  SHARPNESS: 10
  SMITE: 10
  BANE_OF_ARTHROPODS: 10
  KNOCKBACK: 5
  FIRE_ASPECT: 5
  LOOTING: 5
  SWEEPING_EDGE: 5
  PROTECTION: 10
  FIRE_PROTECTION: 10
  FEATHER_FALLING: 10
  BLAST_PROTECTION: 10
  PROJECTILE_PROTECTION: 10
  RESPIRATION: 5
  THORNS: 5
  DEPTH_STRIDER: 5
  FROST_WALKER: 2
  SOUL_SPEED: 5
  SWIFT_SNEAK: 5
  EFFICIENCY: 10
  FORTUNE: 5
  LUCK_OF_THE_SEA: 5
  LURE: 5
  LUNGE: 5
  POWER: 10
  PUNCH: 5
  UNBREAKING: 10
  PIERCING: 5
  QUICK_CHARGE: 5
  LOYALTY: 5
  IMPALING: 10
  RIPTIDE: 5
  BREACH: 4
  DENSITY: 5
  WIND_BURST: 3
blacklist: null
```
