# synology api 

## login

- GET LOGIN
```javascript
https://192.168.0.11:5001/webapi/auth.cgi?api=SYNO.API.Auth&version=3&method=login&account=<user>&passwd=<password>&session=FileStation&format=sid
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


## Photo
- 
```
https://192.168.0.11:5001/photo/webapi/entry.cgi?api=SYNO.FotoTeam.Browse.Folder&version=1&method=list_parents
```


```
{
  "data": {
    "list": [
      {
        "id": 1,
        "name": "/",
        "owner_user_id": 0,
        "parent": 1,
        "passphrase": "djYd8SqC8",
        "shared": true,
        "sort_by": "default",
        "sort_direction": "default"
      },
      {
        "id": 6275,
        "name": "/01_Camara_Info",
        "owner_user_id": 0,
        "parent": 1,
        "passphrase": "",
        "shared": false,
        "sort_by": "default",
        "sort_direction": "default"
      },
      {
        "id": 7,
        "name": "/02_DSLR_Photo",
        "owner_user_id": 0,
        "parent": 1,
        "passphrase": "4qEitwrR9",
        "shared": true,
        "sort_by": "default",
        "sort_direction": "default"
      },
      {
        "id": 5,
        "name": "/03_Film_Photo",
        "owner_user_id": 0,
        "parent": 1,
        "passphrase": "wKwOITA0g",
        "shared": true,
        "sort_by": "default",
        "sort_direction": "default"
      },
      {
        "id": 26,
        "name": "/04_Book",
        "owner_user_id": 0,
        "parent": 1,
        "passphrase": "",
        "shared": false,
        "sort_by": "default",
        "sort_direction": "default"
      },
      {
        "id": 14,
        "name": "/family",
        "owner_user_id": 0,
        "parent": 1,
        "passphrase": "IQ1aV0HOg",
        "shared": true,
        "sort_by": "default",
        "sort_direction": "default"
      },
      {
        "id": 21,
        "name": "/Month-SH",
        "owner_user_id": 0,
        "parent": 1,
        "passphrase": "",
        "shared": false,
        "sort_by": "default",
        "sort_direction": "default"
      },
      {
        "id": 6285,
        "name": "/plugin",
        "owner_user_id": 0,
        "parent": 1,
        "passphrase": "",
        "shared": false,
        "sort_by": "default",
        "sort_direction": "default"
      }
    ]
  },
  "success": true
}
```

## List items in a folder

```
[https://192.168.0.11:5001/photo/webapi/entry.cgi?api=SYNO.FotoTeam.Browse.Item&version=1&method=list&offset=0&limit=100&folder_id=5&additional=["thumbnail"]](https://192.168.0.11:5001/photo/webapi/entry.cgi?api=SYNO.FotoTeam.Browse.Item&version=1&method=list&offset=0&limit=100&folder_id=14&additional=[%22thumbnail%22])
```
## Get Imges
```
https://192.168.0.11:5001/photo/mo/sharing/webapi/entry.cgi?api=SYNO.FotoTeam.Thumbnail&method=get&version=1&id=1&cache_key=40808_1633659236&type=unit&size=sm
```