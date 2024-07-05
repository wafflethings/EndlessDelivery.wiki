## Get Range
Gets a range of scores.
### Authentication
None.
### URL
`GET api/scores/get_range`
### Form Data
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|start|int|Start index.|Required|
|count|int|Score amount (cap of 10).|Required|
### Response
`200 OK`
### Example Response
```
[
  {
    "SteamId": 76561199074883540,
    "Score": {
      "Rooms": 100,
      "Kills": 100,
      "Deliveries": 100,
      "Time": 100
    },
    "Index": 0,
    "CountryIndex": 0,
    "Difficulty": 4,
    "Date": "2024-06-08T12:13:01"
  }
]
```

***

## Get Position
Gets a user's leaderboard position.
### Authentication
None.
### URL
`GET api/scores/get_position`
### Form Data
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|steamId|ulong|User's Steam ID.|Required|
### Response
`200 OK`
### Example Response
```
1
```

***