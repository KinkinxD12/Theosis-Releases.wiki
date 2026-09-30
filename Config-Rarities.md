# Rarity configuration

`Show_raritie_item` and `rarity_item_names` control prefixes. `rarities` defines the five supported rarity IDs and their generation/stat ranges. The `stats` categories separate melee, sword, axe, trident, polearm, mace, and armor slots. Values ending in `_bonus_min`/`_bonus_max` are additional stat ranges rather than the complete vanilla item stat.

`jackpot_rolls` contains independent chance/multiplier tiers and highest-only selection. `stat_rolls` shapes positive/negative speed rolls. `soft_caps` caps category-specific bonuses, penalties, and minimum final attack speed. Different loot profiles can supply their own perk/socket/rarity ranges; see [[Loot-and-Rarities]].

## Complete bundled defaults

These are parsed from the reviewed source defaults. YAML comments are omitted; values and nesting are retained. Your installed configuration may differ.

### `rarities.yml`

```yaml
Show_raritie_item: false
rarity_item_names:
  COMMON: '&f&lᴄᴏᴍᴍᴏɴ:'
  UNCOMMON: '&a&lᴜɴᴄᴏᴍᴍᴏɴ:'
  RARE: '&d&lʀᴀʀᴇ:'
  EPIC: '&5&lᴇᴘɪᴄ:'
  MYTHIC: '&6&lᴍʏᴛʜɪᴄ:'
rarities:
  COMMON:
    color: '&f'
    weight: 40
    min_perks: 1
    max_perks: 3
    socket_min: 1
    socket_max: 3
    level_bonus: 0
    stats:
      melee:
        attack_damage_bonus_min: 0.5
        attack_damage_bonus_max: 2.5
        attack_speed_bonus_min: -0.45
        attack_speed_bonus_max: 0.55
      sword:
        attack_damage_bonus_min: 1.0
        attack_damage_bonus_max: 3.5
        attack_speed_bonus_min: -0.45
        attack_speed_bonus_max: 0.7
      axe:
        attack_damage_bonus_min: 1.5
        attack_damage_bonus_max: 4.0
        attack_speed_bonus_min: -0.55
        attack_speed_bonus_max: 0.55
      trident:
        attack_damage_bonus_min: 1.5
        attack_damage_bonus_max: 4.0
        attack_speed_bonus_min: -0.65
        attack_speed_bonus_max: 0.7
      polearm:
        attack_damage_bonus_min: 1.5
        attack_damage_bonus_max: 4.0
        attack_speed_bonus_min: -0.7
        attack_speed_bonus_max: 0.7
      mace:
        attack_damage_bonus_min: 2.0
        attack_damage_bonus_max: 4.5
        attack_speed_bonus_min: -0.6
        attack_speed_bonus_max: 0.45
      armor:
        helmet:
          armor_bonus_min: 0.5
          armor_bonus_max: 1.5
          toughness_bonus_min: 0.0
          toughness_bonus_max: 0.5
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.0
        chestplate:
          armor_bonus_min: 0.5
          armor_bonus_max: 2.0
          toughness_bonus_min: 0.0
          toughness_bonus_max: 0.5
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.0
        leggings:
          armor_bonus_min: 0.5
          armor_bonus_max: 2.0
          toughness_bonus_min: 0.0
          toughness_bonus_max: 0.5
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.0
        boots:
          armor_bonus_min: 0.5
          armor_bonus_max: 1.5
          toughness_bonus_min: 0.0
          toughness_bonus_max: 0.5
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.0
  UNCOMMON:
    color: '&a'
    weight: 30
    min_perks: 1
    max_perks: 3
    socket_min: 1
    socket_max: 3
    level_bonus: 0
    stats:
      melee:
        attack_damage_bonus_min: 2.0
        attack_damage_bonus_max: 5.0
        attack_speed_bonus_min: -0.55
        attack_speed_bonus_max: 0.65
      sword:
        attack_damage_bonus_min: 2.5
        attack_damage_bonus_max: 6.0
        attack_speed_bonus_min: -0.55
        attack_speed_bonus_max: 0.8
      axe:
        attack_damage_bonus_min: 3.0
        attack_damage_bonus_max: 6.5
        attack_speed_bonus_min: -0.65
        attack_speed_bonus_max: 0.65
      trident:
        attack_damage_bonus_min: 3.0
        attack_damage_bonus_max: 6.5
        attack_speed_bonus_min: -0.75
        attack_speed_bonus_max: 0.8
      polearm:
        attack_damage_bonus_min: 3.0
        attack_damage_bonus_max: 6.5
        attack_speed_bonus_min: -0.8
        attack_speed_bonus_max: 0.8
      mace:
        attack_damage_bonus_min: 3.5
        attack_damage_bonus_max: 7.0
        attack_speed_bonus_min: -0.65
        attack_speed_bonus_max: 0.55
      armor:
        helmet:
          armor_bonus_min: 1.5
          armor_bonus_max: 3.0
          toughness_bonus_min: 0.0
          toughness_bonus_max: 1.0
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.01
        chestplate:
          armor_bonus_min: 2.0
          armor_bonus_max: 4.0
          toughness_bonus_min: 0.0
          toughness_bonus_max: 1.0
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.01
        leggings:
          armor_bonus_min: 2.0
          armor_bonus_max: 4.0
          toughness_bonus_min: 0.0
          toughness_bonus_max: 1.0
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.01
        boots:
          armor_bonus_min: 1.5
          armor_bonus_max: 3.0
          toughness_bonus_min: 0.0
          toughness_bonus_max: 1.0
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.01
  RARE:
    color: '&d'
    weight: 18
    min_perks: 2
    max_perks: 4
    socket_min: 1
    socket_max: 3
    level_bonus: 1
    stats:
      melee:
        attack_damage_bonus_min: 4.5
        attack_damage_bonus_max: 8.5
        attack_speed_bonus_min: -0.65
        attack_speed_bonus_max: 0.8
      sword:
        attack_damage_bonus_min: 5.5
        attack_damage_bonus_max: 10.0
        attack_speed_bonus_min: -0.65
        attack_speed_bonus_max: 0.95
      axe:
        attack_damage_bonus_min: 6.5
        attack_damage_bonus_max: 11.0
        attack_speed_bonus_min: -0.75
        attack_speed_bonus_max: 0.8
      trident:
        attack_damage_bonus_min: 6.5
        attack_damage_bonus_max: 11.0
        attack_speed_bonus_min: -0.85
        attack_speed_bonus_max: 0.95
      polearm:
        attack_damage_bonus_min: 6.5
        attack_damage_bonus_max: 11.0
        attack_speed_bonus_min: -0.9
        attack_speed_bonus_max: 0.95
      mace:
        attack_damage_bonus_min: 7.5
        attack_damage_bonus_max: 12.0
        attack_speed_bonus_min: -0.75
        attack_speed_bonus_max: 0.7
      armor:
        helmet:
          armor_bonus_min: 2.5
          armor_bonus_max: 4.5
          toughness_bonus_min: 0.5
          toughness_bonus_max: 1.5
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.02
        chestplate:
          armor_bonus_min: 4.0
          armor_bonus_max: 7.0
          toughness_bonus_min: 0.5
          toughness_bonus_max: 1.5
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.02
        leggings:
          armor_bonus_min: 4.0
          armor_bonus_max: 7.0
          toughness_bonus_min: 0.5
          toughness_bonus_max: 1.5
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.02
        boots:
          armor_bonus_min: 2.5
          armor_bonus_max: 4.5
          toughness_bonus_min: 0.5
          toughness_bonus_max: 1.5
          knockback_resistance_bonus_min: 0.0
          knockback_resistance_bonus_max: 0.02
  EPIC:
    color: '&5'
    weight: 9
    min_perks: 2
    max_perks: 5
    socket_min: 1
    socket_max: 4
    level_bonus: 1
    stats:
      melee:
        attack_damage_bonus_min: 8.0
        attack_damage_bonus_max: 13.0
        attack_speed_bonus_min: -0.75
        attack_speed_bonus_max: 0.95
      sword:
        attack_damage_bonus_min: 10.0
        attack_damage_bonus_max: 16.0
        attack_speed_bonus_min: -0.75
        attack_speed_bonus_max: 1.05
      axe:
        attack_damage_bonus_min: 12.0
        attack_damage_bonus_max: 18.0
        attack_speed_bonus_min: -0.85
        attack_speed_bonus_max: 0.9
      trident:
        attack_damage_bonus_min: 12.0
        attack_damage_bonus_max: 18.0
        attack_speed_bonus_min: -0.95
        attack_speed_bonus_max: 1.05
      polearm:
        attack_damage_bonus_min: 12.0
        attack_damage_bonus_max: 18.0
        attack_speed_bonus_min: -1.0
        attack_speed_bonus_max: 1.05
      mace:
        attack_damage_bonus_min: 14.0
        attack_damage_bonus_max: 20.0
        attack_speed_bonus_min: -0.85
        attack_speed_bonus_max: 0.85
      armor:
        helmet:
          armor_bonus_min: 4.0
          armor_bonus_max: 7.0
          toughness_bonus_min: 1.0
          toughness_bonus_max: 2.5
          knockback_resistance_bonus_min: 0.01
          knockback_resistance_bonus_max: 0.03
        chestplate:
          armor_bonus_min: 6.0
          armor_bonus_max: 11.0
          toughness_bonus_min: 1.0
          toughness_bonus_max: 2.5
          knockback_resistance_bonus_min: 0.01
          knockback_resistance_bonus_max: 0.03
        leggings:
          armor_bonus_min: 6.0
          armor_bonus_max: 11.0
          toughness_bonus_min: 1.0
          toughness_bonus_max: 2.5
          knockback_resistance_bonus_min: 0.01
          knockback_resistance_bonus_max: 0.03
        boots:
          armor_bonus_min: 4.0
          armor_bonus_max: 7.0
          toughness_bonus_min: 1.0
          toughness_bonus_max: 2.5
          knockback_resistance_bonus_min: 0.01
          knockback_resistance_bonus_max: 0.03
  MYTHIC:
    color: '&6'
    weight: 3
    min_perks: 3
    max_perks: 6
    socket_min: 2
    socket_max: 5
    level_bonus: 2
    stats:
      melee:
        attack_damage_bonus_min: 13.0
        attack_damage_bonus_max: 20.0
        attack_speed_bonus_min: 0.0
        attack_speed_bonus_max: 1.05
      sword:
        attack_damage_bonus_min: 16.0
        attack_damage_bonus_max: 24.0
        attack_speed_bonus_min: 0.0
        attack_speed_bonus_max: 1.15
      axe:
        attack_damage_bonus_min: 18.0
        attack_damage_bonus_max: 26.0
        attack_speed_bonus_min: 0.0
        attack_speed_bonus_max: 1.0
      trident:
        attack_damage_bonus_min: 18.0
        attack_damage_bonus_max: 26.0
        attack_speed_bonus_min: 0.0
        attack_speed_bonus_max: 1.15
      polearm:
        attack_damage_bonus_min: 18.0
        attack_damage_bonus_max: 26.0
        attack_speed_bonus_min: 0.0
        attack_speed_bonus_max: 1.15
      mace:
        attack_damage_bonus_min: 20.0
        attack_damage_bonus_max: 28.0
        attack_speed_bonus_min: 0.0
        attack_speed_bonus_max: 0.95
      armor:
        helmet:
          armor_bonus_min: 6.0
          armor_bonus_max: 9.0
          toughness_bonus_min: 2.0
          toughness_bonus_max: 3.5
          knockback_resistance_bonus_min: 0.02
          knockback_resistance_bonus_max: 0.06
        chestplate:
          armor_bonus_min: 9.0
          armor_bonus_max: 14.0
          toughness_bonus_min: 2.0
          toughness_bonus_max: 3.5
          knockback_resistance_bonus_min: 0.02
          knockback_resistance_bonus_max: 0.06
        leggings:
          armor_bonus_min: 9.0
          armor_bonus_max: 14.0
          toughness_bonus_min: 2.0
          toughness_bonus_max: 3.5
          knockback_resistance_bonus_min: 0.02
          knockback_resistance_bonus_max: 0.06
        boots:
          armor_bonus_min: 6.0
          armor_bonus_max: 9.0
          toughness_bonus_min: 2.0
          toughness_bonus_max: 3.5
          knockback_resistance_bonus_min: 0.02
          knockback_resistance_bonus_max: 0.06
jackpot_rolls:
  enabled: true
  highest_only: true
  tiers:
    lucky:
      chance: 0.02
      stat_multiplier_min: 1.08
      stat_multiplier_max: 1.18
    masterwork:
      chance: 0.0025
      stat_multiplier_min: 1.18
      stat_multiplier_max: 1.38
    divine:
      chance: 0.0005
      stat_multiplier_min: 1.35
      stat_multiplier_max: 1.6
    apex:
      chance: 0.0001
      stat_multiplier_min: 1.6
      stat_multiplier_max: 1.85
stat_rolls:
  attack_speed_positive_chance: 0.72
  attack_speed_positive_power: 0.75
  attack_speed_negative_power: 1.35
soft_caps:
  melee_attack_damage_bonus: 45.0
  sword_attack_damage_bonus: 50.0
  axe_attack_damage_bonus: 52.0
  trident_attack_damage_bonus: 52.0
  mace_attack_damage_bonus: 55.0
  polearm_attack_damage_bonus: 52.0
  melee_attack_speed_bonus: 1.05
  sword_attack_speed_bonus: 1.15
  axe_attack_speed_bonus: 1.0
  trident_attack_speed_bonus: 1.15
  mace_attack_speed_bonus: 0.95
  polearm_attack_speed_bonus: 1.15
  melee_attack_speed_penalty: -0.85
  sword_attack_speed_penalty: -0.9
  axe_attack_speed_penalty: -1.0
  trident_attack_speed_penalty: -1.1
  mace_attack_speed_penalty: -1.0
  polearm_attack_speed_penalty: -1.15
  melee_attack_speed_min_final: 0.7
  sword_attack_speed_min_final: 0.75
  axe_attack_speed_min_final: 0.45
  trident_attack_speed_min_final: 0.55
  mace_attack_speed_min_final: 0.55
  polearm_attack_speed_min_final: 0.5
  helmet_armor_bonus: 15.0
  chestplate_armor_bonus: 22.0
  leggings_armor_bonus: 22.0
  boots_armor_bonus: 15.0
  helmet_toughness_bonus: 8.0
  chestplate_toughness_bonus: 8.0
  leggings_toughness_bonus: 8.0
  boots_toughness_bonus: 8.0
```
