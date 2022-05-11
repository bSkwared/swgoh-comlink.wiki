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
This request will return data for the following objects:</summary>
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

<details>
<summary><b><code>requestSegment: 2</code></b><br />
This request will return data for the following objects:</summary>
<ul>
<li>ability</li>
<li>challenge</li>
<li>challengeStyle</li>
<li>cooldown</li>
<li>dailyActionCap</li>
<li>energyReward</li>
<li>galacticBundle</li>
<li>guildExchangeItem</li>
<li>guildRaid</li>
<li>linkedStoreItem</li>
<li>modRecommendation</li>
<li>mysteryBox</li>
<li>mysteryStatMod</li>
<li>raidConfig</li>
<li>recipe</li>
<li>savedSquadConfig</li>
<li>scavengerConversionSet</li>
<li>seasonDefinition</li>
<li>seasonDivisionDefinition</li>
<li>seasonRewardTable</li>
<li>seasonLeagueDefinition</li>
<li>starterGuild</li>
<li>statMod</li>
<li>statModSet</li>
<li>statProgression</li>
<li>territoryBattleDefinition</li>
<li>territoryTournamentDefinition</li>
<li>territoryTournamentDivisionDefinition</li>
<li>territoryTournamentLeagueDefinition</li>
<li>territoryWarDefinition</li>
<li>unitGuideDefintion</li>
<li>warDefinition</li>
</ul>
</details>

<details>
<summary><b><code>requestSegment: 3</code></b><br />
This request will return data for the following objects:</summary>
<ul>
<li>relicTierDefinition</li>
<li>units</li>
</ul>
</details>

<details>
<summary><b><code>requestSegment: 4</code></b><br />
This request will return data for the following objects:</summary>
<ul>
<li>artifactDefinition</li>
<li>artifactTierDefinition</li>
<li>calendarCategoryDefinition</li>
<li>campaign</li>
<li>conquestDefinition</li>
<li>conquestMission</li>
<li>consumeableDefinition</li>
<li>consumeableType</li>
<li>consumeableTierDefinition</li>
<li>dailyLoginRewardDefinition</li>
<li>recommendedSquad</li>
<li>territoryTournamentDailyRewardTable</li>
<li>unitGuideLayout</li>
</ul>
</details>