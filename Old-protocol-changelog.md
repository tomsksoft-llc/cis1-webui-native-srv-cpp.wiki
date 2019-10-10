### 29.07.19 11:00 add fs_entries to `get project list response` event
Updated events: 66

### 19.07.19 18:00 move all errorMessage outside of data member
Updated events: all

### 19.07.19 14:05 add path to fs_entries
Updated events: 68, 70, 76, 86

### 10.06.19 13:55 add list cis cron
New events
* 91 - list cis cron request
* 92 - list cis cron response

### 10.06.19 11:15 add cis cron management
New events
* 87 - add cis cron request
* 88 - add cis cron response
* 89 - remove cis cron request
* 90 - remove cis cron response

### 07.06.19 09:30 update fs info
New events
* 85 - list directory request
* 86 - list directory response

Updated events

| Event Id | Changes |
| --- | --- |
| 68 | field `files` renamed to `fs_entries` |
|   | add field `directory` in `fs_entries` values |
| 70 | field `files` renamed to `fs_entries` |
|   | add field `directory` in `fs_entries` values |
| 76 | field `artifacts` renamed to `fs_entries` |
|   | add field `directory` in `fs_entries` values |
### 21.05.19 11:20 add events for APIAccessSecretKey management
New events
* 21 - get user APIAccessSecretKey request
* 22 - get user APIAccessSecretKey response
* 23 - remove user APIAccessSecretKey request
* 24 - remove user APIAccessSecretKey response
### 16.05.19 15:45 remove redundant events
Removed events
* 73 - rename job request
* 74 - rename job response
### 15.05.19 18:00 add events for fs interacting
New events
* 79 - remove fs entry request
* 80 - remove fs entry response
* 81 - move fs entry request
* 82 - move fs entry response
* 83 - new directory request
* 84 - new directory response

Event "refresh cis" renamed to "refresh fs entry"
### 30.04.19 12:00 replace refresh events with single one
* 77 - refresh project list request
* 78 - refresh project list response
* 79 - refresh project request
* 80 - refresh project response
* 81 - refresh job request
* 82 - refresh job response
* 83 - refresh build request
* 84 - refresh build response

to
* 77 - cis refresh request
* 78 - cis refresh response
### 29.04.19 13:00 add refresh events
* 77 - refresh project list request
* 78 - refresh project list response
* 79 - refresh project request
* 80 - refresh project response
* 81 - refresh job request
* 82 - refresh job response
* 83 - refresh build request
* 84 - refresh build response
### 21.04.19 12:00 fix typo
Field `transanction` renamed to `transaction` in every message.
### 20.04.19 15:15 update field naming
| Event Id | Changes |
| --- | --- |
| 1 | field `login` renamed to `username` |
| 7 | field `oldPass` renamed to `oldPassword` |
|   | field `newPass` renamed to `newPassword` |
| 10 | field `user` renamed to `username` |
| 11 | field `user` renamed to `username` |
| 12 | field `name` renamed to `project` |
| 13 | field `name` renamed to `username` |
|  | field `name` in `permissions` renamed to `project` |
| 15 | field `name` renamed to `username` |
| 17 | field `name` renamed to `username` |
| 19 | field `name` renamed to `username` |
| 73 | field `job` renamed to `oldName` |
|   | field `name` renamed to `newName` |

### 20.04.19 14:38 initial release
