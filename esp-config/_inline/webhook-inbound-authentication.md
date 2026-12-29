# Who Can Call an Inbound Webhook

Every inbound webhook checks each call before the script runs, so that only the system you expect can trigger it. A call that fails the check is refused, and the script doesn't run.

You must choose one of these options before the script can be published. Choose the one the sending system supports, then select **Configure** to set it up.

|Option|How the caller proves it is allowed|Typical senders|
|:--|:--|:--|
|**Shared secret signature**|Each call is signed with a secret you share with the sender|GitHub, Slack, Stripe, Standard Webhooks|
|**Public key signature**|Each call is signed with the sender's private key, and checked with its public key|Standard Webhooks (Ed25519)|
|**Identity provider token (JWT)**|The caller sends a token issued by an identity provider|Microsoft Entra ID, Google|
|**Secret token**|The caller sends a secret token in a header or in the body|Microsoft Graph (clientState), simple integrations|
|**User name and password**|The caller uses HTTP Basic authentication|Older systems|
|**Anyone (no check)**|Nothing is checked|Only senders that can't do any of the above|

Signatures are the strongest choice when the sender supports them: the secret itself is never sent, and a signature with a timestamp can't be replayed later.

## Secrets and keys

Secrets, public keys, and user names and passwords are kept in KeySafe, never in the script. You choose the KeySafe key when you configure the option, or create a new one there. A secret generated on the page is shown once, when its key is created, so copy it then.

## Anyone (no check)

Anyone who can reach the address can run the script, with the rights of its security context. It only works if the system setting `system.webhook.inbound.allowAnonymous` is on. If you have to use it, check the call in the expression or in the script.

## Changing the option

When you choose a different option, the settings of the old one are removed when the draft is saved.

## Scripts published before these settings existed

A script published before inbound webhooks had security settings answers every call with 500 until you choose who can call it and its security context, and publish it again.
