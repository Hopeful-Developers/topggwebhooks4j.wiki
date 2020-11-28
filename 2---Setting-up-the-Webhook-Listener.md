In order to setup the Webhook Listener in a Class, you need to implement `WebhookListener` on that class.


the Method `onWebhookRequest` contains the Variable `WebhookEvent`, which contains the following methods:

| Method | Type | Purpose |
| ------------- | ---------- | ------------- |
| `getRequestString()` | String | Returns the response data that was sent to the webhook |
| `getVote()` | Object (VoteData) | Returns the VoteData Object that contains the Data about the vote |
| `getAuthorization()` | String | Returns the Authorization that was sent to the webhook |
| `isAuthorized()` | Boolean | Returns true/false if the Authorization key matches your input in the Method initialisation |

