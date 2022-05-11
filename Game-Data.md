To retrieve game data from the api you will need to use the `/data` endpoint. If you do not have the latest game data version id you will need to first send a request to `/metadata` and grab the value from  `"latestGamedataVersion"` and use it for the `"version"` parameter. The request body will look like this:
```json
{
 "payload": {
    "version": "0.28.6:benKkOetTsaMZVWKY4E-LA",
    "includePveUnits": true,
    "requestSegment": 0
 },
 "enums": false
}
```
**`includePveUnits`**\
Specifies whether you want the game data to include NPC unit information. Currently this option only affects the NPC information found within the units object and will reduce the file size of it by 30+ MB.

**`requestSegment`**\
Used to indicate if you want all of the data at once or to request it in pieces. When requesting it in pieces each segment will still return all available objects, but only specific ones will have the data in them. You can find a list of the specific objects that get returned with data in them below for each value.
>`0` = All data, 200+ MB\
>`1` = Partial data A, about 50 MB\
>`2` = Partial data B, about 50 MB\
>`3` = Partial data C, 80+ MB, 50+ MB with includePveUnits: false\
>`4` = Partial data D, 25+ MB

**`requestSegment: 1`**\
This will return data for the following objects:
- battleEnvironments
- xpTable
- material
- category
- helpEntry
- skill
- eventSampling
- equipment
- targetingSet
- effect
- requirement
- powerUpBundle
- table
- unlckAnnouncementDefinition
- battleTargetingRule
- environmentCollection
- playerTitle
- persistentVfx
- playerPortrait
- effectIconPriority
- guildBanner
- socialStatus
- timeZoneChangeConfig

**`requestSegment: 2`**\
This will return data for the following objects:
- recipe
- statProgression
- challenge
- warDefinition
- ability
- raidConfig
- guildRaid
- statModSet
- statMod
- guildExchangeItem
- territoryBattleDefinition
- territoryWarDefinition
- challengeStyle
- starterGuild
- modRecommendation
- territoryTournamentDefinition
- seasonDefinition
- mysteryBox
- mysteryStatMod
- cooldown
- dailyActionCap
- energyReward
- seasonLeagueDefinition
- seasonDivisionDefinition
- seasonRewwardTable
- scavengerConversionSet
- unitGuideDefintion
- galacticBundle
- linkedStoreItem
- territoryTournamentLeagueDefinition
- territoryTournamentDivisionDefinition
- savedSquadConfig

**`requestSegment: 3`**\
This will return data for the following objects:
- units
- relicTierDefinition

**`requestSegment: 4`**\
This will return data for the following objects:
- campaign
- conquestDefinition
- conquestMission
- artifactDefinition
- consumeableDefinition
- consumeableType
- artifactTierDefinition
- consumeableTierDefinition
- recommendedSquad
- unitGuideLayout
- dailyLoginRewardDefinition
- calendarCategoryDefinition
- territoryTournamentDailyRewardTable
