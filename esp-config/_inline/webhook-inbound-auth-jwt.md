# Identity Provider Token (JWT)

The caller sends a token (a JWT) from an identity provider, such as Microsoft Entra ID or Google, in the `Authorization` header. Hornbill checks that the token was signed by the issuer, is still valid, and has the issuer, audience and claims you set. Otherwise the call is refused.

No KeySafe key is needed: the issuer's public keys are read from its keys address.

## Settings

|Setting|Description|
|:--|:--|
|**Issuer**|The token's `iss` claim, exactly. For example `https://login.microsoftonline.com/{tenant}/v2.0`.|
|**Audience**|Who the token is for: its `aud` claim, exactly.|
|**Keys address**|Where the issuer publishes its public keys (its JWKS, or `jwks_uri`). An https address on the internet.|
|**Required claims**|At least one claim that says which system the caller is, such as `azp` or `email`, with the value it must have exactly.|

:::important
Many issuers give tokens to anyone, for any audience. The required claims are what make sure the token came from the system you expect, so don't leave them out.
:::

## When the keys can't be read

If the issuer's keys can't be read from the keys address, calls are answered with 503 and can be retried from the Incoming Request Log.
