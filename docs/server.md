# 3DCasino · Server guide

[Project home](../README.md) · [简体中文](server.zh-CN.md)

## Compatibility

**3DCasino 1.0.0** uses one JAR on Java 25 across these tested servers.

| Server | Tested Minecraft versions |
| --- | --- |
| Paper | 26.1.1, 26.1.2, 26.2, 26.3 |
| Purpur | 26.1.2, 26.2, 26.3 |
| Spigot / CraftBukkit | 26.1, 26.1.1, 26.1.2, 26.2, 26.3 |
| Folia | 26.1.2, 26.2, 26.3 |

Each combination was tested with all twelve machines, all four placement directions, Dialog input and a server restart. Folia checks also moved the player between machines in separate regions and verified that payments ran on the thread responsible for that player.

## Installation

1. Download the plugin JAR and optional resource pack from the [1.0.0 release](https://github.com/GoldenEggOVO/3DCasino/releases/tag/v1.0.0).
2. Stop the server and back up its plugin data before replacing a JAR.
3. Put one shaded `3DCasino-1.0.0.jar` in `plugins/`; do not install `original-*.jar`.
4. Start the server and run `/3dcasino`. An administrator can place a machine from the game menu or `/3dcasino create <game>`.

## Commands and permissions

| Player command | Purpose |
| --- | --- |
| `/3dcasino [menu]` | Open the game catalog |
| `/3dcasino settings` | Open settings, including the resource-pack switch |
| `/3dcasino create <game> [skin-id]` | Place a machine; administrator only |
| `/3dcasino remove [game]` | Remove your idle machine; administrators can manage nearby machines |
| `/3dcasino reload-models` | Reload custom machine definitions; administrator only |
| `/3dcasino reload` | Reload configuration and translations; administrator only |
| `/3dcasino reload-pack` | Rebuild editable resources; administrator only |

`3dcasino.use` defaults to everyone; `3dcasino.admin` defaults to operators. Commands require a player. Rendering-mode, pack-source and integration changes need a restart. This plugin has no PlaceholderAPI expansion.

## Configuration and data

Settings are in `plugins/3DCasino/config.yml`:

| Key | Default | Purpose |
| --- | --- | --- |
| `language` | `en_US` | Generated language catalog in `languages/`; `zh_CN` is included |
| `menu-enabled` | `true` | Enable Dialog menus |
| `rendering.mode` | `auto` | Enabled CraftEngine selects `mixed`, otherwise `vanilla`; explicit `vanilla`, `mixed`, `resource-pack` also work |
| `rendering.resource-pack.source` | `craftengine` | Unified CraftEngine delivery; alternatives: `local`, `external` |
| `rendering.resource-pack.url` | Empty | URL of the ZIP matching this JAR for external delivery |
| `rendering.resource-pack.local.bind-address` | `0.0.0.0` | Standalone HTTP listener |
| `rendering.resource-pack.local.port` | `8138` | Standalone HTTP port |
| `rendering.resource-pack.local.public-url` | Empty | Optional public base URL; empty uses the player's connection hostname |
| `economy.enabled` | `false` | Enable positive stakes through Vault |
| `economy.stakes.minimum` / `maximum` | `1.0` / `1000.0` | Limits for positive total stakes, including Blackjack doubles |

New personal stakes start at **0**. With an available economy provider, players choose an amount from machine settings. Each accepted round or Plinko ball is charged before play advances. Returns include the stake and round down to currency precision. Disabling economy resets positive personal stakes to zero; players explicitly choose a positive amount after re-enabling it.

Leaving, death, world changes, unloads and restarts forfeit unfinished rounds. Captured cashouts and Plinko outcomes are recorded before animation completes. Known rejected payments retry periodically. Vault has no idempotency key: uncertain transactions are retained for administrator review and are not automatically repeated. Do not edit or discard payment records while the server runs.

| Path under `plugins/3DCasino/` | Contents |
| --- | --- |
| `casino/placements.json` | Machine placements and saved definitions |
| `casino/players/` | Personal machine preferences and settlement summaries |
| `casino/payments.json` | Durable payment journal |
| `casino/machines/` | Optional custom YAML machine definitions |
| `languages/` | Player-facing translations |
| `resource-pack/`, `resource-pack.zip` | Editable pack inputs and generated plugin pack |

Edit generated translations without changing keys or `{placeholders}`, then run `/3dcasino reload`. Missing standard English/Chinese entries use their bundled translations; other locales fall back to English. A successful reload closes open Casino menus for all players. Open a new menu to see the selected language. If a translation fails validation, existing menus and translations stay active.

## Offline switch from integrated Casino data

Validate a full backup locally before using this build on a server. No live deployment or data migration is performed by the plugin.

1. Stop the server cleanly and back up worlds, `plugins/3DGames/`, `plugins/3DCasino/` if present, and custom CraftEngine/resources.
2. Copy the **complete** `plugins/3DGames/casino/` directory to `plugins/3DCasino/casino/`. Do not overwrite an existing Casino dataset without first resolving which copy is authoritative.
3. In copied placement/custom definitions, manually change only Casino-owned `3dgames:` resource references within `definition.models` and `parts` to their matching `3dcasino:` references. Preserve third-party namespaces. Keep payment records, amounts, transaction state, UUIDs, ownership and coordinates unchanged.
4. Update custom Casino CraftEngine registrations, material/model paths and resource-pack URLs to the new namespace. Default registrations come from each JAR. Use separate configurations and resource folders for both plugins.
5. Test restored placements, private preferences, unsettled payments, both commands, resource switching and each plugin’s occupancy on the backup copy before the server switch. Retain the old data and backup; do not run two plugins against one journal or delete the original directory.
