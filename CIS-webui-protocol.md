## Common message template
```javascript
{
    "eventId": int,
    "transactionId": int,
    "data": {
        ...
    },
    "errorMessage": string
}
```

If any error happen then "errorMessage" must be non-empty string

Default transaction id for notification is 0

## Events:
    <0: errors
        -1 - generic error
    0 - reserved
    1-64: user events
        1 - authenticate by login/pass request
        2 - authenticate by login/pass response
        3 - authenticate by token request
        4 - authenticate by token response
        5 - logout request
        6 - logout response
        7 - change password request
        8 - change password response
        9 - get user list request
        10 - get user list response
        11 - get user permissions request
        12 - get user permissions response
        13 - set user permissions request
        14 - set user permissions response
        15 - change group request
        16 - change group response
        17 - disable/enable user request
        18 - disable/enable user response
        19 - generate user APIAccessSecretKey request
        20 - generate user APIAccessSecretKey response
        21 - get user APIAccessSecretKey request
        22 - get user APIAccessSecretKey response
        23 - remove user APIAccessSecretKey request
        24 - remove user APIAccessSecretKey response
    65-128: cis events
        65 - get project list request
        66 - get project list response
        67 - get project info request
        68 - get project info response
        69 - get job info request
        70 - get job info response
        71 - run job request
        72 - run job response
        75 - get build info request
        76 - get build info response
        77 - refresh fs entry request
        78 - refresh fs entry response
        79 - remove fs entry request
        80 - remove fs entry response
        81 - move fs entry request
        82 - move fs entry response
        83 - new directory request
        84 - new directory response
        85 - list directory request
        86 - list directory response
        87 - add cis cron request
        88 - add cis cron response
        89 - remove cis cron request
        90 - remove cis cron response
        91 - list cis cron request
        92 - list cis cron response