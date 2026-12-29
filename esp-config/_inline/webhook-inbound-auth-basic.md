# User Name and Password

The caller uses HTTP Basic authentication: it sends a user name and password in the `Authorization` header of every call. The call is refused if they don't match the ones held in KeySafe.

## Settings

|Setting|Description|
|:--|:--|
|**User name and password**|An HTTP Basic key in KeySafe, holding the user name and password the caller must send.|

The user name and password are only for this webhook. They are not a Hornbill account, and the script doesn't run as that user: what the script can do is set by its [security context](https://docs.hornbill.com/esp-config/_inline/webhook-inbound-security-context).

The password is sent with every call. If the sender supports signatures, a [shared secret signature](https://docs.hornbill.com/esp-config/_inline/webhook-inbound-auth-hmac) is safer.
