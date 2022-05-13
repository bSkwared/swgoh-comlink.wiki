## Table of Contents
1. [Getting the game data](Game-Data#getting-the-game-data)
2. [Main data objects](Game-Data#main-data-objects)
3. [Use cases](Game-Data#use-cases)

## Getting the game data
To retrieve game data from the api you will need to use the `/data` endpoint. If you do not have the latest game data version id you will need to first send a request to `/metadata` and grab the value from  _"latestGamedataVersion"_ and use it for the _"version"_ parameter. The request body will look like this:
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

<br />

## Main data objects
This section will go over a brief description of what the object contains and what it is used for. It will also include the key used to identify the specific objects within them and the id used by other main objects to reference them along with the key that holds the location of the reference id. 

### ability
Contains mechanics and descriptions for each ability in the game.\
Used for displaying in-game descriptions and ability mechanics.
>**Identifier:** _id_\
>**Reference ID:** _abilityId_\
>**Referenced in:**\
>&nbsp;&nbsp;`units` => _basicAttackRef_\
>&nbsp;&nbsp;`units` => _limitBreakRef_\
>&nbsp;&nbsp;`units` => _uniqueAbilityRef_\
>&nbsp;&nbsp;`units` => _leaderAbilityRef_\
>&nbsp;&nbsp;`artifactDefinition` => _grantedAbility_\
>&nbsp;&nbsp;`consumeableDefinition` => _grantedAbility_\
>&nbsp;&nbsp;`conquestMission` => _grantedAbility_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _strategicAbilities_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _grantedAbilities_\
>**Reference ID:** _abilityReference_\
>**Referenced in:** `skill`

### artifactDefinition
Contains the information and mechanics for all Data Disks.\
Used for showing Data Disk information and granted mechanics.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none 

### artifactTierDefinition
Contains the rarity information for Data Disks.\
Used for getting rarity level and icon asset for Data Disks.
>**Identifier:** _id_\
>**Reference ID:** _tierId_\
>**Referenced in:** `artificatDefinition`

### battleEnvironments
Contains lists of environment prefabs and the sound file names that goes with them.\
Used for finding assets for `campaign`.
>**Identifier:** _prefab_\
>**Reference ID:** _prefab_\
>**Referenced in:** `campaign` => _environment_ 

### battleTargetingRule
Contains targeting rules and definitions for abilities.\
Used for ability mechanics.
>**Identifier:** _id_\
>**Reference ID:** _targetRuleId_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _grantedAbilities_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _grantedAbilities_\
>&nbsp;&nbsp;`artifactDefinition` => _grantedAbility_\
>&nbsp;&nbsp;`consumeableDefinition` => _grantedAbility_\
>**Reference ID:** _allyTargetingRule_\
>**Referenced in:** `ability`\
>**Reference ID:** _preferredEnemyTargetingRuleIdList_, _preferredAllyTargetingRuleIdList_\
>**Referenced in:** `ability` => _aiParams_

### calendarCategoryDefinition
Contains details for Calendar categories.\
Used for calendar functionality and sort order.
>**Identifier:** _id_\
>**Reference ID:** _category_\
>**Referenced in:** `dailyLoginRewardDefinition`

### campaign
Contains the information for all the playable content in the game that involves battles, such as Territory Battles, Cantina Battles, Marquees, and events. _This object uses many identifiers including ones for mission nodes, events, territory zones, etc.. The identifier listed below is only referencing the main campaign object that holds each type of content, Cantina Battles, Light Side Battles, Territory Battles, etc._\
Used for defining many aspects about the content in the game including enemies, rewards, modifiers.
>**Identifier:** _id_\
>**Reference ID:** _campaignId_\
>**Referenced in:**\
>&nbsp;&nbsp;`equipment` => _missionIdentifier_\
>&nbsp;&nbsp;`material` => _missionIdentifier_\
>&nbsp;&nbsp;`statMod` => _missionIdentifier_\
>&nbsp;&nbsp;`unitGuideDefinition` => _campaignElementIdentifier_\
>**Reference ID:** _id_\
>**Referenced in:** `territoryBattleDefinition`\
>**Other references:**\
>&nbsp;&nbsp;Also included in string for _"actionLinkDef.link"_ within `challenege`\
>&nbsp;&nbsp;Also included in _"id"_ for _"requirementItem"_ within `requirement`
 
### category
Contains lists of categories including alignment, professions, and factions.\
Used for converting the category id to the actual names used in-game and to show if the category is visible in-game.
>**Identifier:** _id_\
>**Reference ID:** _categoryId_\
>**Referenced in:**\
>&nbsp;&nbsp;`units`\
>&nbsp;&nbsp;`effect` => _category_\
>&nbsp;&nbsp;`ability` => _category_\
>&nbsp;&nbsp;`battleTargetingRule` => _category_\
>&nbsp;&nbsp;`campaign` => _entryCategoryAllowed_\
>&nbsp;&nbsp;`conquestMission` => _entryCategoryAllowed_\

### challenge
Contains the information related to all quests, achievements, feats, and dailies.\
Used for defining rewards, completion requirements, and in-game details for the above.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none\
>**Notes:** Even though every game mode that has a feat is defined in the game data, none of them include references to those feats in challenges. Feats use their id to point to what game mode and run of it they are used for.

### challengeStyle
Contains further details on challenges.\
Used to get assets, quest giver name (if any), and quest titles
>**Identifier:** _id_\
>**Reference ID:** _styleId_\
>**Referenced in:** `challenge`\

### conquestDefinition
Contains the details for every run of Conquest.\
Used for getting conquest rewards, requirements, and sector information.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### conquestMission
Contains additional details for each node in Conquest.\
Used for getting assets, entry requirements, node energy cost, and node specific rewards.
>**Identifier:** _id_\
>**Reference ID:** _conquestArcadeMissionId_\
>**Referenced in:** `conquestDefinition` => _node_

### consumableDefinition
Contains details for each consumable used in Conquest such as stims and boosters.\
Used for defining granted mechanics, functionality and information for consumables.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `mysteryBox` => _previewItem_

### consumableTierDefinition
Contains additional details for Conquest consumables.\
Used for getting rarity and assets for consumables.
>**Identifier:** _id_\
>**Reference ID:** _tierId_\
>**Referenced in:** `consumableDefinition`

### consumableType
Contains additional details for Conquest consumables.\
Used for getting type and asset for consumables.
>**Identifier:** _typeId_\
>**Reference ID:** _consumableTypeId_\
>**Referenced in:** `consumableDefinition`

### cooldown
Contains a list of objecets related to refresh cooldown costs and details for different things in the game.\
Used for getting refresh cost amounts. 
>**Identifier:** _typeId_\
>**Reference ID:** none\
>**Referenced in:** none

### dailyActionCap
Contains a list of objects relating to refresh\purchase limits and amounts for missions, stores, data cards and various other things in the game.\
Used for getting limits and amounts for refreshing above.
>**Identifier:** _id_\
>**Reference ID:** _dailyBattleCapKey_\
>**Referenced in:** `campaign` => _campaignNodeMission_

### dailyLoginRewardDefinition
Contains a list of login calendar objects.\
Used for showing rewards and details for calendars.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `requirement`

### effect
Contains a list of effect objects for abilities.\
Used for defining mechanics and functionality for abilities including status effects.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `ability` => _effectReference_

### effectIconPriority
Contains an array of effect icons.\
Used for determining in-game order of icons.
>**Identifier:** none\
>**Reference ID:** _persistentIcon_\
>**Referenced in:** `effect`

### energyReward
Contains a list of the free daily bonus energy.\
Used for bonus energy definitions and functionality.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### environmentCollection
Contains a list of environment prefabs.\
Used for getting environment assets.
>**Identifier:** _id_\
>**Reference ID:** _environmentCollectionId_\
>**Referenced in:** `campaign` => _campaignNodeEncounter_

### equipment
Contains a list of gear objects.\
Used for defining details, stats, and locations of gear.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** `units` => _equipmentSet_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _rewardPreview_\
>&nbsp;&nbsp;`challenge` => _reward_\
>&nbsp;&nbsp;`galacticBundle` => _inventoryItem_\
>&nbsp;&nbsp;`guildExchangeItem` => _item_\
>&nbsp;&nbsp;`mysteryBox` => _previewItem_\
>&nbsp;&nbsp;`recipe` => _ingredients_\
>&nbsp;&nbsp;`scavengerConversionSet` => _consumable_

### eventSampling
Contains a small list of data.\
Is not used in relation to any of the other available data. 
>**Identifier:** _eventId_\
>**Reference ID:** none\
>**Referenced in:** none

### galacticBundle
Contains the information for the Hyperdrive Bundle.\
Used for showing in-game details and rewards for the bundle.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none

### guildBanner
Contains the details for the Guild Logo.\
Used for defining the logo and color for Guild logos.
>**Identifier:** within _logoDefinition_ => _id_\
>**Reference ID:** _guildBannerLogoID_\
>**Referenced in:** `socialStatus` => _guildLogo_

### guildExchangeItem
Contains a list of resources that can be requested in Guild Exchange.\
Used for defining what resources, such as gear, that can be requested.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### guildRaid
Contains a list of guild raids.\
Used for basic information and assets for in-game raids screen.
>**Identifier:** _id_\
>**Reference ID:** _campaignNodeId_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _campaignNode_\
>&nbsp;&nbsp;`equipment` => _missionIdentifier_\
>&nbsp;&nbsp;`material` => _missionIdentifier_

### helpEntry
Contains information for in-game Help menu.\
Used for getting information found on help screen.
>**Identifier:** none\
>**Reference ID:** none\
>**Referenced in:** none

### linkedStoreItem
Contains a list of store items linked to journey guide events.\
Used for displaying Data Cards and bundles related to acquiring units for Journey Guide events.
>**Identifier:** _linkId_\
>**Reference ID:** _activityId_\
>**Referenced in:** `unitGuideDefinition`

### material
Contains a list of all materials and resources in the game except gear.\
Used for getting details and locations for game resources including relics, shards, and slicing materials.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _rewardPreview_\
>&nbsp;&nbsp;`dailyLoginRewardDefinition` => _reward_\
>&nbsp;&nbsp;`recipe` => _ingredients_\
>&nbsp;&nbsp;`galacticBundle` => _inventoryItem_

### modRecommendation
Contains a list of mod recommendations for each character in the game.\
Used for showing recommeded mods.
>**Identifier:** _id_\
>**Reference ID:** _recommendationSetId_\
>**Referenced in:** `units` => _modRecommendation_

### mysteryBox
Contains a list of all prize boxes in the game.\
Used for getting the information and contents of prize boxes rewarded in various game modes.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _primaryReward_\
>&nbsp;&nbsp;`campaign` => _detailedReward_\
>&nbsp;&nbsp;`conquestDefinition` => _primaryReward_\
>&nbsp;&nbsp;`conquestDefinition` => _detailedReward_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _primaryReward_\
>&nbsp;&nbsp;`territoryBattleDefinition` => _detailedReward_\
>&nbsp;&nbsp;`territoryWarDefinition` => _primaryReward_\
>&nbsp;&nbsp;`territoryWarDefinition` => _detailedReward_\
>&nbsp;&nbsp;`challenge` => _reward_

### mysteryStatMod
Contains a list of mod reward definitions.\
Used for getting the details of the mods such as tier, rarity and set.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`campaign` => _rewardPreview_\
>&nbsp;&nbsp;`campaign` => _firstCompleteRewardPreview_\
>&nbsp;&nbsp;`campaign` => _instanceFirstCompleteRewardPreview_\
>&nbsp;&nbsp;`mysteryBox` => _previewItem_

### persistentVfx
Contains a list of visual effects.\
Used for getting assets.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `effect` => _persistentVfxReference_

### playerPortrait
Contains a list of player portraits.\
Used for getting player portraits details.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:**\
>&nbsp;&nbsp;`challenge` => _reward_\
>&nbsp;&nbsp;`galacticBundle` => _inventoryItem_\
>**Reference ID:** _playerPortraitId_\
>**Referenced in:** `socialStatus` => _chatPortraits_

### playerTitle
Contains a list of player titles.\
Used for getting player title details.
>**Identifier:** _id_\
>**Reference ID:** _id_\
>**Referenced in:** `challenge` => _reward_\
>**Reference ID:** _playerTitleId_\
>**Referenced in:** `socialStatus` => _chatTitles_

### powerUpBundle
Contains a list of gear/power up bundles to offer at set player levels.\
Used for advertising power up bundles.
>**Identifier:** _id_\
>**Reference ID:** none\
>**Referenced in:** none\

### raidConfig
### recipe
### recommendedSquad
### relicTierDefinition
### requirement
### savedSquadConfig
### scavengerConversionSet
### seasonDefinition
### seasonDivisionDefinition
### seasonLeagueDefinition
### seasonRewardTable
### skill
### socialStatus
### starterGuild
### statMod
### statModSet
### statProgression
### table
### targetingSet
### territoryBattleDefinition
### territoryTournamentDailyRewardTable
### territoryTournamentDefinition
### territoryTournamentDivisionDefinition
### territoryTournamentLeagueDefinition
### territoryWarDefinition
### timeZoneChangeConfig
### unitGuideDefintion
### unitGuideLayout
### units
### unlockAnnouncementDefinition
### warDefinition
### xpTable