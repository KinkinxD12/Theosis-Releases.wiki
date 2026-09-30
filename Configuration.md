# Configuration

Theosis stores server configuration under `plugins/Theosis`. This guide covers the bundled 1.1 snapshot; do not replace a customized installation blindly with the examples.

## How to configure it

1. Choose the systems in `config.yml: modules`, then check each system's own enable switch in [[Systems]].
2. Set world restrictions and the exact allowed world names for structure generation.
3. Tune source-specific loot profiles, rarity/stat ranges, and perk/gem limits together.
4. Configure stations, boss encounters, variants, and tiers using their dedicated sections.
5. Customize names, language, and optional resource-pack delivery.
6. Save valid YAML using spaces, run `/theosis reload`, and test the changed source/interaction. Restart for recipe registration changes.

## Files and complete reference

| File | Explained reference and all default values |
| --- | --- |
| `config.yml` | [[Main configuration\|Config-Main]] |
| `rarities.yml` | [[Rarity configuration\|Config-Rarities]] |
| `perks.yml` | [[Perk configuration\|Config-Perks]] |
| `gems.yml` | [[Gem configuration\|Config-Gems]] |
| `structures.yml` | [[Structure configuration\|Config-Structures]] |
| `bosses.yml` | [[Boss configuration\|Config-Bosses]] |
| `variants.yml` | [[Variant configuration\|Config-Variants]] |
| `loot/overworld.yml` | [[Loot profiles and enchantment caps\|Config-Loot]] |
| `loot/nether.yml` | [[Loot profiles and enchantment caps\|Config-Loot]] |
| `loot/end.yml` | [[Loot profiles and enchantment caps\|Config-Loot]] |
| `loot/enchants.yml` | [[Loot profiles and enchantment caps\|Config-Loot]] |
| `names.yml` | [[Name configuration\|Config-Names]] |
| `resourcepack.yml` | [[Pack delivery configuration\|Config-Resourcepack]] |

Language files are explained in [[Languages]]. The catalog pages [[Perks]], [[Gems]], [[Structures]], and [[Bosses-and-Variants]] provide entry-level context. Read [[Configuration-Notes]] for confirmed mismatches between some bundled keys and current readers.

## Units and limits

- **Weights:** relative selection weights among eligible entries; not fixed percentages.
- **Fractional chances:** 0.12 means 12% where the reader uses a 0–1 probability.
- **Percent fields:** `chance_percent: 1.5` means 1.5%, not 150%.
- **Ticks:** 20 ticks equals one second at normal tick rate.
- **Milliseconds:** 1,000 ms equals one second. Do not substitute ticks for `_ms` fields.
- **XP costs:** the documented station costs are experience levels.
- **Potion amplifiers:** 0 is level I, 1 is level II.
- **Ranges/caps:** a source pool, item category, generation hard cap, or operation-specific limit can further restrict a configured maximum.

Keep IDs, key spelling, indentation, and supported material names intact. Color/name changes do not change an item's internal rarity. Adding an unimplemented perk or gem ID does not add a new ability.
