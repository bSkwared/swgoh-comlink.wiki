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
>`1` = Partial data, about 50 MB\
>`2` = Partial data, about 50 MB\
>`3` = Partial data, 80+ MB, 50+ MB with includePveUnits: false\
>`4` = Partial data, 25+ MB

<details>
<summary><b><code>requestSegment: 1</code></b><br />
This request is about 50 MB and will return data for the following objects:</summary>
<ul>
<li>battleEnvironments</li>
<li>battleTargetingRule</li>
<li>category</li>
<li>effect</li>
<li>effectIconPriority</li>
<li>environmentCollection</li>
<li>equipment</li>
<li>eventSampling</li>
<li>guildBanner</li>
<li>helpEntry</li>
<li>material</li>
<li>persistentVfx</li>
<li>playerPortrait</li>
<li>playerTitle</li>
<li>powerUpBundle</li>
<li>requirement</li>
<li>skill</li>
<li>socialStatus</li>
<li>table</li>
<li>targetingSet</li>
<li>timeZoneChangeConfig</li>
<li>unlockAnnouncementDefinition</li>
<li>xpTable</li>
</ul>
</details>

**`requestSegment: 2`**\
This will return data for the following objects:
- ability
- challenge
- challengeStyle
- cooldown
- dailyActionCap
- energyReward
- galacticBundle
- guildExchangeItem
- guildRaid
- linkedStoreItem
- modRecommendation
- mysteryBox
- mysteryStatMod
- raidConfig
- recipe
- savedSquadConfig
- scavengerConversionSet
- seasonDefinition
- seasonDivisionDefinition
- seasonRewardTable
- seasonLeagueDefinition
- starterGuild
- statMod
- statModSet
- statProgression
- territoryBattleDefinition
- territoryTournamentDefinition
- territoryTournamentDivisionDefinition
- territoryTournamentLeagueDefinition
- territoryWarDefinition
- unitGuideDefintion
- warDefinition

**`requestSegment: 3`**\
This will return data for the following objects:
- relicTierDefinition
- units

**`requestSegment: 4`**\
This will return data for the following objects:
- artifactDefinition
- artifactTierDefinition
- calendarCategoryDefinition
- campaign
- conquestDefinition
- conquestMission
- consumeableDefinition
- consumeableType
- consumeableTierDefinition
- dailyLoginRewardDefinition
- recommendedSquad
- territoryTournamentDailyRewardTable
- unitGuideLayout
