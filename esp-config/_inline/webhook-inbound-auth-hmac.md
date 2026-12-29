# Shared Secret Signature

The sender signs each call with a secret that you and the sender both know, and puts the signature in a header. Hornbill works out the signature from the call and the same secret, and refuses the call if they don't match. The secret itself is never sent.

## Fill in for a known sender

Select a sender under **Fill in for** to set the signature settings it uses. You can change them afterwards.

|Sender|Signature header|Signed content|
|:--|:--|:--|
|GitHub|`X-Hub-Signature-256`, prefix `sha256=`, hex|`{body}`|
|Slack|`X-Slack-Signature`, prefix `v0=`, hex|`v0:{timestamp}:{body}`, timestamp in `X-Slack-Request-Timestamp`|
|Stripe|`Stripe-Signature`, part `v1`, hex|`{timestamp}.{body}`, timestamp in part `t` of the same header|
|Standard Webhooks|`webhook-signature`, prefix `v1,`, base64|`{id}.{timestamp}.{body}`, secret prefix `whsec_` written as base64|

## Settings

|Setting|Description|
|:--|:--|
|**Secret**|A Webhook Secret key in KeySafe, holding the secret exactly as the sending system shows it. It is read for every call, so a changed secret works at once.|
|**Algorithm**|HMAC-SHA256 or HMAC-SHA512, and whether the signature is written as hex or base64.|
|**Signature header**|The header the signature is in.|
|**Timestamp header**|Only when the signed content includes `{timestamp}`. The time of the call, as Unix seconds. A call signed more than 5 minutes ago is refused, so a captured call can't be sent again later. **part** is the name of the part, if the header is a list of parts.|
|**ID header**|Only when the signed content includes `{id}`. The header with the call's unique ID.|

## More signature settings

|Setting|Description|
|:--|:--|
|**What is signed**|`{body}` once, optionally with `{timestamp}`, `{id}` and any other text, such as `{timestamp}.{body}`. `{body}` if empty.|
|**Signature prefix**|Text the signature starts with that isn't part of it, such as `sha256=`.|
|**Header part**|If the header is a list of `name=value` parts separated by commas, such as `t=1700000000,v1=5257a8`, the name of the part with the signature.|
|**Secret written as**|How the secret in KeySafe is written: as text, hex or base64.|
|**Prefix in KeySafe**|Text the value in KeySafe starts with that isn't part of the secret, such as `whsec_`.|
