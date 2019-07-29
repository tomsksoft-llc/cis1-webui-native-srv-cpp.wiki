## Generic events
### Generic error
**Response:**

No `eventId` field and no `data` field
```javascript
{
    "eventId": -1,
    "transactionId": 0,
    "data": {},
    "errorMessage": string
}
```
## User events
### Authenticate by login/pass
**Request:**

Fields `login` and `pass` are plaintext
```javascript
{
    "eventId": 1,
    "transactionId": int,
    "data": {
        "username": string,
        "pass": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 2,
    "transactionId": int,
    "data": {
        "token": string,
        "group": string
    },
    "errorMessage": string
}
```
### Authenticate by token
**Request:**
```javascript
{
    "eventId": 3,
    "transactionId": int,
    "data": {
        "token": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 4,
    "transactionId": int,
    "data": {
        "group": string
    },
    "errorMessage": string
}
```
### Logout
**Request:**
```javascript
{
    "eventId": 5,
    "transactionId": int,
    "data": {
        "token": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 6,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Change password
**Request:**
```javascript
{
    "eventId": 7,
    "transactionId": int,
    "data": {
        "oldPassword": string,
        "newPassword": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 8,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Get user list
**Request:**
```javascript
{
    "eventId": 9,
    "transactionId": int,
    "data": {}
}
```
**Response:**

Group can be: "user", "admin"
```javascript
{
    "eventId": 10,
    "transactionId": int,
    "data": {
        "users": [
            {
                "username": string,
                "email": string,
                "group": string,
                "disabled": bool,
                "APIAccessSecretKey": string
            }
        ]
    },
    "errorMessage": string
}
```
### Get user permissions
**Request:**
```javascript
{
    "eventId": 11,
    "transactionId": int,
    "data": {
        "username": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 12,
    "transactionId": int,
    "data": {
        "permissions": [
            {
                "project": string,
                "read": bool,
                "write": bool,
                "execute": bool
            }
        ]
    },
    "errorMessage": string
}
```
### Set user permissions
**Request:**
```javascript
{
    "eventId": 13,
    "transactionId": int,
    "data": {
        "username": string,
        "permissions": [
            {
                "project": string,
                "read": bool,
                "write": bool,
                "execute": bool
            }
        ]
    }
}
```
**Response:**
```javascript
{
    "eventId": 14,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Change group
**Request:**
```javascript
{
    "eventId": 15,
    "transactionId": int,
    "data": {
        "username": string,
        "group": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 16,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Disable user
**Request:**
```javascript
{
    "eventId": 17,
    "transactionId": int,
    "data": {
        "username": string,
        "state": bool
    }
}
```
**Response:**
```javascript
{
    "eventId": 18,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Generate user APIAccessSecretKey
**Request:**
```javascript
{
    "eventId": 19,
    "transactionId": int,
    "data": {
        "username": string,
    }
}
```
**Response:**
```javascript
{
    "eventId": 20,
    "transactionId": int,
    "data": {
        "APIAccessSecretKey": string
    },
    "errorMessage": string
}
```
### Get user APIAccessSecretKey
**Request:**
```javascript
{
    "eventId": 21,
    "transactionId": int,
    "data": {
        "username": string,
    }
}
```
**Response:**
```javascript
{
    "eventId": 22,
    "transactionId": int,
    "data": {
        "APIAccessSecretKey": string
    },
    "errorMessage": string
}
```
### Remove user APIAccessSecretKey
**Request:**
```javascript
{
    "eventId": 23,
    "transactionId": int,
    "data": {
        "username": string,
    }
}
```
**Response:**
```javascript
{
    "eventId": 24,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
## CIS events
### Get project list
**Request:**
```javascript
{
    "eventId": 65,
    "transactionId": int,
    "data": {}
}
```
**Response:**
```javascript
{
    "eventId": 66,
    "transactionId": int,
    "data": {
        "fs_entries": [
            {
                "name": string,
                "binary": bool,
                "directory": bool,
                "path": string,
                "link": string
            }
        ],
        "projects":[
            {
                "name": string,
            }
        ]
    },
    "errorMessage": string
}
```
### Get project info
**Request:**
```javascript
{
    "eventId": 67,
    "transactionId": int,
    "data": {
        "project": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 68,
    "transactionId": int,
    "data": {
        "fs_entries": [
            {
                "name": string,
                "binary": bool,
                "directory": bool,
                "path": string,
                "link": string
            }
        ],
        "jobs":[
            {
                "name": string,
            }
        ]
    },
    "errorMessage": string
}
```
### Get job info
**Request:**
```javascript
{
    "eventId": 69,
    "transactionId": int,
    "data": {
        "project": string,
        "job": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 70,
    "transactionId": int,
    "data": {
        "fs_entries": [
            {
                "name": string,
                "binary": bool,
                "directory": bool,
                "path": string,
                "link": string
            }
        ],
        "params": [
            {
                "name": string,
                "value": string
            }
        ],
        "builds": [
            {
                "name": string,
                "status": int,
                "date": "YYYY-MM-DD HH:MM:SS"
            }
        ]
    },
    "errorMessage": string
}
```
### Run job
**Request:**
```javascript
{
    "eventId": 71,
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "params": [
            {
                "name": string,
                "value": string
            }
        ]
    }
}
```
**Response:**
```javascript
{
    "eventId": 72,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Get build info
**Request:**
```javascript
{
    "eventId": 75,
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "build": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 76,
    "transactionId": int,
    "data": {
        "status": int,
        "date": "YYYY-MM-DD HH:MM:SS",
        "fs_entries": [
            {
                "name": string,
                "binary": bool,
                "directory": bool,
                "path": string,
                "link": string
            }
        ]
    },
    "errorMessage": string
}
```
### Refresh fs entry
**Request:**
```javascript
{
    "eventId": 77,
    "transactionId": int,
    "data": {
        "path": string,
        "recursive": bool
    }
}
```
**Response:**
```javascript
{
    "eventId": 78,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Remove fs entry
**Request:**
```javascript
{
    "eventId": 79,
    "transactionId": int,
    "data": {
        "path": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 80,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Move fs entry
**Request:**
```javascript
{
    "eventId": 81,
    "transactionId": int,
    "data": {
        "oldPath": string,
        "newPath": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 82,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### New directory
**Request:**
```javascript
{
    "eventId": 83,
    "transactionId": int,
    "data": {
        "path": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 84,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### List directory
**Request:**
```javascript
{
    "eventId": 85,
    "transactionId": int,
    "data": {
        "path": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 86,
    "transactionId": int,
    "data": {
        "fs_entries": [
            {
                "name": string,
                "binary": bool,
                "directory": bool,
                "path": string,
                "link": string
            }
        ]
    },
    "errorMessage": string
}
```
### Add cis cron
**Request:**
```javascript
{
    "eventId": 87,
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "cron_expr": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 88,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Remove cis cron
**Request:**
```javascript
{
    "eventId": 89,
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "cron_expr": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 90,
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### List cis cron
**Request:**
```javascript
{
    "eventId": 91,
    "transactionId": int,
    "data": {
        "mask": string
    }
}
```
**Response:**
```javascript
{
    "eventId": 92,
    "transactionId": int,
    "data": {
        "entries": [
            {
                "project": string,
                "job": string,
                "cron_expr": string
            }
        ]
    },
    "errorMessage": string
}
```