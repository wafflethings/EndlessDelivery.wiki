## Get Range
Gets a range of scores.
### Authentication
None.
### URL
`GET api/scores/get_range`
### Query Parameters
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|start|int|Start index.|Required|
|count|int|Score amount.|Required|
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
### Query Parameters
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|steamId|ulong|User's Steam ID.|Required|
### Response
`200 OK`
### Example Response
```
0
```

***

## Get Score
Gets a user's leaderboard score.
### Authentication
None.
### URL
`GET api/scores/get_score`
### Query Parameters
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|steamId|ulong|User's Steam ID.|Required|
### Response
`200 OK`
### Example Response
```
{
   "Score":{
      "Rooms":0,
      "Kills":0,
      "Deliveries":0,
      "Time":0
   },
   "Difficulty":0,
   "Version":"1.0.0"
}
```

***

## Submit Score
Submits a score and returns the player's new index. Returns `-1` on errors.
### Authentication
Requires a Steam authentication ticket.
### URL
`POST api/scores/submit_score`
### Example Body Data
```
{
   "Score":{
      "Rooms":0,
      "Kills":0,
      "Deliveries":0,
      "Time":0
   },
   "Difficulty":0,
   "Version":"1.0.0"
}
```

### Response
`200 OK`

### Example Response
```
{
   "SteamId": 0,
   "Score":{
      "Rooms":0,
      "Kills":0,
      "Deliveries":0,
      "Time":0
   },
   "Index": 0,
   "CountryIndex": 0,
   "Difficulty": 0,
   "Date": "2012-03-19T07:22Z"
}
```

***

## Force Reset Indexes
Sets all scores position indexes.
### Authentication
Requires session cookie to an administrator account.
### URL
`GET api/scores/force_reset_indexes`
### Response
`200 OK`