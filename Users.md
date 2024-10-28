## Get Achievements
Gets a json array of owned achievements, with unlock times and achievement IDs.
### Authentication
None.
### URL
`GET api/users/get_achievements`
### Query Parameters
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|steamId|ulong|User's Steam ID.|Required|
### Response
`200 OK`

## Clear Token
Removes the current token from cache. Used when logging out.
### Authentication
Requires session cookie.
### URL
`GET api/users/clear_token`
### Response
`200 OK`

***

## Update Socials
Updates the user's social links.
### Authentication
Requires session cookie.
### URL
`GET api/users/update_socials`
### Form Data
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|discord|string|Discord ID|Optional|
|twitter|string|Twitter username|Optional|
|youtube|string|YouTube username|Optional|

### Response
`204 No Content`

***

## Gift Currency
Adds currency to a user's account.
### Authentication
Requires session cookie to an administrator account.
### URL
`POST api/users/add_currency`
### Form Data
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|user_id|ulong|User's Steam ID|Required|
|amount|int|Money amount|Required|

### Response
`200 OK`