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
  "datacron": [],
  "selectedPlayerTitle": {},
  "selectedPlayerPortrait": {},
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
**`lastActivityTime`**: The [epoch time](https://www.epochconverter.com/) in seconds that the player last logged into the game.\
**`lifetimeSeasonScore`**: The lifetime GAC score for the player. This is no longer used as the old GAC system no longer exists.\
**`selectedPlayerTitle`**: The player's selected in-game title.\
**`selectedPlayerPortrait`**: The player's selected in-game portrait.\
**`unlockedPlayerTitle`**: A list of all titles the player has unlocked.\
**`unlockedPlayerPortrait`**: A list of all portraits the player has unlocked.\
**`profileStat`**: The complete list of statistics found on the player's STATS screen in-game.\
**`pvpProfile`**: The player's Squad Arena and Fleet Arena ranks along with the team used in them last.\
**`playerRating`**: The player's current Grand Arena Skill Rating, League, and Division.\
**`seasonStatus`**: A list of the last three Grand Arena seasons that contains information about start and end times, points, league, and division.\
**`rosterUnit`**: List of all units the player has unlocked along with detailed information about the progression of those units including equipped mods, skill tiers, equipped gear, gear level, relic level, and rarity.\
**`datacron`**: List of all acquired datacrons the player has collected along with detailed information on them.

<br />

## Expanding player data
The returned player data has several ways it can be expanded to include more details by combining it with game data from the [/data endpoint](/Game-Data). Below will go over several ways to increase the depth of information provided by the /player endpoint.

_IMPORTANT:_ All values in the _**nameKey**_ and _**descKey**_ keys require using the data from the /localization endpoint to convert the value to the in-game displayed value.

### Roster details
The most commonly used unit properties from rosterUnit are: 
- **`skill`**: contains the _"id"_ and _"tier"_ for each skill. A skill must be upgraded at least once in order for it to show up in this list.
- **`equipment`**: contains the _"id"_ and _"slot"_ for all gear equipped at the units current gear level.
- **`equippedStatMod`**: an array containing detailed information on all equipped mods
- **`purchasedAbilityId`**: contains the ability ids for special unit abilities that require special resources to unlock such as ultimate abilities.
- **`id`**: the assigned GUID used to identify that specific unit in that specific players roster.
- **`definitionId`**: the main identifier for the unit.
- **`currentRarity`**: current unit rarity.
- **`currentLevel`**: current unit level.
- **`currentTier`**: indicates the current gear level of the unit.
- **`relic.currentTier `**: indicates the current relic level of the unit.

The roster data can be expanded to include the following details:
- **combatType**: indicates if the unit is a character or a ship
- **isGalacticLegend**: indicates if the unit is a Galactic Legend
- **baseId**: another main identifier for the unit
- **name**: the in-game name of the unit
- **categories []**: includes alignment, professions, roles, and factions
- **crew []**: the id of each crew member
- **skills []**: All skills regardless of tier with details on zeta, omega, and omicron status
- **mods []**: Added details on set, slot, and pips (dots) along with better formatting of the data.

You will need the following collections from the `/data` endpoint:
- `units`
- `category`
- `skill`
- `statMod` | _optional_

First cycle through each unit in the players `rosterUnit` using the _**definitionId**_ to match the _**id**_ in `units`. You can then use the following from `units`:
 - _**combatType**_ for combatType
 - _**baseId**_ for baseId
 - _**nameKey**_ for name
 - _**legend**_ for isGalacticLegend
 - _**crew**_ (_**unitId**_) for crew
 - Use each _**categoryId**_ to match the _**id**_ in `category` and return only the ones that have _**visible**_ set to true. Use this to create categories.
 - Cycle through each _**skillReference**_ adding the _**skillId**_ for skill. For ships you will also need to use add _**skillReference[0].skillId**_ for each unit found in _**crew**_ in order to add the crew skills. If the skillId already exists in the unit's data found in the player roster you can skip it, otherwise add it along with _**tier**_ set to 1. It is best to do this as an array of objects containing the following keys: skillId (or id), name, tier, maxTier, isZeta, isOmicron, hasOmicron, and hasZeta. More details about this are below.

To further expand skills, either during getting them from `units` or after you have all of the id and tier values, you will need to match each _**skillId**_ to the _**id**_ in the `skill` collection. You can then add the following information to the skills object:
 - _**nameKey**_ for name
 - _**tier.length + 1**_ for maxTier
 - _**isZeta**_ for isZeta
 - _**omicronMode**_ for isOmicron
 - _**omicronMode**_ for omicronArea
 - _**hasZeta**_ and _**hasOmicron**_: 
For determining if the unit already has the zeta or omicron you will need to search each _**tier**_ in the `skill` collection for _**isZetaTier**_ or _**isOmicronTier**_ set to TRUE. You will then need to compare that _**tier**_ index + 1 to the _**tier**_ you got from _**rosterUnit**_ and you can set the hasOmicron and hasZeta to true or false depending on the result.

**Omicron Enums**
| Value | ENUM | Note |
| ------ | ------ |  ------ |
| 0 | DEFAULT | |
| 1 | ALLOMICRON | |
| 2 | PVEOMICRON | |
| 3 | PVPOMICRON | |
| 4 |GUILDRAIDOMICRON | |
| 5 | TERRITORYSTRIKEOMICRON | Territory Battles Combat Missions Only |	
| 6 | TERRITORYCOVERTOMICRON | Territory Battles Special Missions Only |
| 7 | TERRITORYBATTLEBOTHOMICRON | Territory Battles |
| 8 | TERRITORYWAROMICRON | Territory Wars |
| 9 | TERRITORYTOURNAMENTOMICRON | Grand Arena |
| 10 | WAROMICRON | Galactic War |
| 11 | CONQUESTOMICRON | Conquest |
| 12 | GALACTICCHALLENGEOMICRON | Galactic Challenges |
| 13 | PVEEVENTOMICRON | |
| 14 | TERRITORYTOURNAMENT3OMICRON | Grand Arena 3v3 Only |
| 15 | TERRITORYTOURNAMENT5OMICRON | Grand Arena 5v5 Only |

For adjusting mods you can either use your own array to check the value in each position for each mod _**definitionId**_ found within _**equippedStatMod**_ or you can match the _**definitionId**_ to the _**id**_ in `statMod`. You can then add set, slot, and pips(rarity or dots) directly to the mod information.
 - `statMod`: Return _**slot**_, _**setId**_, and _**rarity**_
 - Array: The first number in _**definitionId**_ is the set id, the second number is the rarity (pips) and the third number is the slot with the value -1. You will need to add 1 to the slot if you want it to match how statMod returns the value otherwise you can use the following.\
 **set** = {1:"Health", 2:"Offense", 3:"Defense", 4:"Speed", 5:"Critical Chance", 6:"Critical Damage", 7:"Potency", 8:"Tenacity"};\
 **slot** = {1:"Square", 2:"Arrow", 3:"Diamond", 4:"Triangle", 5:"Circle", 6:"Plus/Cross"};


### Grand Arena details
Within `seasonStatus` are the following fields:
- `seasonId`: The identifier for the entire season.
- `eventInstanceId`: The instance id. Includes the season number and Unix Epoch Time the season starts.
- `league`: The current league.
- `wins`: INACTIVE - This field is not populated with information.
- `losses`: INACTIVE - This field is not populated with information.
- `seasonPoints`: Current points earned this season. Re-calculated at the end of each round.
- `division`: Current division. Re-calculated at the end of each round.
- `joinTime`: Unix Epoch Time the player joined the event.
- `endTime`: Unix Epoch Time the entire season ends.
- `remove`: UNCONFIRMED - Possibly the flag used to remove this season from the player profile
- `rank`: Current rank within your league division.

The only field that could use modifying is the `division` and will use the `territoryTournamentDivisionDefinition` collection. Match the _**division**_ value from the player profile to the _**id**_ within `territoryTournamentDivisionDefinition` and return the _**nameKey**_. Alternatively you can manually create an object or named array in the following way.\
**divisions** = { 5: 5, 10: 4, 15: 3, 20: 2, 25: 1 };

If you would like to further  the seasonId can be used with the [territoryTournamentDefinition](/Game-Data#territorytournamentdefinition) and [seasonDefinition](/Game-Data#seasondefinition) collections to further modify or add details if desired.


### Datacron details
Within `datacron` are each datacron the player has in their inventory and contains the following fields:
- `tag`: Contains any key tags to quickly identify things about the datacron.
- `affix`: List of all unlocked tiers including detailed information including added ability and stat details.
- `rerollOption`: UNCCONFIRMED - Possibly the saved reroll options if none were chosen when rerolled.
- `id`: The assigned GUID used to identify that specific datacron.
- `setId`: The id for the datacron set.
- `templateId`: The id of the template used for the datacron.
- `locked`: Indicates if the datacron is locked.
- `rerollIndex`: UNCONCFIRMED - Possibly related to unchosen reroll options.
- `rerollCount`: The number of times the datacron has been rerolled.

