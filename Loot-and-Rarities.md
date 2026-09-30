# Loot, rarity, and awakening

The five rarity IDs are `COMMON`, `UNCOMMON`, `RARE`, `EPIC`, and `MYTHIC`. Rarity controls generation ranges and base stat rolls. Perks, sockets, installed gems, and vanilla enchantments remain separate properties.

## Loot sources

| Source | Main controls |
| --- | --- |
| Eligible vanilla generated container loot | The dimension profile in `loot/overworld.yml`, `loot/nether.yml`, or `loot/end.yml`. |
| Theosis structure containers | Structure-specific loot level and gem tier limits in `structures.yml`, with loot profiles. |
| Boss rewards | `bosses.yml: bosses.loot` plus boss/generation rules. |
| Ordinary mob drops | `config.yml: loot.vanilla_mob_drops`; disabled by default. |
| Awakening ordinary equipment | `config.yml: chisel_arcane_settings.awakening`. |

Changing probabilities affects future rolls. It is not a command to refill previously looted chests or reroll every existing item.

Ordinary mob drops default to player-attributed hostile kills, exclude spawner/trial-spawner mobs, and use these independent source chances: Overworld **1.5%**, Nether **0.8%**, End **0.4%**. The default allowed rarity ranges are Common–Rare, Uncommon–Epic, and Rare–Mythic respectively. Enable this source explicitly if desired.

## Weights are relative

For an eligible weighted pool, `chance = weight / sum of eligible weights`. A weight of 30 is not automatically 30%. Different sources use different pools and restrictions. The rarity weights in `rarities.yml` are not a universal drop-rate table for every source.

Profiles also specify item counts, eligible materials, fallback injection when no suitable gear is present, enchantment ranges, and per-rarity perk/socket ranges. Unsupported materials are version-dependent; adding a name to YAML does not create a new Minecraft material.

## Rarity display and statistics

In `rarities.yml`, set the exactly spelled key `Show_raritie_item: true` to show the rarity before the item name. Its bundled value is `false`. Customize visible labels under `rarity_item_names`, retaining the rarity IDs. Reload refreshes loaded/accessed items; closed storage is not all scanned at once.

Each `rarities.<ID>` entry defines weight, perk/socket ranges, level bonus, and category-specific stat ranges. Damage, speed, armor, toughness, and knockback resistance have their own ranges. `jackpot_rolls` can improve stat rolls afterward; `highest_only` controls whether only the highest successful jackpot applies. `stat_rolls` shapes attack-speed rolls, while `soft_caps` bounds the resulting bonuses/penalties.

Generation is also constrained by `perks.generation`, `perks.sockets`, item categories, eligible perks, and source-specific profiles. A configured maximum is not a guarantee that enough compatible perks can be found.

## Awakening

Use **Awaken Item** at the Arcane Chisel with eligible equipment that does not already have Theosis rarity. Arcane Dust is optional. It changes the cost and weighted rarity pool, not a guaranteed selection.

| Catalyst | XP levels | Common weight | Uncommon weight | Rare weight |
| --- | --- | --- | --- | --- |
| None | 30 | 80 | 20 | 1 |
| Crude Dust | 20 | 65 | 30 | 5 |
| Refined Dust | 12 | 25 | 60 | 15 |
| Pure Dust | 6 | 0 | 45 | 55 |

The first row totals **101**, so its Rare chance is 1/101, not exactly 1%. The bundled profiles do not roll Epic or Mythic. Output limits separately constrain perks, perk level, and sockets for the selected rarity. The YAML's `apply_random_name` controls name generation.

See [[Config-Main]], [[Config-Rarities]], and [[Config-Loot]] for every bundled value; [[Configuration-Notes]] explains source-control limitations.
