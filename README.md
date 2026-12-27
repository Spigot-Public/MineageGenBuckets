# MineageGenBuckets

Build walls, floors and columns in your faction's territory with reusable block generators.

[Download MineageGenBuckets.jar](https://github.com/Spigot-Public/MineageGenBuckets/releases/latest/download/MineageGenBuckets.jar) · [Release notes](https://github.com/Spigot-Public/MineageGenBuckets/releases/latest)

Current `MineageGenBuckets.jar` SHA-256 — `e90191a33f366a9919b4904afd802ec6cf2ee41227381eba497a20a651de2988`

## Supports

* MineageGenBuckets 1.0.0 targets Java 8 and Spigot 1.8.8. Tested on PaperSpigot and WineSpigot 1.8.8.
* Install one supported provider. MineageGenBuckets recognizes `Factions`, `FactionsUUID` and `SaberFactions` and checks the active plugin's API. MassiveCore-based builds also require MassiveCore. The custom Factions 1.0.0 integration supports the dedicated `genbuckets` permission, raid restrictions and defense tracking.
* Personal billing uses [Vault](https://github.com/Spigot-Public/Vault/releases/tag/v1.7.4) and an economy provider such as EssentialsX. Faction billing requires a supported faction bank.
* Optional integrations include WorldGuard, WorldBorder, WildTools, WildBuster, WorldEdit, FastAsyncWorldEdit and CoreProtect.

## Features

* Open `/gen` and click an icon to get a free generator. Right-click a block face to start a line. Keep the item for the next placement. Dropping a generator deletes the dropped item.
* If a bucket use is denied, the plugin refreshes the affected blocks and held item for that player. This clears ghost lava and water, including when aiming through tall grass. A brief flash is possible while the client waits for a response.
* Choose automatic, vertical or horizontal generation for each item. Lines skip matching blocks, fill gaps and stop at other solid blocks. A sponge beside the line has no effect.
* [Check for enemies before starting a line](#enemy-radius-and-player-protection). A generator keeps building if an enemy approaches after it starts.
* [Protect the player who placed the generator](#enemy-radius-and-player-protection) from suffocation and losing their last immediate exit.
* Control [water and lava replacement](#water-and-lava) separately for all generators, including source blocks and flowing liquid.
* Break the cyan wool marker to cancel a line. The marker becomes the selected material and completed blocks stay in place. Descending sand and gravel use a temporary support while the column forms.
* Limit generation to the player's own faction claims. The plugin rechecks permissions, borders and region protections as the line advances. It stops before unloaded chunks and never resumes an interrupted line.
* When WorldGuard denies a generator start, players see the same message as a denied interaction. The plugin respects WorldGuard's prefix, language settings, region-specific messages and 500 ms cooldown. WorldGuard takes priority when Factions also denies the same attempt.
* For players without a bypass, an explicit WorldGuard `interact deny` on the clicked block or the first position prevents the generator from starting. The player keeps the bucket and pays nothing. WorldGuard checks placement along the entire line. Replacing a liquid also requires permission to break blocks at that position.
* Customize the centered shop title, menu layout, icon glow, filler panes, lore, item types, generated materials and messages in one file.

## Installation

1. Stop the server. Install one compatible Factions provider and its dependencies. MassiveCore Factions requires MassiveCore. Check that `/gen` and `/genbucket` are available.
2. For the default billing settings, install Vault and an economy provider. Place **MineageGenBuckets.jar** from [Releases](https://github.com/Spigot-Public/MineageGenBuckets/releases/latest) in `plugins/` and start the server.
3. Grant `mineage.genbuckets` to players who should use the shop. Set their faction permissions separately. Players can then open `/gen` and use a generator in their own faction's land.

The first successful startup creates `plugins/MineageGenBuckets/config.yml`. Edit the file and run `/mineagegenbuckets reload`. A successful reload closes the plugin's shops and ends active lines. If validation fails, the previous settings and open shops stay active. Check the console for the invalid setting.

If no supported Factions plugin is installed, the server reports a missing dependency before MineageGenBuckets registers commands or creates a config. If the active provider stops or two providers conflict, MineageGenBuckets stops generation and releases its commands. Correct the dependency and restart the server.

## Generator messages

* `messages.Generation-Interrupted` tells the owner when a running line stops automatically. This includes reaching the distance limit, the top or bottom of the world, hitting an obstruction, or losing build access. Each line sends one stop notice.
* `messages.Generation-Cancelled` appears only when you break your own active source marker. Breaking a block farther down the line leaves the generator running.
* Blocked and unsafe starts use the active Factions provider's denial message. On custom Factions, edit `gameplay.permissions.genbuckets-denied` in `plugins/Factions/lang.yml`. You can remove the old `messages.Cant-Place-Here` entry from your GenBuckets config. It is ignored.
* In another faction's land, operators and regular players receive the same Factions territory message, including the relationship color. Specific claim, raid and WorldGuard messages still take priority.

The console shows the plugin version, active integrations and generator count at startup. A successful reload reports the generator count. Configuration and payment errors still appear in the console.

## Commands

Both `/genbucket` and `/gen` are aliases for `/mineagegenbuckets` and support all three forms.

| **Command** | **Description** |
| --- | --- |
| `/mineagegenbuckets` | Open the generator shop in-game. |
| `/mineagegenbuckets give <player> <type>` | Give one generator to an online player using its numbered ID. For example, `/gen give Alex 3` gives Alex a sand generator. |
| `/mineagegenbuckets reload` | Validate and reload the configuration. |

The console can give generators and reload the plugin.

## Permissions

| **Permission** | **Description** | **Default** |
| --- | --- | --- |
| `mineage.genbuckets` | Open the shop and select a generator. | Operator |
| `mineage.admin` | Give generators and reload the configuration. | Operator |

Server operators automatically bypass WorldGuard region checks for generators. The plugin checks operator status at each step, so `/deop` restores normal region checks during an active line. Placement costs, faction territory rules and world borders still apply.

On the custom Factions build, use `/f perm` or `/f pperm` to grant `genbuckets` to a faction rank or individual member. The owning leader and operators receive it by default. Ordinary build access alone does not grant generator use. Territory and raid restrictions still apply. Spending from a faction bank also requires withdrawal access.

## Default generators

| **ID** | **Material** | **Price** | **Shop slot** |
| --- | --- | ---: | ---: |
| 1 | Cobblestone | 50 | 10 |
| 2 | Obsidian | 500 | 13 |
| 3 | Sand | 400 | 11 |
| 4 | Dirt | 50 | 15 |
| 5 | Netherrack | 50 | 16 |

The default shop has 27 slots numbered from zero. Each numbered entry under `GenBuckets` has an `Item` for the shop and the player's hand, and a `Material` for the block it generates. Set `Lore: []` to hide lore. Use `&` color codes in names, lore and messages.

| **Direction** | **Placement** |
| --- | --- |
| `Automatic` | Click any of the six faces to build outward from it. |
| `Vertical` | Click the top to build up or the bottom to build down. |
| `Horizontal` | Click a side to build north, east, south or west. |

## Enemy radius and player protection

```yaml
Nearby-Enemy:
  Enabled: true
  Radius: 30

Protection:
  Anti-Suffocation: true
  Anti-Entrapment: true
  Ticks: 40
```

### Starting a generator

The enemy check is **on by default**. A visible, living enemy within 30 blocks of the center of the proposed source, including exactly 30 blocks away, prevents placement. Spectators are ignored. The player sees `Enemy-Nearby`, keeps the bucket and pays nothing. To disable the check, set `Nearby-Enemy.Enabled` to `false` or `Radius` to `0`.

When the check is enabled, an enemy approaching after a line starts cannot stop it. The line continues while a second placement within range is denied. Faction permissions, raid restrictions, region protections and borders still apply as the line advances.

### Protecting the placer

* `Anti-Suffocation` checks whether a block would overlap the placer's body. This includes their head, feet and partial overlap at the edge of a block.
* `Anti-Entrapment` checks the placer's four immediate exits, including room to walk, step down one block or jump up one block. It cannot guarantee a path out of a larger enclosure.
* **Only the player who started that line is protected.** Other players can be trapped or suffocate. Their presence in the path does not pause generation.

An unsafe first placement shows the Factions denial and costs nothing. If an active line would endanger the placer, it waits quietly at that position. It resumes when the placer moves clear or another exit opens, even with an enemy nearby. Waiting costs nothing. If the wait expires, completed blocks stay in place and the owner receives one `Generation-Interrupted` message.

`Protection.Ticks` controls the wait at each blocked position. The default is 40 ticks, about two seconds at 20 TPS. Set it to `0` to stop immediately. `Per-Block.Ticks` still controls the normal generation speed.

The checks cover source markers, temporary supports and falling sand or gravel. If the placer moves into an unsafe landing spot after launch, the paid block drops as an item when entity drops are enabled. This last check relies on falling-block events. On WineSpigot, keep `falling-block.call-entity-change-block-event` enabled.

**Existing servers** keep their current config. Missing `Protection` settings use the defaults above. Add the section to [config.yml](config.yml) to customize it, then run `/gen reload`.

## Water and lava

The [default config.yml](config.yml) enables both options for all generators and directions.

```yaml
Replace-Liquid:
  Water: true
  Lava: true
```

* `Replace-Liquid.Water` controls water sources and flowing water.
* `Replace-Liquid.Lava` controls lava sources and flowing lava.

Set a liquid to `true` to replace it with the generator's material and continue the line. Each replacement counts toward the distance limit and follows the normal billing rules. Set it to `false` to prevent starting in that liquid and stop active lines before they replace it. The blocked position costs nothing.

For example, use `Water: true` and `Lava: false` to fill gaps in flooded walls while leaving lava in place. These switches control direct placements. Normal liquid flow and falling block physics still apply.

**Existing servers** keep their current config. Each missing switch defaults to `false`. After installing the updated JAR and restarting, add the section above at the top level of `plugins/MineageGenBuckets/config.yml` and run `/gen reload`. Later changes only need `/gen reload`.

## Global generation settings

The following settings control distance and timing for every generator.

```yaml
Block-Distance:
  Amount: 64

Per-Block:
  Ticks: 5
```

* `Block-Distance.Amount` limits each line to 64 positions by default, including upward and downward lines. Use a whole number from 1 to 4096. The source counts as the first position. Matching blocks count toward distance and cost nothing. Terrain, protection rules and world height can end a line sooner. Sand and gravel can still fall after placement.
* `Per-Block.Ticks` sets the minimum delay between steps for every bucket. Use a whole number from 1 to 72000. At 20 TPS, five ticks is a quarter of a second. `Economy.Per-Block` controls billing separately.
* `Nearby-Enemy`, `Source-Block` and `Blacklisted-Worlds` now sit at the top level alongside `BucketsInventory`. The plugin still accepts each section in its old location if its top-level entry is absent.

The timing and distance sections above take priority over their corresponding legacy settings. Without them, older files keep their original delays, horizontal distances and full-height vertical behavior.

## Economy

```yaml
Economy:
  Per-Block: true
  Provider: balance
```

* `balance` charges the player's personal balance through Vault. `factions` charges the faction bank. If the chosen account is unavailable, paid generation stops without switching accounts.
* By default, `Economy.Per-Block: true` charges the listed price per generated block. Cobblestone costs $50 per block. Four new blocks cost $200 and 64 new blocks cost $3,200.
* Set `Economy.Per-Block: false` to charge once per successful line. One cobblestone line costs $50 and two separate lines cost $100. Holding right-click on the marker or advancing end of the same line in the same direction costs nothing extra.
* Getting a generator from the shop is free in either mode.
* Successful payments are silent. The source payment covers its final block. Temporary supports and skipped blocks add no fees. When a confirmed payment needs reversing, the plugin attempts one refund to the original account.

## Placeholders

| Placeholder | Where to use it | Description |
| --- | --- | --- |
| `%type%` | Name and lore | Direction label. |
| `%price%` | Name and lore | Price per block or per use. |
| `%material%` | Name and lore | Minecraft material name. |
| `%id%` | Name, lore and give messages | Numbered generator ID. |
| `%distance%` | Name and lore | Configured distance in positions. |
| `%delay%` | Name and lore | Ticks between generation steps. |
| `%usage%` | `messages.IncorrectUsage` | Correct command syntax. |
| `%player%` | `messages.PlayerNotFound`, `messages.Give-Success` | Requested or receiving player. |
| `%bucket%` | `messages.Give-Success` | Generator display name. |
| `%radius%` | `messages.Enemy-Nearby` | Enemy detection radius for new placements, in blocks. |
| `%amount%` | `messages.Refunded`, `messages.Refund-Failed` | Refund amount. |

These placeholders work inside `config.yml` without PlaceholderAPI. The configured prefix appears with one space before `Enemy-Nearby` and `Reload-Success` only.

## Compatibility notes

* CoreProtect records the liquid removed and the permanent block placed. Allow CoreProtect to finish saving after large builds before shutting down. An immediate stop can leave rollback history incomplete.
* Pause generation in affected areas before fast-mode edits, direct FAWE API undo or redo, regeneration or region-file changes. These operations can bypass edit notifications.
* SaberFactions compatibility was checked against its API. Live testing covered the custom Factions build, stock MassiveCore Factions and FactionsUUID. The vanilla world border was tested. The separate WorldBorder plugin still needs live verification.
