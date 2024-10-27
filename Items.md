## Active Shop
Gets the current active shop rotation.
### Authentication
None.
### URL
`GET api/users/items/active_shop`
### Response
`200 OK`
### Example Response
```
{
   "ItemIds":[
      "banner_gniesbert"
   ],
   "Start":"1970-01-01T23:00:00+00:00",
   "Length":"999999.00:00:00"
}
```

***

## Get Loadout
Gets the user's cosmetics.
### Authentication
Requires session cookie.
### URL
`GET api/users/items/get_loadout`

### Response
`200 OK`

### Example Response
```
{
    "BannerId": "banner_default"
    "RevolverIds": [
        null,
        "revolver_test",
        null
    ]
}
```

***

## Set Loadout
Sets the user's cosmetics.
### Authentication
Requires session cookie.
### URL
`POST api/users/items/set_loadout`
### Example Body Data
```
{
    "BannerId": "banner_default"
    "RevolverIds": [
        null,
        "revolver_test",
        null
    ]
}
```

### Response
`200 OK`

***

## Buy Item
Purchases a currently active item.
### Authentication
Requires session cookie.
### URL
`POST api/users/items/buy_item`
### Example Body Data
`banner_default`

### Response
`200 OK`