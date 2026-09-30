# Commands and permissions

These commands are administrator tools. `<argument>` is required; `[argument]` is optional. Bukkit first checks the base permission `theosis.command` for `/theosis`, then the subcommand applies its own check.

| Command | Effect | Additional permission / context |
| --- | --- | --- |
| `/theosis` | Shows command help. | Base permission. |
| `/theosis reload` | Reloads configs/languages and restarts modules. | `theosis.admin`; player or console. |
| `/theosis hub` | Opens the administrator GUI. | `theosis.hub` **or** `theosis.admin`; player only. |
| `/theosis perk add <perk_id> [level]` | Adds or replaces that perk on the held item; requested level is clamped to the perk maximum. | `theosis.admin` **or** `theosis.dev`; player, Perks module. |
| `/theosis gem <gem_id> [tier]` | Gives the executor a gem; tier is clamped to that gem's maximum. | `theosis.admin` **or** `theosis.dev`; player, Gems module. |
| `/theosis boss spawn [player]` | Requests a boss for the selected online player; defaults to the executor. Placement can fail. | `theosis.admin`; console must supply a player. |
| `/theosis boss clear` | Removes tracked active bosses in the executor's world. | `theosis.admin`; player. |
| `/theosis boss clear all` | Removes tracked active bosses across worlds. | `theosis.admin`; player or console. |
| `/theosistier help` | Shows tier command help. | `theosis.admin.tier`. |
| `/theosistier get <player>` | Displays tier, lock, and override. | Online player target. |
| `/theosistier set <player> <1-5>` | Sets tier and applies an override/lock. | Online player target. |
| `/theosistier add <player> <delta>` | Changes tier within 1–5 and applies an override/lock. | Online player target. |
| `/theosistier lock <player>` | Locks the current progression tier. | Online player target. |
| `/theosistier unlock <player>` | Removes override and lock, returning to automatic progression. | Online player target. |
| `/theosistier clear <player>` | Alias of `unlock`. | Online player target. |

All `/theosistier` actions require `theosis.admin.tier` at the command registration layer; its handler also accepts an operator. The tier module must be available.

The declared permissions `theosis.command`, `theosis.admin`, `theosis.dev`, and `theosis.admin.tier` default to operators. `theosis.hub` is checked in code but is not separately declared with a default in `plugin.yml`. When granting selective access, grant the base permission as well as the required subcommand permission.

Examples:

```text
/theosis gem theosis:ruby 2
/theosis perk add theosis:lava_walk 1
/theosistier get PlayerName
```

The perk and gem commands are administrative editing tools, not survival recipes. Use the exact IDs listed in [[Perks]] and [[Gems]].

<details>
<summary>Hidden/experimental administrator command: approximate structure lookup</summary>

`/theosis locate <structure_id>`

**This is an approximate helper, not a fully reliable locator. It can fail or return an inaccurate location.** It looks up the nearest recorded placement of the requested structure in the player's current world, using horizontal distance. It does not scan or generate unexplored terrain, and a stored record does not prove the structure is still intact. Missing records can produce no result even if a structure exists.

Requires `theosis.command` and either `theosis.admin` or `theosis.dev`, an in-game player, and the Structures module. It is deliberately omitted from ordinary command help and top-level tab completion.

Example: `/theosis locate tower`. Use the exact IDs in [[Structures]]. The result contains coordinates and a clickable `/tp` action; clicking still depends on teleport permissions. If the stored Y is unavailable, the suggested teleport uses your current Y, which may be unsuitable.

</details>
