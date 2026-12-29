# Inbound Webhook Security Context

The security context sets the rights of the API calls the script makes. Outside systems trigger the script, so give it only the rights it needs.

You must choose one before the script can be published.

|Option|What the script can do|
|:--|:--|
|**A named account**|The script has exactly that account's rights.|
|**No user (anonymous)**|The script has only the rights of the Anonymous Guest role, which by default has none.|

## A named account

- It can't be an administrator.
- It must be active when a call arrives, or the call fails. The script never runs as anyone else.
- You can choose your own account. Choosing another account needs at least the privilege level and the rights of every role that account has.

The account isn't included when the script is exported. Choose one again after importing it.

## No user (anonymous)

Of the APIs a script can call, only `utility::hmac256` works with the default Anonymous Guest role.

## The APIs a script can call

Whatever its security context, a script can only call the APIs allowed for inbound webhooks on your instance. See [GlueScript](https://docs.hornbill.com/esp-config/_inline/webhook-inbound-gluescript).
