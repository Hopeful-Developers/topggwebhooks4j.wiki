In order to setup the Webhook Listener in a Class, you need to implement `WebhookListener` on that class.


the Method `onWebhookRequest` contains the Variable `WebhookEvent`, which contains the following methods:


| Method | Purpose |
| ------------- | ------------- |
| `getRequestString()` | Returns the response data that was sent to the webhook |
| `getVote()` | Returns the VoteData Object that contains the Data about the vote |
| `getAuthorization()` | Returns the Authorization that was sent to the webhook |
| `isAuthorized()` | Returns true/false if the Authorization key matches your input in the Method initialisation |
