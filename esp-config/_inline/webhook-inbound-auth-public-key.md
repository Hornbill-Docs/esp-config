# Public Key Signature

The sender signs each call with its private key, and puts the signature in a header. Hornbill checks the signature with the sender's public key, and refuses the call if it doesn't match. Only the sender holds the private key, so nobody else can sign a call, including anyone who can read the public key.

## Fill in for a known sender

Select **Standard Webhooks** under **Fill in for** to use Ed25519 signatures in the `webhook-signature` header, with the prefix `v1a,` and the public key prefix `whpk_`. You can change the settings afterwards.

## Settings

|Setting|Description|
|:--|:--|
|**Public key**|A Webhook Public Key key in KeySafe, holding the sender's public key. Never enter a private key.|
|**Algorithm**|ECDSA P-256 with SHA-256, Ed25519, or RSA with SHA-256, and whether the signature is written as hex or base64.|
|**Signature header**|The header the signature is in.|
|**Timestamp header**|Only when the signed content includes `{timestamp}`. The time of the call, as Unix seconds. A call signed more than 5 minutes ago is refused, so a captured call can't be sent again later.|
|**ID header**|Only when the signed content includes `{id}`. The header with the call's unique ID.|

Under **More signature settings** you can set what is signed, the signature prefix and header part, and a prefix the value in KeySafe starts with. They work as they do for a [shared secret signature](https://docs.hornbill.com/esp-config/_inline/webhook-inbound-auth-hmac).
