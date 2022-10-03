# synology api 

## login

- GET LOGIN
```javascript
https://192.168.0.11:5001/webapi/auth.cgi?api=SYNO.API.Auth&version=3&method=login&account=!!!!&passwd=!!!!&session=FileStation&format=sid
```

- RESPONSE

```javascript
{
  "data": {
    "did": "n1xuFwAbeF8FJz9ktE1eZ5PxFOFk_DNxdzjWR7t9W2o7YH6ZWFUdUsnApBuC8ccWSwVZfprxnB3LxI18KyGNaA",
    "sid": "cKrkHAMzzd5tqspzamnMn95hBjyzK084T8Pbe4C3EFUgQquzb_TCRinWroRxxdpcwJTctmZA0h4cLZ6iKbVEPo"
  },
  "success": true
}
```