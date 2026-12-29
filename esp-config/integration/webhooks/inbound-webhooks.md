---
layout: article-toc
---
# Inbound Webhooks

An inbound webhook lets another system, such as GitHub, Slack or a payment provider, call an address on your Hornbill instance and run a script you have written. The script is written in [GlueScript](/esp-config/integration/webhooks/gluescript), which is JavaScript.

Inbound webhooks are the opposite of [outbound webhooks](/esp-config/integration/webhooks/outbound-webhooks), which call another system when something happens in Hornbill.

## Before you begin

- You need the system right to manage webhooks.
- Find out how the sending system proves who it is, for example by signing each call. You choose the matching option when you set up the webhook.

## Where to find it

In the admin tool, go to **Platform Configuration** > **Integration** > **Webhooks** > **Inbound**. The **Scripts** tab lists the inbound webhook scripts, and the **Incoming Request Log** tab lists the calls they have received.

## The address

Each script has its own address, which is shown on the script's page with a button to copy it:

```
https://{webhook host}/{instance}/{application}/{name}
```

|Part|Meaning|
|:--|:--|
|`{webhook host}`|The webhook host for your instance's location|
|`{instance}`|Your instance|
|`{application}`|The application that owns the script, or `system`|
|`{name}`|The name of the script. Renaming the script changes the address.|

## How a call is handled

1. The script's published version is found. If there isn't one, the caller gets `404`.
1. The call is checked: its size, that the caller is allowed to call, that the script is enabled, the HTTP method, and the expression, if there is one. A call that fails a check is refused, and the script doesn't run.
1. The call is written to the Incoming Request Log, with the caller's token or password hidden.
1. The script runs, in a new environment of its own.
1. The response, the script's log and the outcome are saved with the call.

## Settings

|Setting|Description|
|:--|:--|
|**Name**|Part of the address. Must be unique within the application.|
|**Application**|The application that owns the script. It can't be changed after the script is created.|
|**Who can call this webhook?**|How the caller proves it is allowed to call: a shared secret signature, a public key signature, an identity provider token (JWT), a secret token, a user name and password, or anyone. Required. Secrets and keys are kept in KeySafe.|
|**Security context**|The rights of the API calls the script makes: a named account, or no user. Required.|
|**Setup handshake**|Answers the test call some senders, such as Microsoft Graph and Meta, make when the webhook is set up. Optional.|
|**HTTP method**|The method the sender uses. Calls using another method get `405`.|
|**Mode**|Asynchronous or synchronous. See below.|
|**Expression**|An optional check of each call, before the script runs. If it isn't true, the call gets `403`.|
|**GlueScript**|The script itself. See the [GlueScript Reference](/esp-config/integration/webhooks/gluescript).|

The script page has a help button next to each of these settings.

## Asynchronous or synchronous

| |Asynchronous (default)|Synchronous|
|:--|:--|:--|
|The caller gets|`202` and the ID of the call, straight away|The response the script sets|
|The script's response|Only logged|Sent to the caller|
|If the service is busy|The call waits its turn|The caller gets `503`, and the script doesn't run|
|If the script is slow|The caller isn't affected|The caller gets `504` after 10 seconds, but the script carries on|

Use asynchronous mode unless the caller needs an answer from the script. Most systems that send webhooks give up after a few seconds, and may send the same call again.

## Drafts and publishing

Changes to a script are saved as a draft, and calls always run the published version. Publish the draft to put your changes live. A script can't be published until **Who can call this webhook?** and **Security context** are set.

The name, and whether the script is enabled, aren't part of a version: changing them affects the live address straight away. A new script is disabled until you enable it.

You can export a script to a file and import it on another instance. KeySafe keys and accounts aren't exported, so choose them again after importing.

## The Incoming Request Log

Every call is recorded, with its request, the response and the script's log. Each call has a status:

|Status|Meaning|
|:--|:--|
|`received`|Waiting to run|
|`processing`|Running now|
|`completed`|The script finished|
|`failed`|The script had an error, took too long, or couldn't run with its security context|
|`rejected`|Refused before the script ran|
|`canceled`|Canceled by an administrator|

A failed call can be retried. A retry runs the version that is published now, and makes the same checks as a new call. A call that was refused because the caller couldn't be checked, such as one with a wrong signature, can't be retried, and neither can a setup handshake.

## HTTP status codes

|Status|Meaning|
|:--|:--|
|`202`|An asynchronous call was accepted|
|`401`|The caller didn't send the right signature, token or password|
|`403`|The expression wasn't true, or the script allows anyone and the instance doesn't|
|`404`|There is no such script, it has no published version, or it is disabled|
|`405`|The wrong HTTP method|
|`413`|The body is larger than 1 MB|
|`429`|Too many calls from this address. Wait for the time in `Retry-After`.|
|`500`|The script failed, or its security settings aren't complete|
|`503`|The service is busy, or the identity provider's keys couldn't be fetched|
|`504`|The script took too long to answer a synchronous call. It carries on running.|

In synchronous mode, the script can also return any status of its own.
