# Inbound Webhook Setup Handshake

Some services check the address before they send any events. When you set up the webhook in that service, it sends one request with a code in it, and only starts if the code comes back. This proves you own the address.

Turn on **Answer the sender's setup handshake** for these services. Hornbill recognizes the request and sends the code back itself: the script doesn't run, and the request can't be retried.

Most senders, such as GitHub and Stripe, don't do this, so leave it off for them.

## Fill in for a known sender

|Sender|Method|The code is in|Reply|
|:--|:--|:--|:--|
|Microsoft Graph|POST|Query parameter `validationToken`|The code as plain text|
|Azure Event Grid|POST|Body field `[].data.validationCode`|Field `validationResponse`|
|Meta (Facebook, WhatsApp, Instagram)|GET|Query parameter `hub.challenge`, with verify token `hub.verify_token`|The code as plain text|
|Slack|POST|Body field `challenge`|Field `challenge`|

## Settings

|Setting|Description|
|:--|:--|
|**Method**|The HTTP method of the handshake request.|
|**The code is in**|A query parameter, or a field of the JSON body. Body fields use names separated by dots, with `[]` after a name for every item of an array.|
|**Reply field**|The field of the JSON reply the code is sent back in. If empty, the reply is the code as plain text.|
|**Verify token parameter**|Optional. A query parameter that must have a secret you gave the sender, as Meta's `hub.verify_token` does.|
|**Verify token**|A Webhook Secret key in KeySafe with that secret.|
