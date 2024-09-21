## Login
Logs you in from in-game using [Steam Authentication Tickets](https://partner.steamgames.com/doc/api/ISteamUser#GetAuthSessionTicket).
### Authentication
None.
### URL
`POST api/auth/steam/login`
### Example Body Data
```
[redacted: Steam AuthTicket (with dashes removed)]
```

### Response
`200 OK`

### Example Response
```
[redacted token string]
```