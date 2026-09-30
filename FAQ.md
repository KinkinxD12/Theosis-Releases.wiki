# FAQ

## Does Theosis need dependencies, mods, or the pack?

No other plugin or client mod is required for core gameplay. The resource pack is optional. Geyser/Floodgate and LootrPlugin are optional integrations. Bedrock connections still require the appropriate Geyser setup.

## Why is rarity missing from item names?

The default is `Show_raritie_item: false` in `rarities.yml`. Set it to `true` and reload. Rarity can exist internally even when its prefix is hidden.

## Why do ordinary mobs not drop Theosis equipment?

`loot.vanilla_mob_drops.enabled` defaults to `false`. Its player-kill, hostile, spawner, dimension-chance, and rarity restrictions also apply. Boss rewards are a different source.

## Why can I not get Mythic from awakening?

The bundled awakening profiles only contain Common, Uncommon, and Rare. Dust improves the weighted roll and lowers the XP cost; it does not let the player choose any rarity.

## Why does a structure not generate?

Check module/worldgen switches, exact `allowed_worlds` names, new/old chunk options, structure weights, environment/biome filters, spawn/structure spacing, and terrain checks. A per-chunk attempt chance is not a guaranteed placement. The approximate locate helper only knows recorded placements.

## Why do gems look like pottery sherds?

That is the normal vanilla fallback without the pack. See [[Resource-Pack]] for the matching pack, delivery, selector conflicts, and Bedrock mappings.

## Can I recover a socketed gem with a stonecutter?

The current removal operation destroys the first installed gem, leaving its socket empty. Retrieve the edited equipment from the input. Do not use this as a gem-recovery method.

## Will a tome preserve my equipment?

Crude and Refined tomes consume it. The Perfect Tome preserves the item while cleaning its enchantments and excludes curses from the extracted book. See [[Crafting-and-Stations]].

## Does the Lantern stop every danger?

It is a sanctuary against Theosis elites in the lantern's chunk and vertical band, not universal mob/PvP/environment protection. It also prevents attacking those elites from safety.

## Why did a recipe change not apply after reload?

Use a full server restart for recipe registry changes. `/theosis reload` reloads configuration and restarts modules without rebuilding the global recipe registry.

## Why does changing a YAML value seem ineffective?

Check the exact path, source-specific controls, existing saved values, and [[Configuration-Notes]]. Some operations use separate settings even when labels look similar. Test future generated items rather than assuming every existing item is rerolled.
