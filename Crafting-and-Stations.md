# Crafting and arcane stations

These are the recipes implemented in the audited source. `.` means an empty crafting slot. Shaped grids are shown in their registered layout; shapeless recipes can be arranged freely. Custom ingredients such as Arcane Dust must be genuine Theosis items, not vanilla items renamed in an anvil.

## Arcane Chisel

Craft vertically in a crafting table:

```text
.  Stonecutter     .
.  Crafting Table .
.  Hopper         .
```

Place the resulting Arcane Chisel and right-click it. Deposit equipment that already has Theosis rarity to gain **Resonance**, then use it to remove, upgrade, or inscribe eligible perks. Ordinary equipment without rarity cannot be deposited. Confirming a deposit consumes the deposited equipment. Storage is per player, with a default cap of 100,000 Resonance.

| Item rarity | Resonance per eligible deposited item |
| --- | --- |
| Common | 2 |
| Uncommon | 4 |
| Rare | 8 |
| Epic | 16 |
| Mythic | 64 |

Default costs: remove a perk **250**, upgrade **750**, inscribe **2,000**. Compatible category, rarity, existing perks, and level/cap checks still apply. Settings live under `chisel_arcane_settings` in `config.yml`. Do not confuse these inscription limits with the separate generation limits in `rarities.yml` and `perks.yml`.

The **Awaken Item** option uses XP levels and optional dust to give eligible non-rarity equipment Theosis properties. See [[Loot-and-Rarities]] for the actual weighted profiles. It is not a menu for choosing any rarity.

## Arcane Library Barrel

Craft with **5 Eyes of Ender**, **1 Barrel**, and **1 Nether Star**:

```text
Eye  Eye     Eye
Eye  Barrel  Eye
.    Star    .
```

Then place the crafted barrel facing horizontally and build this wall around it, viewed from its front:

```text
Shelf  Shelf   Shelf
Shelf  Barrel  Shelf
```

These are five bookshelves, in the same vertical plane as the barrel. Normal or chiseled bookshelves are accepted by default; `allow_bookshelf_and_chiseled_bookshelf: false` requires chiseled shelves.

Right-click to open. Deposit enchanted books with **exactly one enchantment**. The library stores points separately for each enchantment. A level `L` book contributes/costs `L × (L + 1) / 2` points: I = 1, II = 3, V = 15, X = 55. Default total capacity is 3,000 points. The maximum withdrawal level defaults to 10, but single-level enchantments remain capped at 1.

Left-click an enchantment to withdraw the highest affordable level; right-click to select a level. The owner manages public/private access and allowed players. Libraries are public by default. Apply library books with equipment in the left anvil input and the library book in the right; compatibility and enchantment conflicts still apply.

## Arcane Decomposition Table

This is a **world-built structure**, not a crafting-grid recipe:

```text
Respawn Anchor
Barrel
```

Put an anchor directly on top of a barrel, then right-click either block. The enabled module intercepts interaction with this valid structure. Insert up to **16 gems of the same ID and tier**, then start decomposition. Collect the dust through the table's barrel/storage interface.

| Gem tier | Output per gem | Time for first gem | Time per additional gem |
| --- | --- | --- | --- |
| I | 3 Crude Dust | 80 ticks | 8 ticks |
| II | 2 Refined Dust | 120 ticks | 16 ticks |
| III | 1 Pure Dust | 160 ticks | 24 ticks |

The input gems are consumed. Batch time is `base time + (gem count - 1) × additional time`. Timings/yields are configurable under `arcane_decomposition_table`. At normal server speed, 20 ticks is one second.

## Arcane extraction tomes

Surround a normal **Book** with **8 matching Theosis Arcane Dust**:

```text
Dust  Dust  Dust
Dust  Book  Dust
Dust  Dust  Dust
```

| Dust | Crafted tome | Result when combined with enchanted equipment |
| --- | --- | --- |
| Crude | Crude Arcane Tome | Extracts a randomly chosen half of the enchantment entries, rounded up, into a book. **Consumes the base item.** |
| Refined | Refined Arcane Tome | Extracts all enchantments into a book. **Consumes the base item.** |
| Pure | Perfect Arcane Tome | Extracts non-curse enchantments and returns the original item with its enchantments cleaned. Binding/Vanishing curses are excluded from the output book. |

The tome is consumed. The default vanilla-anvil extraction cost is **12 levels**. A target containing only curses cannot produce a Perfect Tome result. Tomes target equipment, not books. Ordinary gunpowder, sugar, or glowstone dust does not substitute for marked Arcane Dust.

## Arcane Anvil

Shapeless recipe: **Anvil + Eye of Ender**. Both materials can be configured in `arcane_anvil.recipe`.

Place it and right-click to open. Add the inputs, inspect the preview/XP cost, and confirm **Forge**. It delegates to enabled gem, library-book, and tome operations. It is not documented as a replacement for every vanilla anvil recipe.

`anvil.mode: VANILLA` is the bundled mode for Theosis operations in vanilla anvils. Set `anvil.mode: ARCANE` to route those operations through the dedicated station and stop handling them in vanilla anvils. Keep `arcane_anvil.enabled: true` when using ARCANE mode.

The Arcane Anvil defaults to 25 durability. Each successful forge consumes one durability; `break_chance_per_use: 0.12` gives a 12% chance to consume an extra point while more than one remains after the normal cost. It breaks when durability reaches zero, not through a 12% instant-break roll at full durability. Its own extraction cost defaults to 10 levels, and gem upgrade costs are under `arcane_anvil.xp_costs`. The separate `anvil_assistance` presets affect vanilla anvils only.

## Arcane Lantern

Shapeless recipe: **Lantern + Rotten Flesh**. Soul Lanterns are also supported; the code registers compatible lantern materials available in the server version.

Place the crafted lantern to protect its **own 16 × 16 chunk**, within **8 blocks vertically above/below the lantern** by default. Only one Arcane Lantern can be registered in a chunk. Its outer elite barrier has a separate default margin of 4 blocks; this does not extend the player's protected area.

The sanctuary prevents eligible Theosis boss/variant spawning and blocks their attacks against protected players. Protected players also cannot use the sanctuary to freely damage those elites. It is not universal protection against ordinary mobs, PvP, or environmental damage. Break the lantern to remove that sanctuary and recover the item.

Enable it in `config.yml: modules.arcane_lantern`; tune protection in `bosses.yml: bosses.arcane_lantern`.

## Gem operations

| Station | Inputs/action | Result |
| --- | --- | --- |
| Configured anvil | Equipment + gem | Uses the first empty socket; consumes the gem. |
| Configured anvil | Two gems with the same ID and tier | One gem of the next tier, if that gem supports it. |
| Configured anvil | Equipment + Socket Core | Adds socket capacity up to the effective cap. |
| Ordinary stonecutter | Socketed equipment; click the result | Removes the first installed gem. The gem is **destroyed**, and the edited equipment remains in the input slot to retrieve. |

See [[Gems]] for costs, caps, and the Socket Core configuration caveat.
