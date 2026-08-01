# Minecraft plugins

Six Minecraft plugins for Paper 1.21, built and shipped. Around 45,000 lines of Java across custom items, player economies and progression systems.

All six are public and compile from source. Each section below covers what the plugin does and which part of it was actually difficult, since that tends to be the useful part when you are deciding whether someone can build your thing.

Built by [PileUp Digital](https://pileupdigital.com).

## The plugins

| Plugin | What it does | Lines | Build |
|---|---|---:|---|
| [LegendaryWeapons](https://github.com/PileUpDigital/LegendaryWeapons) | Artifact weapons that spawn on pedestals in world structures | 12,719 | Maven |
| [TemporalGear](https://github.com/PileUpDigital/TemporalGear) | Items that expire on a real world clock | 8,921 | Gradle |
| [TagsPlugin](https://github.com/PileUpDigital/TagsPlugin) | Animated cosmetic chat tags with three storage backends | 8,806 | Gradle |
| [WeeklyChallenges](https://github.com/PileUpDigital/WeeklyChallenges) | Weekly resetting challenges with leaderboards | 7,906 | Maven |
| [PlayerMarket](https://github.com/PileUpDigital/PlayerMarket) | Player run marketplace with buy orders | 5,521 | Maven |
| [MinesPlugin](https://github.com/PileUpDigital/MinesPlugin) | Minesweeper wagering game | 1,529 | Maven |

## PlayerMarket

A marketplace where players list their own items and post buy orders for things they want. Listings are grouped into categories so a market with hundreds of items stays usable, and a buy order fills automatically when someone supplies the item.

The difficult part is that this moves money. A purchase runs inside a database transaction that rolls back on every failure branch, including insufficient stock and a failed withdrawal. The buy path holds a lock and re-reads the listing inside it, so two players clicking the same listing at the same time cannot both succeed. Items are handed to the buyer only after the transaction commits, and inventory overflow drops to the ground rather than vanishing. Where a trade can only partly fill, the buyer is refunded and the seller gets their items back.

5,521 lines, 47 classes. Vault for currency, SQLite for storage.

## LegendaryWeapons

Artifact weapons and armour that spawn on quartz pedestals inside vanilla structures like Ancient Cities and Trial Chambers. Claiming one costs materials plus a currency payment.

Only one player on the server can hold a given legendary at a time. When that player dies the item returns to its pedestal for someone else to claim, with a separate respawn delay for deaths to the environment. Keeping that guarantee true is most of the work: the items are tagged through the PersistentDataContainer, blocked from dropping, chest storage and item frames, and a 526 line scanner runs to catch duplicates. Each item tracks its own kill count and hold time in its lore while a player carries it.

12,719 lines, 59 classes, 30 ability implementations. Vault required, WorldGuard optional.

## TagsPlugin

Cosmetic chat tags with animated frames and colour variants. Players pick one from a GUI, and tags can be unlocked permanently or withdrawn back into voucher items so they can be traded.

Storage runs behind one interface with three interchangeable implementations: SQLite, MySQL and flat YAML. A server owner picks one in the config and nothing else changes. That matters for small servers that do not want to run a database and networks that need shared state across several servers.

8,806 lines, 36 classes.

## TemporalGear

Crate items that carry a real world expiry date. When the clock runs out the item stops working, so rewards stay time limited instead of piling up forever. Players can recycle items they no longer want into shards and spend those in a separate shop.

8,921 lines, 71 classes. Optional integrations with AxVaults, AzAuctionHouse and DecentHolograms.

## WeeklyChallenges

Challenges that reset weekly, with per challenge leaderboards and rewards granted on completion instead of needing a claim step. Players track the ones they care about.

Progress persists to SQLite by default or MySQL for networks running more than one server, chosen in the config.

7,906 lines, 44 classes.

## MinesPlugin

A minesweeper style wagering game played through a chest GUI. Players set a bet and a bomb count, then reveal tiles and cash out before hitting a mine.

It handles wagers, so the board is generated with a Fisher-Yates shuffle backed by SecureRandom rather than java.util.Random, and payouts come from a fixed table instead of being computed per game.

1,529 lines, 12 classes. Vault for currency, optional stats through SQLite or MySQL.

## Patterns across the six

All six run on Paper 1.21 and Java 21, and use Vault where money is involved. Four of them persist to SQLite by default with MySQL available for networks. Configuration is YAML, with in game GUI editors where a config file would be painful to write by hand, such as the prize tables in MinesPlugin and the tag catalogue in TagsPlugin.

Every repo builds from source with `mvn clean package` or `./gradlew build`.

## Custom work

These were built for a live server rather than as demos. If you want something similar built, get in touch through [pileupdigital.com](https://pileupdigital.com).

## License

All six are MIT licensed.
