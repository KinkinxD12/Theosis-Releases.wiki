# Languages and presentation

The bundled locale files are: `de_de`, `en_old`, `en_us`, `es_ar`, `es_es`, `es_mx`, `es_uy`, `es_ve`, `pt_br`, `ru_ru`.

`plugin.default_locale` defaults to `en_us`; `plugin.fallback_locale` defaults to `es_mx`. Player-facing paths can use the player's locale with fallback. Loot naming also has a separate `loot.locale` setting (bundled `en_us`); do not assume every text uses one global switch.

Edit the matching `lang/<locale>.yml` file under `plugins/Theosis`. Keep keys and placeholders such as `{level}`, `{cost}`, `{rarity}`, and `%s` intact. Preserve lists versus strings and newline structure. Color codes use the existing `&` conventions.

Text families include commands, lore, bosses, tiers, gems, perks, Arcane Library, administrator hub, decomposition, Arcane Chisel/Anvil, and Arcane Lantern. Names in `names.yml` and rarity prefixes in `rarities.yml` are separate presentation layers.

Use `/theosis reload` after text changes. Some strings in administrative/error code paths are still literal text; editing a language file is not a guarantee that every console or debug message changes. Never use lore text alone as proof of numerical behavior when the configured/runtime value differs.
