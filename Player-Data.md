## Table of Contents
1. [Getting player data](/Player-Data#getting_player_data)
2. [Returned player data](/Player-Data#returned_player_data)
3. [Expanding player data](/Player-Data#expanding_player_data)\
&nbsp;3.a. [Grand Arena details](Player-Data#grand_arena_details)\
&nbsp;3.b. [Roster details](Player-Data#grand_arena_details)


## Getting player data
To retrieve player data from the api you will need to use the `/player` endpoint. The request body will look like this:
```json
{
  "payload":{
        "allyCode": 596966614
  },
  "enums": false
}
```

## Returned player data
The returned data will look similar to this:
<pre>
{
  "rosterUnit": [],
  "playerRating": [],
  "profileStat": [],
  "pvpProfile": [],
  "unlockedPlayerTitle": [],
  "unlockedPlayerPortrait": [],
  "seasonStatus": [],
  "selectedPlayerTitle": [],
  "selectedPlayerPortrait": [],
  "name": "Kidori",
  "level": 85,
  "allyCode": "596966614",
  "PlayerId": "xW1z7pRBS4q-aTs1uQjGys",
  "guildId": "PdxGl_0-Tjec_h_qE5o9jA",
  "guildName": "Galactic Kn??ghts",
  "guildLogoBackground": "",
  "guildBannerColor": "bright_blue_dark_blue",
  "guildBannerLogo": "guild_icon_jedi",
  "guildTypeId": "NORMAL",
  "localTimeZoneOffsetMinutes": -240,
  "lastActivityTime": "1651947547000",
  "lifetimeSeasonScore": "246798",
}
</pre>

**`name`**: The player's in-game name.\
**`level`**: The player's level.\
**`allyCode`**: The player's ally code.\
**`playerId`**: The player's assigned GUID.\
**`guildId`**: The guild's assigned GUID.\
**`guildName`**: The guild's name.\
**`guildLogoBackground`**: The background used for the guild's logo icon.\
**`guildBannerColor`**: The color scheme used for the guild's logo icon.\
**`guildBannerLogo`**: The icon used to the guild's logo.\
**`guildType`**: The guild's type. Indicates if the guild is a normal guild or a special type of guild such as a starter guild.\
**`localTimeZoneOffsetMinutes`**: Indicates the offset from UTC that the player's time is set to.\
**`lastActivityTime`**: The epoch time in seconds that the player last logged into the game.\
**`lifetimeSeasonScore`**: The lifetime GAC score for the player. This is no longer used as the old GAC system no longer exists.\
**`selectedPlayerTitle`**: The player's selected in-game title.\
**`selectedPlayerPortrait`**: The player's selected in-game portrait.\
**`unlockedPlayerTitle`**: A list of all titles the player has unlocked.\
**`unlockedPlayerPortrait`**: A list of all portraits the player has unlocked.\
**`profileStat`**: The complete list of statistics found on the player's STATS screen in-game.\
**`pvpProfile`**: The player's Squad Arena and Fleet Arena ranks along with the team used in them last.\
**`playerRating`**: The player's current Grand Arena Skill Rating, League, and Division.\
**`seasonStatus`**: A list of the last three Grand Arena seasons that contains information about start and end times, points, league, and division.\
**`rosterUnit`**: List of all units the player has unlocked along with detailed information about the progression of those units including equipped mods, skill tiers, equipped gear, gear level, relic level, and rarity.

<br />

## Expanding player data
The returned player data has several ways it can be expanded to include more details by combining it with game data from the [/data endpoint](/Game-Data). Below will go over several ways to increase the depth of information provided by the /player endpoint. 

### Grand Arena details

### Roster details
The most commonly used unit properties from rosterUnit are: 
- **`skill`**: contains the _"id"_ and _"tier"_ for each skill. A skill must be upgraded at least once in order for it to show up in this list.
- **`equipment`**: contains the _"id"_ and _"slot"_ for all gear equipped at the units current gear level.
- **`equippedStatMod`**: an array containing detailed information on all equipped mods
- **`purchasedAbilityId`**: contains the ability ids for special unit abilities that require special resources to unlock such as ultimate abilities.
- **`id`**: the GUID that identifies that unit for that player.
- **`definitionId`**: the main identifier for the unit.
- **`currentRarity`**: current unit rarity.
- **`currentLevel`**: current unit level.
- **`currentTier`**: indicates the current gear level of the unit.
- **`relic.currentTier `**: indicates the current relic level of the unit.
- **`id`***: the assigned GUID used to identify that specific unit in that specific players roster.

The roster data can be expanded to include the following details:
- **combatType**: indicates if the unit is a character or a ship
- **isGalacticLegend**: indicates if the unit is a Galactic Legend
- **baseId**: another main identifier for the unit
- **name**: the in-game name of the unit
- **categories**: includes alignment, professions, roles, and factions
- **crew**: the id of each crew member
- **skills**: All skills regardless of tier with details on zeta, omega, and omicron status
- **mods**: Added details on set, slot, and pips (dots) along with better formatting of the data.