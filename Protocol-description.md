### Authenticate by login/pass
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
    "event": "auth.login_pass.success",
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
    "data": {},
    "errorMessage": string
}
```
### Authenticate by token
**Request:**

```javascript
{
    "event": "auth.token",
    "transactionId": int,
    "data": {
        "token": string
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
    "data": {},
    "errorMessage": string
}
```
### Logout
**Request:**

```javascript
{
    "event": "auth.logout",
    "transactionId": int,
    "data": {
        "token": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "auth.logout.success",
    "transactionId": int,
    "data": {}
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
### List users
**Request:**

```javascript
{
    "event": "user.list",
    "transactionId": int,
    "data": {}
}
```
**Possible responses:**

```javascript
{
    "event": "user.list.success",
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
    }
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Change user password
**Request:**

```javascript
{
    "event": "user.auth.change_pass",
    "transactionId": int,
    "data": {
        "oldPass": string,
        "newPass" string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "user.auth.change_pass.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.auth.error.pass_doesnt_match",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.auth.error.pass_too_short",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Ban user
**Request:**

```javascript
{
    "event": "user.auth.ban",
    "transactionId": int,
    "data": {
        "username": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "user.auth.ban.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.auth.error.user_not_found",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Unban user
**Request:**

```javascript
{
    "event": "user.auth.unban",
    "transactionId": int,
    "data": {
        "username": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "user.auth.unban.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.auth.error.user_not_found",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Add user
**Request:**
```javascript
{
    "event": "user.auth.add",
    "transactionId": int,
    "data": {
        "username": string,
        "pass": string,
        "email": string
    }
}
```
**Possible responses:**
```javascript
{
    "event": "user.auth.add.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.auth.add.error.exists",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.auth.add.error.incorrect_credentials",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Change user group
**Request:**

```javascript
{
    "event": "user.group.change",
    "transactionId": int,
    "data": {
        "username": string,
        "group": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "user.group.change.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.auth.error.user_not_found",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.auth.error.group_not_found",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Get user projects permissions
**Request:**

```javascript
{
    "event": "user.permissions.projects.get",
    "transactionId": int,
    "data": {
        "username": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "user.permissions.projects.get.success",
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
    }
}
```
```javascript
{
    "event": "user.auth.error.user_not_found",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Get user permissions
**Request:**

```javascript
{
    "event": "user.permissions.get",
    "transactionId": int,
    "data": {
        "username": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "user.permissions.get.success",
    "transactionId": int,
    "data": {
        "permissions": [
            {
                "id": string
            }
        ]
    }
}
```
```javascript
{
    "event": "user.permissions.get.error.doesnt_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Set user projects permissions
**Request:**

```javascript
{
    "event": "user.permissions.projects.set",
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
**Possible responses:**

```javascript
{
    "event": "user.permissions.projects.set.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.permissions.error.invalid_permissions",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.auth.error.user_not_found",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```

### Get APIAccessKey
**Request:**

```javascript
{
    "event": "user.api_key.get",
    "transactionId": int,
    "data": {
        "username": string
    }
}
```
**Possible responses:**
```javascript
{
    "event": "user.api_key.get.success",
    "transactionId": int,
    "data": {
        "APIAccessSecretKey": string
    }
}
```
```javascript
{
    "event": "user.auth.error.user_not_found",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```

### Generate APIAccessKey
**Request:**

```javascript
{
    "event": "user.api_key.generate",
    "transactionId": int,
    "data": {
        "username": string
    }
}
```
**Possible responses:**
```javascript
{
    "event": "user.api_key.generate.success",
    "transactionId": int,
    "data": {
        "APIAccessSecretKey": string
    }
}
```
```javascript
{
    "event": "user.api_key.already_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.auth.error.user_not_found",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```

### Remove APIAccessKey
**Request:**

```javascript
{
    "event": "user.api_key.remove",
    "transactionId": int,
    "data": {
        "username": string
    }
}
```
**Possible responses:**
```javascript
{
    "event": "user.api_key.remove.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.auth.error.user_not_found",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```

### Get cron list
**Request:**

```javascript
{
    "event": "cis.cron.list",
    "transactionId": int,
    "data": {
        "mask": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.cron.list.success",
    "transactionId": int,
    "data": {
        "entries": [
            {
                "project": string,
                "job": string,
                "cron_expr": string
            }
        ]
    }
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```

### Add cron
**Request:**

```javascript
{
    "event": "cis.cron.add",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "cron_expr": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.cron.add.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.cron.error.invalid_expression",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```

### Remove cron
**Request:**

```javascript
{
    "event": "cis.cron.remove",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "cron_expr": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.cron.remove.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.cron.doesnt_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```

### Get CIS project list
**Request:**

```javascript
{
    "event": "cis.project_list.get",
    "transactionId": int,
    "data": {}
}
```
**Possible responses:**

```javascript
{
    "event": "cis.project_list.get.success",
    "transactionId": int,
    "data": {
        "fs_entries": [
            {
                "name": string,
                "path": string,
                "link": string,
                "metainfo": {
                    "type": "file",
                    "executable": bool
                } || {
                    "type": "directory" 
                } || {
                    "type": "project"
                }
            }
        ]
    }
}
```
### Add new project
**Request:**

```javascript
{
    "event": "cis.project.add",
    "transactionId": int,
    "data": {
        "project": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.project.add.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.project.error.already_exist",
    "transactionId": int,
    "data": {
        "project": string,
    }
}
```
### Remove project
**Request:**

```javascript
{
    "event": "cis.project.remove",
    "transactionId": int,
    "data": {
        "project": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.project.remove.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.project.error.doesnt_exist",
    "transactionId": int,
    "data": {
        "project": string
    }
}
```
### Get project info
**Request:**

```javascript
{
    "event": "cis.project.info",
    "transactionId": int,
    "data": {
        "project": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.project.info.success",
    "transactionId": int,
    "data": {
        "fs_entries": [
            {
                "name": string,
                "path": string,
                "link": string,
                "metainfo": {
                    "type": "file",
                    "executable": bool
                } || {
                    "type": "directory" 
                } || {
                    "type": "job"
                }
            }
        ]
    }
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.project.error.doesnt_exist",
    "transactionId": int,
    "data": {
        "project": string
    },
    "errorMessage": string
}
```
### Add new job
**Request:**

```javascript
{
    "event": "cis.job.add",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.job.add.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.project.error.doesnt_exist",
    "transactionId": int,
    "data": {
        "project": string
    },
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.job.error.already_exist",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string
    }
}
```
### Remove job
**Request:**

```javascript
{
    "event": "cis.job.remove",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.job.remove.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.job.error.doesnt_exist",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string
    }
}
```
### Get job info
**Request:**

```javascript
{
    "event": "cis.job.info",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.job.info.success",
    "transactionId": int,
    "data": {
        "fs_entries": [
            {
                "name": string,
                "path": string,
                "link": string,
                "metainfo": {
                    "type": "file",
                    "executable": bool
                } || {
                    "type": "directory" 
                } || {
                    "type": "build"
                    "status": "success" | "in_progress" | "failed",
                    "exit_code": int,
                    "exit_message": string,
                    "date": string
                }
            }
        ],
        "params": [
            {
                "name": string,
                "value": string
            }
        ],
        "properties": [
            {
                "type": "fs_entry",
                "name": string,
                "path": string,
                "link": string,
                "metainfo": {
                    "type": "file",
                    "executable": bool
                }
            }
        ]
    }
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.job.error.doesnt_exist",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string
    },
    "errorMessage": string
}
```
### Run job
**Request:**

```javascript
{
    "event": "cis.job.run",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "force": bool,
        "params": [
            {
                "name": string,
                "value": string
            }
        ]
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.job.run.success",
    "transactionId": int,
    "data": {
        "session_id": string
    }
}
```
```javascript
{
    "event": "cis.job.finished",
    "transactionId": int,
    "data": {
        "status": "success" | "failed",
        "exit_code": int,
        "exit_message": string,
        "session_id": string
    }
}
```
```javascript
{
    "event": "cis.job.error.invalid_params",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.job.error.doesnt_exist",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string
    },
    "errorMessage": string
}
```
### Remove build
**Request:**

```javascript
{
    "event": "cis.build.remove",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "build": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.build.remove.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.build.error.doesnt_exist",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "build": string,
    }
}
```
### Get build info
**Request:**

```javascript
{
    "event": "cis.build.info",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "build": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.build.info.success",
    "transactionId": int,
    "data": {
        "status": "success" | "in_progress" | "failed",
        "exit_code": int,
        "exit_message": string,
        "date": string,
        "fs_entries": [
            {
                "name": string,
                "path": string,
                "link": string,
                "metainfo": {
                    "type": "file",
                    "executable": bool
                } || {
                    "type": "directory" 
                }
            }
        ]
    }
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "cis.build.error.doesnt_exist",
    "transactionId": int,
    "data": {
        "project": string,
        "job": string,
        "build": string
    },
    "errorMessage": string
}
```
### Get fs entry info
**Request:**

```javascript
{
    "event": "fs.entry.info",
    "transactionId": int,
    "data": {
        "path": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "fs.entry.info.success",
    "transactionId": int,
    "data": {
        "name": string,
        "path": string,
        "link": string,
        "metainfo": {
            "type": "file",
            "executable": bool
        } || {
            "type": "directory" 
        }
    }
}
```
```javascript
{
    "event": "fs.entry.error.invalid_path",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.doesnt_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Set fs entry executable flag
**Request:**

```javascript
{
    "event": "fs.entry.set_executable_flag",
    "transactionId": int,
    "data": {
        "path": string,
        "executable": bool
    }
}
```
**Possible responses:**

```javascript
{
    "event": "fs.entry.set_executable_flag.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.invalid_path",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.doesnt_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### List fs entry
**Request:**

```javascript
{
    "event": "fs.entry.list",
    "transactionId": int,
    "data": {
        "path": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "fs.entry.list.success",
    "transactionId": int,
    "data": {
        "fs_entries": [
            {
                "name": string,
                "path": string,
                "link": string,
                "metainfo": {
                    "type": "file",
                    "executable": bool
                } || {
                    "type": "directory" 
                }
            }
        ]
    }
}
```
```javascript
{
    "event": "fs.entry.error.invalid_path",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.doesnt_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Refresh fs entry
**Request:**

```javascript
{
    "event": "fs.entry.refresh",
    "transactionId": int,
    "data": {
        "path": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "fs.entry.refresh.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "fs.entry.error.invalid_path",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.doesnt_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### New directory
**Request:**

```javascript
{
    "event": "fs.entry.new_dir",
    "transactionId": int,
    "data": {
        "path": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "fs.entry.new_dir.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.invalid_path",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.cant_create_dir",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Remove fs entry
**Request:**

```javascript
{
    "event": "fs.entry.remove",
    "transactionId": int,
    "data": {
        "path": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "fs.entry.remove.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.invalid_path",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.doesnt_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Move fs entry
**Request:**

```javascript
{
    "event": "fs.entry.move",
    "transactionId": int,
    "data": {
        "oldPath": string,
        "newPath": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "fs.entry.move.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "auth.error.login_required",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.invalid_path",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "fs.entry.error.cant_move",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Get group permissions for all projects
**Request:**

```javascript
{
    "event": "group.default.permissions.get"
    "transactionId": int,
    "data": {
        "group": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "group.default.permissions.get.success",
    "transactionId": int,
    "data": {
        "group": string,
        "read": bool,
        "write": bool,
        "executable": bool
    }
}
```
```javascript
{
    "event": "group.error.doesnt_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Set group permissions for all projects
**Request:**

```javascript
{
    "event": "group.default.permissions.set"
    "transactionId": int,
    "data": {
        "group": string,
        "read": bool,
        "write": bool,
        "executable": bool
    }
}
```
**Possible responses:**

```javascript
{
    "event": "group.default.permissions.set.success",
    "transactionId": int,
    "data": {}
}
```
```javascript
{
    "event": "group.error.doesnt_exist",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
```javascript
{
    "event": "user.permissions.error.access_denied",
    "transactionId": int,
    "data": {},
    "errorMessage": string
}
```
### Subscribe to cis session
**Request:**

```javascript
{
    "event": "cis.session.subscribe",
    "transactionId": int,
    "data": {
        "session_id": string
    }
}
```
**Possible responses:**

```javascript
{
    "event": "cis.session.log_entry",
    "transactionId": int,
    "data": {
        "session_id": string,
        "time": int,
        "action": string,
        "message": string
    }
}
```
```javascript
{
    "event": "cis.session.closed",
    "transactionId": int,
    "data": {
        "session_id": string
    }
}
```
```javascript
{
    "event": "cis.session.not_established",
    "transactionId": int,
    "data": {
        "session_id": string
    },
    "errorMessage": string
}
```
### Unsubscribe from cis session
**Request:**

```javascript
{
    "event": "cis.session.unsubscribe",
    "transactionId": int,
    "data": {
        "session_id": string
    }
}
```
**Possible responses:**

-
