
After installing the dependency inside your gradle/maven, you should be able to get started by using the following Methods:

`Webhook hook = new WebhookBuilder();`

WebhookBuilder requires a Webhook Listener class as a parameter to be able to listen to Webhook Requests.

Example of the webhook variable:

`Webhook hook = new WebhookBuilder(new WebhookHandler());`

The constructor contains the following methods that can be used:
| Method  | Default | Purpose |
| ------------- | ------------- | ------------- |
| `setContext(String)` | "dblwebhook" | The context the webhook should be accessible form (`https://example.com:6969/`**dblwebhook**) |
| `setPort(Integer)`  | 6969  | The Port the webhook should be accessible from (``https://example.com``**6969**``/dblwebhook``) |
| `setAuthorization(String)` | none | The authorization that identifies top.gg on your webhook |


after constructing your webhook variable, you should be able to start the Webhook through the following Method:

`hook.start();`


Example:
```
Webhook hook = new WebhookBuilder(new WebhookHandler());

hook.setContext("dblwebhook");
hook.setPort(6969);
hook.setAuthorization("MySecretAuthKey");

hook.start();
```
