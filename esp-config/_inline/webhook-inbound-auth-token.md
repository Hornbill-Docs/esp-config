# Secret Token

The caller sends a secret token with every call, in a header or in a field of the JSON body. The call is refused if the token isn't the one held in KeySafe.

The token is sent with every call, so anyone who sees a call can use the token. If the sender supports signatures, a [shared secret signature](https://docs.hornbill.com/esp-config/_inline/webhook-inbound-auth-hmac) is safer.

## Settings

|Setting|Description|
|:--|:--|
|**Secret**|A Webhook Secret key in KeySafe, holding the token. It is read for every call, so a changed token works at once.|
|**Where the token is**|A header, or a field of the JSON body.|

## In a header

Enter the name of the header. If it is `Authorization`, the value may start with `Bearer `.

## In the body

Enter the path of the field: names separated by dots, with `[]` after a name for every item of an array. For example `value[].clientState` for Microsoft Graph. The token must be right everywhere the path finds it.

A GET call has no body, so for a GET webhook the token has to be in a header.
