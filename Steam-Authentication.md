## Login
Logs you in from in-game using Steam Authentication Tickets.
### Authentication
None.
### URL
`POST api/auth/steam/login`
### Example Body Data
```
[redacted: [AuthTicket string](https://partner.steamgames.com/doc/api/ISteamUser#GetAuthSessionTicket) (with dashes removed)]
```

### Response
`200 OK`

### Example Response
```
[redacted token string]
```