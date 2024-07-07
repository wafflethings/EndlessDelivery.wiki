## Login
Logs you in from in-game using Steam Authentication Tickets.
### Authentication
None.
### URL
`POST api/auth/steam/login`
### Example Body Data
```
{
   "AuthTicket":"[redacted AuthTicket]"
}
```

### Response
`200 OK`

### Example Response
```
{
   "Token":"[redacted token]"
}
```