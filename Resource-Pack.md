# Resource pack

The optional **Theosis Gems** pack gives gems and Arcane Dust custom textures and supplies socketed-gem icons. It is visual content; Theosis gameplay does not require client mods or an accepted pack.

## Java installation

| Client/server family | Pack |
| --- | --- |
| Minecraft 1.21.0–1.21.11 | `Theosis-Gems-1.21.X.zip` (published 1.2 name: `Theosis-Gems-1.2-Minecraft-1.21.X.zip`) |
| Minecraft 26.x | `Theosis-Gems-26.X.zip` (published 1.2 name: `Theosis-Gems-1.2-Minecraft-26.X.zip`) |

Use the matching family, not both Java archives at once. The 1.21.X pack contains overlays for older numeric model overrides and modern item definitions. For mixed-client protocol setups, verify the pack on the clients you actually allow: automatic selection uses the **server version**.

The audited JAR points to these published pack assets: [1.21.X](https://cdn.modrinth.com/data/WMJClEdn/versions/gbHaocpG/Theosis-Gems-1.2-Minecraft-1.21.X.zip) and [26.X](https://cdn.modrinth.com/data/WMJClEdn/versions/j9qgAMWY/Theosis-Gems-1.2-Minecraft-26.X.zip).

`plugins/Theosis/resourcepack.yml` ships with:

```yaml
resource_pack:
  auto_send: false
  required: false
  notify_admins: true
```

Set `auto_send: true` to offer the built-in matching pack on player join. `required: false` leaves acceptance optional. `notify_admins` controls setup notifications/logging. Reload settings, then reconnect to exercise the join delivery. There is no separate pack command in the current command handler, and no custom URL/SHA field in the bundled YAML; automatic delivery uses URLs and hashes built into the JAR.

## Appearance without the pack

Keep `gems.cosmetics.custom_models.enabled: true` and `gems.cosmetics.custom_models.prefer_namespaced_item_models: false` for the standard optional-pack path. Gems use pottery sherds without the pack; Crude/Refined/Pure Dust use gunpowder/sugar/glowstone dust. The pack supplies their custom appearances.

`config.yml: resource_pack.prefer_namespaced_item_models` is a separate global preference. Gems additionally require their gem-specific preference to select namespaced models. Enabling that gem preference can show a missing texture to clients that lack the matching model pack.

Socket icons use the dedicated `theosis:gems` font through `gems.cosmetics.tooltip_icons.font`. Keep that ID aligned with the pack. The official pack does not replace the default Minecraft font.

## Combining packs

Another pack can replace the same pottery-sherd item/model definitions or claim the same CustomModelData selector. Merge the selectors or set the intended pack priority. Also check `server.properties` or another pack-delivery plugin before enabling automatic delivery. Namespaces alone do not resolve two packs overriding the same vanilla file.

## Bedrock through Geyser

Bedrock needs its own pack and mappings; the Java ZIP is not automatically converted.

1. Enable `enable-custom-content: true` in the Geyser instance's configuration.
2. Put `Theosis-Gems-Bedrock.mcpack` in that instance's `packs` directory.
3. Put **one** mapping in `custom_mappings`: `theosis-gems-modern.json` for a Java 1.21.4+ backend (including 26.x), or `theosis-gems-legacy.json` for 1.21.0–1.21.3.
4. Remove superseded Theosis mappings and restart Geyser/the server.

For Geyser-Spigot, these directories normally sit under `plugins/Geyser-Spigot`; proxies/standalone instances use their own directory. Modern mappings select `minecraft:item_model`, while legacy mappings select numeric CustomModelData. Check the selected backend/mapping and actual item components if textures do not appear; a Java fallback pack and a Bedrock mapping are different delivery paths.

The source distribution's generator outputs the deployable files to `resourcepacks/dist`. Optional Geyser/Floodgate detection also provides supported movement/visual fallbacks and a boss radar; those gameplay settings are in `perks.yml` and `bosses.yml`.
