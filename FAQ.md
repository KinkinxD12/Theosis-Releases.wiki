# FAQ

## I don’t see towers
Check:
- `structures` module is enabled
- world is not in `disabled_worlds`
- biome rules aren’t too strict
- worldgen is allowed for new/old chunks

## Some perks feel weird on Spigot
Spigot is supported, but **Paper is recommended** for best runtime behavior.

## I want to nerf/buff progression
Tune:
- `rarities.yml` weights and perk/socket ranges
- `perks.yml` weights + caps
- `gems.yml` tiers + caps
- `bosses.yml` scaling + rarity caps
- `structures.yml` spawn chance + distance

## I want more languages
Duplicate `lang/en_us.yml` and translate keys. Keep a fallback locale to avoid missing text.