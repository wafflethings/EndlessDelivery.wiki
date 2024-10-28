## Update Required
Checks if an update is needed.
### Authentication
None.
### URL
`GET api/cms/update_required`
### Query Parameters
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|lastUpdate|DateTime|The last time you updated.|Required|

### Response
`200 OK` or `426 Upgrade Required`

## Update
Updates the content file.
### Authentication
Requires session cookie to an administrator account.
### URL
`POST api/cms/update`
### Form Data
|Parameter|Type|Description|Requirement|
|---|---|---|---|
|content|ContentFile json|The full content file.|Required|

### Response
`200 OK`