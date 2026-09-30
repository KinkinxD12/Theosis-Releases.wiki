# Bosses and mob variants

Bosses are encounters with their own abilities, scaling, rarity selection, and rewards. Variants are altered forms of selected ordinary mobs. Neither system means every creature is always converted or that all encounters use the same rules.

## Boss encounters

Random scheduling defaults to 30–55 minutes. Successful spawning still needs an eligible player/world and a valid placement; this is not a guaranteed world-wide spawn every interval. Boss bars, nearby announcements, sounds/beams, phase transitions, and lava-safety behavior are configurable.

Default type pools:

| Environment | Configured types |
| --- | --- |
| overworld | SLIME, SKELETON, ZOMBIE, PILLAGER, WITCH, SPIDER, ZOMBIFIED_PIGLIN, PHANTOM, VINDICATOR, STEVE |
| nether | WITHER_SKELETON, MAGMA_CUBE, GHAST, BLAZE, WITCH, ZOMBIFIED_PIGLIN, HOGLIN, ENDERMAN, SPIDER, STEVE |
| end | SHULKER, ENDERMAN, PHANTOM, STEVE |

The troll encounter option is enabled with a 4% configured chance and the Bee, Panda, Polar Bear, and Sheep pool. Rarity selection also considers progression and dimension restrictions. All three bundled dimension caps are Mythic, but that does not make Mythic equally likely for every player.

The ship, swamp base, and Nether fortress have dedicated structure-boss sections; their type, ability, and placement settings are independent from random scheduling.

## Boss ability guide

These summarize implemented kits. Numbers, cooldowns, summons, scaling, and availability depend on configuration and encounter state.

| Boss | Kit features |
| --- | --- |
| Slime | Enlarged form, slam, fang attacks, and slime minions. |
| Magma Cube | Enlarged form, slam, ranged-response buff, and splitting behavior. |
| Ghast | Meteor/fireball attacks, wail, and a vortex pull. |
| Zombie | Grasp attack and phase-two minions. |
| Pillager | Ravager companion, volleys, freezing/slowing attacks, and phase-two skeletons. |
| Skeleton | Arrow volleys with configured effects, teleporting, and axe minions. |
| Spider | Temporary webs, vanishing, and summoned spiders. |
| Steve | Equipment reflection, lightning, healing, and temporary climbing blocks. |
| Witch | Low-health regeneration, rabbit curse, hex/ritual attacks, and phase-two lightning. |
| Blaze | Shield, flame pulses, and a charged supernova. |
| Zombified Piglin | Horde summons, fanatic attacks, and combat bonuses tied to gold armor/frenzy. |
| Hoglin | Charge, stomp, and ranged-damage reduction. |
| Phantom | Dive attack, projectiles, and smaller phantom summons. |
| Vindicator | Shield behavior, bleeding, blink attack, and whirlwind. |
| Enderman | Swaps position with an eligible nearby target and briefly blinds them. |
| Wither Skeleton | Nearby Wither aura and a teleporting approach. |
| Shulker | Pull/damage/levitation pulse, bullets, and additional blindness at higher rarities. |
| Troll encounter | Charges toward the target and can apply nearby Darkness. |

The ship encounter uses a Skeleton captain with teleport, slash, and summons; the swamp base uses a leaping/summoning Vindicator. The Nether fortress pool is Wither Skeleton/Magma Cube with its own fireball, leap, and summon settings.

Not every built-in ability parameter is exposed in YAML. Enderman, Shulker, and Wither Skeleton behavior also contains code-defined timing/formulas. Do not create an invented `kits` section expecting it to override values the implementation never reads.

## Facing your shadow

The Steve encounter reflects part of the player's equipment: chestplate, leggings, boots, and hand equipment are copied, with a suitable melee-weapon fallback. It uses a classic Steve head rather than reproducing the player's full skin. This supports the lore metaphor of fighting your own shadow without promising a literal duplicate of all player statistics or powers.

Its kit includes configurable lightning, healing, and temporary block-climbing behavior. See [[Home]] for the fracture story and [[Config-Bosses]] for kit values.

## Variants

Allowed spawn reasons default to Natural, Chunk Generation, Patrol, Reinforcements, Spawner, and Spawn Egg. Creative and spectator targeting is ignored by default. Chances below are conditional variant chances, not a percentage of all mobs in the world.

| ID | Behavior | Configured chance |
| --- | --- | --- |
| `brute_creeper` | A melee-attacking creeper variant with configured damage, reach, and knockback. | 14% |
| `enderman_warp` | An Enderman variant with a chance-based teleport behavior and cooldown. | 19% |
| `zombie_venom` | A zombie variant that applies poison. | 16% |
| `phantom_grabber` | A phantom variant that grabs/lifts its target using configured heights. | 13% |
| `spider_web_trapper` | A spider variant that temporarily traps targets with webs. | 7% |
| `spider_brood` | A spider variant that releases spiderlings on death. | 5% |
| `arcane_archer` | An archer variant with teleport escapes and slowing arrows. | 8% |
| `mummified_leader` | A husk leader with minion behavior; desert restriction is enabled by default. | 8% |
| `wither_knight` | A Wither Skeleton variant with vertical knockback and Wither application. | 12% |

The Arcane Lantern provides a sanctuary against Theosis elites; see [[Crafting-and-Stations]]. Full boss and variant values are in [[Config-Bosses]] and [[Config-Variants]].
