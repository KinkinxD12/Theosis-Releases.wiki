# Configuration notes and implementation limits

These notes distinguish bundled settings from verified code behavior in the audited 1.1 snapshot. They document existing behavior; the wiki update does not change plugin code.

## Socket Core cap path

`gems.yml` contains `gems.sockets_max: 5`, but the current Socket Core anvil operation reads **`gems.runtime.sockets_max`**, falling back to 5. Editing only the top-level `gems.sockets_max` is therefore not a reliable way to change Socket Core expansion. If tuning this operation on this build, put the value under `gems.runtime.sockets_max` and verify it on a test item. Generation socket limits in `perks.yml` are separate.

## Loot toggles are source-specific

The optional ordinary-mob listener explicitly combines `loot.enabled`, `loot.apply_to_mobs`, and `loot.vanilla_mob_drops.enabled`. The current vanilla container generation listener checks the selected **loot profile's `enabled`** value. Do not describe `loot.enabled` or `loot.apply_to_chests` as a verified universal switch for every chest source. Disable the relevant dimension profile to stop its vanilla container augmentation, and tune structure/boss loot independently.

Likewise, the presence of legacy-looking flags such as `perks.apply_to_generated_loot` and `perks.apply_to_mob_drops` is not proof that every active source consults them. Consult source-specific controls and verify the affected source after changing a setting.

## Defaults versus fallbacks

The bundled `resourcepack.yml` has `auto_send: false`, although the delivery class's missing-key fallback is `true`. Existing values, bundled defaults, and code fallbacks are distinct. Keep the key explicit instead of deleting it to disable delivery.

## Registered content versus YAML

The source registers `theosis:last_stand`, but the bundled `perks.yml` has no entry for it. Its descriptor defaults are Uncommon, Shield, maximum level 2, weight 7. Treat it separately from the 99 configured perk entries; absence from the YAML does not by itself prove a registered perk is disabled.

Adding a new arbitrary ID to `perks.registry` or `gems.registry` does not implement a new ability. Existing Java implementations define behavior; YAML adjusts the settings they support.

## Reload and experimental lookup

Recipe changes require a normal restart because the recipe registry is not rebuilt during `/theosis reload`. Pack delivery is join-triggered. Geyser mappings require Geyser restart. The hidden structure lookup is approximate and can fail; see the expandable note in [[Commands]].
