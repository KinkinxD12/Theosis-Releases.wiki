# Systems and modules

Modules can be enabled individually, but some systems depend on another **internal module**. This does not mean another plugin is required.

| System | Enable controls | What it does |
| --- | --- | --- |
| Perks | `config.yml: modules.perks` and `perks.yml: perks.enabled` | Item abilities and their runtime handlers. |
| Gems | `modules.gems` and `gems.yml: gems.enabled` | Gems, sockets, upgrades, removal, and gem effects. |
| Structures | `modules.structures` and `structures.yml: structures.enabled` | NBT structures, world generation, and their loot. |
| Bosses | `modules.bosses` and `bosses.yml: bosses.enabled` | Random/structure encounters, behavior, scaling, rewards. |
| Tiers | `modules.tiers` and `tiers.enabled` in `config.yml` | Player milestones and combat scaling. |
| Variants | `modules.variants` and `variants.yml: variants.enabled` | Altered forms of selected creatures. |
| Arcane Library | `modules.enchant_library` and `enchant_library.enabled` | Enchantment storage and withdrawal. |
| Decomposition Table | `modules.arcane_decomposition_table` and `arcane_decomposition_table.enabled` | Gem recycling, dust, and extraction tomes. |
| Arcane Chisel | `modules.chisel_arcane` and `chisel_arcane_settings.enabled`; Perks must load | Resonance, perk editing, and awakening. |
| Arcane Lantern | `modules.arcane_lantern` and `bosses.yml: bosses.arcane_lantern.enabled` | Sanctuary against Theosis bosses and variants. |
| Arcane Anvil | `arcane_anvil.enabled` in `config.yml` | Dedicated interface for enabled gem/library/tome operations. There is no bundled `modules.arcane_anvil` switch. |
| Loot | Loaded when the Perks module loads | Loot profiles and listeners. See [[Loot-and-Rarities]] for the separate source controls. There is no bundled `modules.loot` switch. |

Most module switches default to enabled. `gems.runtime.enabled` separately controls gem effects. Turning off a system does not erase its persistent item or world data.

Read [[Configuration]] for exact file locations, [[Crafting-and-Stations]] for player interactions, and [[Configuration-Notes]] for settings whose current behavior differs from their apparent name.
