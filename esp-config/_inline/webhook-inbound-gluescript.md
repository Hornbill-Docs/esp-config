# GlueScript

A GlueScript is the JavaScript an inbound webhook runs for each call it accepts. It runs from top to bottom, with no function to call it, and the editor lists what is available as you type.

|Use|To|
|:--|:--|
|`request`|Read the call: `request.header(name)`, `request.headers`, `request.query`, `request.body`, `request.json()` and more|
|`response`|Set what a synchronous caller gets: `response.status()`, `.header()`, `.send()` and `.json()`|
|`log`, `console`|Write to the call's log, shown in the Incoming Request Log|
|`esp.apicall()`|Call one of the Hornbill APIs allowed for inbound webhooks|
|`http_request()`|Call another system on the internet|

```javascript
const event = request.json();
log.info("Event", request.header("X-GitHub-Event"), "from", request.remoteAddr);
response.status(200).json({ received: true });
```

Changes are saved as a draft. Publish the draft to put them live.

For everything a GlueScript can use, with examples, see the [GlueScript Reference](https://docs.hornbill.com/esp-config/integration/webhooks/gluescript).
