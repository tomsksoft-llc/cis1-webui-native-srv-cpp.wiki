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
