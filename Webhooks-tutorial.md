1. Generate APIAccessSecretKey with `19` event in old protocol or with `user.api_key.generate` event in new protocol. It can be done by user itself or by administrator
2. Make a job which will handle webhook. Job can access any parameters from query string and three additional parameters:
   * `webhook_query_string` - query string itself
   * `webhook_event_type` - type of event (currently can be `push` or `unknown`)
   * `webhook_request_body` - path to body of request (if job accept this parameter, then job should move or delete file)
3.
 - Make webhook in `github` or `gitlab`:
   * create new webhook
   * choose events which you want to receive (remember that any event except `push` will set `webhook_event_type` to `unknown`)
   * set url: `http://${address}/users/${username}/webhooks/${platform}/${project}/${job}?${arg1}=${val1}&${argn}=${valn}`
   * set token

- Or use webhook directly e.g. with curl:
`curl -H "X-Plain-Token: ${api_token}" -H "X-Plain-Event: push" http://${address}/users/${username}/webhooks/${platform}/${project}/${job}?${arg1}=${val1}&${argn}=${valn}`