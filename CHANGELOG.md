# Changelog

## Build 27

Changes since build 26.

### Changed

- Player positions refresh faster on the maps.
- The map on the admin tablet no longer has the fog of war.

### Fixed

- The Glyph Transformation buff is now really limited to admins.

## Build 26

Changes since build 25 (2026-12-21).

### Added

- Glyph Transformation patch: only admins can use the buff.
- Colored text in the server news, quest descriptions, notes and lore contents.
- Titles and contents on several lines for lore tablets, and quest descriptions on several lines.
- Lore pictures loaded from a web address, with an adjustable size.
- Admin buttons to give the selected lore tablet to yourself or to all players.
- Lore tablets found in a chest or storage box now appear in the player's list on the admin tablet.

### Changed

- New design for the three tablets, adapted to the screen resolution.
- New map tab: it follows the player, and has filters and a waypoint list. The admin map also has a player list with coordinates.
- Rejoindre and Rapatrier are disabled when the selected player is yourself.
- Quest states use the same colors on the player and admin tablets.
- The mod logo replaces the example lore pictures.

### Fixed

- Server news were not updated on the home page.
- The marker of a player who left stayed on the map.
- Double-click on the map was refused from 16 waypoints.
- Adding a lore proposed an ID already in use, so saving could overwrite an existing lore.
- A lore tablet without an ID created an invalid lore entry.
- Deleting a quest from the admin tablet did not work.
- The player ID was shown twice in the Tablettes tab.

### Removed

- Logging commands (`SetLogEnabled`, `SetLogLevel`, `SavedLogs`).
- Old quest items: quest journal, admin panel, quest scrolls, admin validation scroll and quest coin. Quests are now only on the tablets.

### Before updating

- Copies of the old quest items on an existing server may disappear.
- If a quest gives the quest coin as a reward, choose another reward first.

## 0.0

Initial Draft.

Development of:
- ArkBotzUtilities
- ArkBotzPlayerTracker
