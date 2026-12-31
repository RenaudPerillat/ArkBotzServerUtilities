# ArkBotzServerUtilities

ARK: Survival Ascended mod providing tools for the roleplay, the storyline and the management of the Ark Botz server.

## About this project

This project contains the sources of the ArkBotzServerUtilities mod. They are used with the ASA DevKit. The version used for development is 92.35.286.826107.

The cooked mod is available on [CurseForge](https://www.curseforge.com/ark-survival-ascended/mods/ark-botz-server-utilities).

The in-game interface is in French.

## Contents

| Folder (`Content/`) | Purpose |
|---|---|
| `TabletTool` | The three tablets: items, animations, interface and saved data |
| `Quest` | Quest system: quest list, player progress, rewards |
| `MaxWaypointUpdate` | Changes the maximum number of waypoints |
| `GlyphTransformationPatch` | Limits the Glyph Transformation buff to admins |
| `Utilities` | Shared Blueprint functions (admin commands, ini reader) and save game base classes |

## Tablets

### Player tablet (Tek Pad)

Given to each player at spawn. **CAREFUL: the item can be dropped from the inventory.**

| Tab | Use |
|---|---|
| Accueil | Server news written by the admins |
| Carte | Map centered on the player, with filters for pings, waypoints, dinos, players, deaths and missions |
| Quêtes | Available, active and completed quests |
| Notes | Personal notes |

### Admin tablet (Tek Command Pad)

Reserved for admins.

| Tab | Use |
|---|---|
| Accueil | Edit the server news |
| Carte | See the players, join them (Rejoindre) or bring them (Rapatrier) |
| Quêtes | Create, edit and delete quests, and follow or validate the quests of each player |
| Lore | Create lore tablets, then give the selected one to yourself or to all players |
| Tablettes | See the tablets and notes of each player, give an admin tablet, give or remove admin rights |

Quests can ask players to kill, tame, collect, craft or build. They can be repeatable, need a minimum level and give items as rewards.

### Lore tablet (Tek Archive Pad)

Shows one text of the storyline, in one of six layouts. Each lore has an ID, a title, a content and an optional picture:

- **Picture**: loaded from the web address (http or https) typed in the lore editor, with a size from 25 to 150 %. The mod logo is shown when there is no address.
- **Registry**: a lore tablet found in a chest or storage box is added to the player's list in the Tablettes tab. It stays listed after the player stores it or gives it away.
- **Give to all players**: offline players receive the tablet at their next spawn. Players who already have this lore in their list are skipped.

### Colored text

The server news, quest descriptions, notes and lore contents accept ARK's color markup. The values are red, green, blue and opacity, from 0 to 1:

```
<RichColor Color="1, 0, 0, 1">red text</>
```

The markup counts in the text length. The limit is 4096 characters for news, notes and lore contents, and 80 for lore titles.

## Patches

- **MaxWaypointUpdate**: changes the maximum number of waypoints with an admin command. The value is saved.
- **GlyphTransformationPatch**: disables the Glyph Transformation buff for players who are not admins.

## Admin commands

All commands start with `AdminCheat ScriptCommand ArkBotz`.

```
# Waypoints
AdminCheat ScriptCommand ArkBotz MaxWaypointUpdate SetMaxWaypoint 20

# Tablets
AdminCheat ScriptCommand ArkBotz TabletSpawner GiveMePlayerTablet
AdminCheat ScriptCommand ArkBotz TabletSpawner GiveMeAdminTablet
AdminCheat ScriptCommand ArkBotz TabletSpawner GiveMeLoreTablet <lore-id>
AdminCheat ScriptCommand ArkBotz TabletSpawner GivePlayerTablet <player-id>
AdminCheat ScriptCommand ArkBotz TabletSpawner GiveAdminTablet <player-id>
AdminCheat ScriptCommand ArkBotz TabletSpawner GiveLoreTablet <player-id> <lore-id>
AdminCheat ScriptCommand ArkBotz TabletSpawner GiveAllLoreTablet <lore-id>
AdminCheat ScriptCommand ArkBotz TabletSpawner RemoveAllLoreTablet <lore-id>
AdminCheat ScriptCommand ArkBotz TabletSpawner RemovePlayer <player-id>
AdminCheat ScriptCommand ArkBotz TabletSpawner ClearSavedPlayerTablet

# Player data
AdminCheat ScriptCommand ArkBotz PlayerTabletSaves ClearPlayerNotes <player-id>
AdminCheat ScriptCommand ArkBotz PlayerTabletSaves RemovePlayerData <player-id>
AdminCheat ScriptCommand ArkBotz PlayerTabletSaves ClearAllPlayersData
```

`ClearSavedPlayerTablet`, `RemovePlayerData` and `ClearAllPlayersData` erase saved data.
