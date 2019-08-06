**Request:**

```javascript
{
    "event": "auth.login_pass",
    "transactionId": int,
    "data": {
        "username": string,
        "pass": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "auth.success",
    "transactionId": int,
    "data": {
        "group": string,
        "token": string
    }
}
```
```javascript
{
    "event": "auth.error.wrong_credentials",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "system.error",
    "transactionId": int,
    "data": {}
    "errorMessage": string
}
```
