# Installation

1. Download the Theosis JAR from the project's [releases](https://github.com/KinkinxD12/Theosis-Releases/releases).
2. Stop the server and put the JAR in its `plugins` directory.
3. Start the server normally. Theosis creates its configuration/data directory at `plugins/Theosis`.
4. Review [[Configuration]], especially enabled modules, world names, and structure generation in existing chunks.
5. Configure the optional [[Resource-Pack]] if you want custom gem and dust textures.

The audited project builds Java 21 bytecode. Use the Java runtime required by your server version, which can be newer than Java 21. Server support targets Spigot, Paper, and Folia; available materials and client visuals depend on the Minecraft version. The build contains compatibility compilation targets for Spigot 1.21.11, Folia 1.21.11, and Paper 26.2. Compilation targets are not a claim of live testing on every server version.

## Dependencies and optional integrations

**No additional plugin is required.** The plugin descriptor has no mandatory `depend` entries. Libraries needed by the plugin are packaged in its distribution.

| Optional integration | Purpose |
| --- | --- |
| Geyser-Spigot / floodgate | Bedrock player detection and gameplay/visual fallbacks. Geyser itself is needed only if you want Bedrock connections. |
| LootrPlugin | Integration with per-player loot inventories, including marked Theosis structure containers. |
| Terralith biome mappings | Editable equivalences for external biome IDs in `structures.yml`; Terralith is not required. |
| Theosis resource pack | Custom gem/dust appearances and socket icons. Core gameplay works without it. |

## Updating and reloading

Back up the plugin data directory and worlds before replacing a JAR. Stop the server, replace the JAR, and start normally. Existing configuration values can be retained by the configuration updater; a wiki default does not overwrite your chosen settings.

`/theosis reload` reloads configuration and languages and restarts Theosis modules. This is broader than a text-only refresh: finish workstation operations before reloading. Use a **full server restart** for recipe changes or first enabling recipe-bearing modules. Recipe registry changes are deliberately restricted during hot reloads, including for Folia safety.

Geyser custom mappings also need a restart of the Geyser instance. Do not use Minecraft's generic `/reload` as the installation procedure.
