You can get the `VoteData` Object through `WebhookEvent#getVote()`. It contains the following Methods:


| Method | Type | Purpose |
| ------------- | --------- | ------------- |
| `getUserID()` | Long | Returns the User ID of the User who voted (Long) |
| `getBotID()` | Long | Returns the Bot ID for the corresponding vote (Long) |
| `getType()` | String | Returns `"upvote"` when it was a legit Vote, `"test"` when a test vote through the Test button on the Bot page |
| `isWeekend()` | Boolean | Returns true/false if it is the Weekend |
| `getQuery()` | String | Returns the Query of the Vote bot page (refer to https://top.gg/api/docs?#webhooks) |