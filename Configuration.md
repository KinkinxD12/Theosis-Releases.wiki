# Configuration

Theosis is modular: most systems are separated into dedicated YAML files.

## Main files
- `config.yml`  
  Modules enable/disable, locale, tiers, loot toggles, compatibility.
- `perks.yml`  
  Perk registry, weights, levels, caps, generation rules.
- `gems.yml`  
  Gem registry, tiers, socket rules, anvil settings, PvP/PvE caps.
- `rarities.yml`  
  Rarity weights + min/max perks & sockets per rarity.
- `structures.yml`  
  Towers/worldgen rules, performance budgets, biome rules.
- `bosses.yml`  
  Boss spawn timers, scaling, dimension caps, bossbar/announce.
- `variants.yml`  
  Mob variants, spawn rules, behavior toggles.
- `names.yml`  
  Custom names pool for items/bosses.
- `lang/en_us.yml` + `lang/es_mx.yml`  
  Translations.

## Recommended workflow for admins
1) Start with `config.yml` (enable modules)
2) Tune `rarities.yml` (drop rates + progression)
3) Balance `perks.yml` & `gems.yml`
4) Adjust worldgen in `structures.yml`
5) Final polish in `names.yml` + `lang/*`