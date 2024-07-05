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

## Set Loadout
Sets the user's cosmetics.
### Authentication
Requires session cookie.
### URL
`GET api/users/items/set_loadout`
### Form Data
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|loadout|InventoryLoadout (json)|The items in json.|Required|

### Response
`200 OK`

***

## Buy Item
Purchases a currently active item.
### Authentication
Requires session cookie.
### URL
`POST api/users/items/buy_item`
### Form Data
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|item_id|string|The item's ID.|Required|

### Response
`200 OK`