# Player tiers

Theosis distinguishes **persistent progression tier** from **effective armor tier**. Removing armor does not normally erase progression, but can change your current defensive scaling.

| Progression tier | Default milestone |
| --- | --- |
| 1 | Starting tier. |
| 2 | Equip 3 armor pieces of the allowed rarities: Common, Uncommon, or Rare; mixing is allowed. Vanilla armor counts as Common by default. |
| 3 | Visit the Nether. |
| 4 | Be credited as the killer of a vanilla Wither or Ender Dragon. |
| 5 | Equip 4 Mythic armor pieces. |

These are milestone checks, not a requirement to complete every earlier row in order. Automatic progression only increases. Administrative `set`/`add` applies an override and lock; `unlock`/`clear` removes them.

Effective armor tier is calculated from equipped armor: 3 Mythic pieces yield 5; 3 Epic-or-better yield 4; 3 Rare-or-better yield 3; otherwise it uses the rounded average rarity score of eligible equipped pieces, bounded to 1–5. This is why the effective defense tier can differ from the progression milestone requiring 4 Mythic pieces.

`config.yml: tiers.combat` controls damage dealt, damage taken, the effective-armor defense option, and extra boss progression scaling. PvP application defaults to `false`. Notification settings control actionbar, chat, particles, and sound. Boss rarity-by-tier selection is configured separately in `bosses.yml`.

See [[Commands]] and [[Config-Main]].
