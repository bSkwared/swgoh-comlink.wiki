To retrieve player data from the api you will need to use the `/player` endpoint. The request body will look like this:
```json
{
  "payload":{
        "allyCode": 596966614
  },
  "enums": false
}
```

The returned data will look similar to this:
```javascript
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
  "name": string,
  "level": integer,
  "allyCode": string,
  "PlayerId": string,
  "guildId": string,
  "guildName": string,
  "guildLogoBackground": string,
  "guildBannerColor": string,
  "guildBannerLogo": string,
  "guildTypeId": string,
  "localTimeZoneOffsetMinutes": integer,
  "lastActivityTime": string,
  "lifetimeSeasonScore": string,
}
```

