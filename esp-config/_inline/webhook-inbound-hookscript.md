# HookScript

A HookScript is the JavaScript an inbound webhook runs for each call that passes its checks. It runs from top to bottom, with no function to call it.

The editor lists what is available as you type.

## What a script can use

|Name|Description|
|:--|:--|
|`request`|The call that arrived: `request.body` (the body, as text), `request.query` (the query parameters) and `request.json()` (the body, parsed as JSON).|
|`response`|What the script sends back. In asynchronous mode the caller has already had 202, so it is only logged.|
|`log.info()`, `log.warn()`, `log.error()`|Write a line to the call's log, shown in the Incoming Request Log.|
|`esp.apicall(service, method, params)`|Calls a Hornbill API, with the rights of the script's [security context](/esp-config/_inline/webhook-inbound-security-context).|
|`http_request(verb, url, body, headers)`|Calls another system. Returns `{ status, contentType, headers, data }`. Private network addresses are refused.|

## The APIs a script can call

`esp.apicall()` can only call the APIs allowed for inbound webhooks on your instance, and only documented, customer-facing APIs. No other API can be called, whatever rights the security context has.

## Example

```javascript
const event = request.json();
log.info("Received event", event.type, "from", request.query.source);
```

## Drafts and versions

Changes to the script are saved as a draft. The endpoint only runs the published version, so publish the draft to put changes live.
