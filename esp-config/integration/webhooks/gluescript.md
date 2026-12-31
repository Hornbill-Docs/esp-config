---
layout: article-toc
---
# GlueScript Reference

GlueScript is Hornbill's runtime environment for code that you write yourself. You write a short script in standard JavaScript, and Hornbill runs it for you, safely and securely, with nothing to install or host.

A GlueScript runs each time an [inbound webhook](/esp-config/integration/webhooks/inbound-webhooks) accepts a call from another system. This article explains what GlueScript is for, how it keeps your instance safe, and everything a script can use.

## Why it's called GlueScript

GlueScript is the glue between systems. When something happens in another system, that system can tell Hornbill about it by calling a webhook. But it sends its own data, in its own format, and knows nothing about Hornbill's APIs. Something has to sit between the two, read what arrived, decide what it means, and make the right API calls. That is the job of a GlueScript.

A typical script does some or all of these things:

- Reads the call, and picks out the values that matter
- Decides what to do, or that there is nothing to do
- Asks another system for more information
- Calls a Hornbill API, for example to create a task, post to an activity stream or start a runbook
- Answers the caller

For example, this complete script starts a runbook when a monitoring system reports a critical alert:

```javascript
const alert = request.json();

if (alert.severity === "critical")
    esp.apicall("automation", "runbookRun", { name: "critical-alert" });
else
    log.info("Nothing to do for severity", alert.severity);
```

Glue works best in small amounts. Keep a script to connecting things, and leave longer processes to the runbooks and other Hornbill features it starts.

## Designed for code you write

GlueScript was designed specifically to run code written by customers. A script can do what it needs to connect systems, and is kept away from everything else:

- **Every call is isolated.** Each run has its own process and a new JavaScript environment, which end with the script. One run can't see the data of another, and a script that fails doesn't affect other calls.
- **Callers are checked first.** You choose how a caller proves it is allowed to call, and a call that fails the checks is refused before your script runs.
- **Rights are limited.** A script has only the rights of the security context you choose for it, on your own instance. It never has the rights of whoever made the call.
- **Only approved APIs can be called.** A script can call only the [Hornbill APIs](#esp) made available to GlueScript, whatever rights its security context has.
- **There is nothing else to reach.** A script has no access to files, other processes, environment variables or the database. It can call other systems over HTTP, but only at public addresses, and the certificates of `https://` servers are checked.
- **Resources are limited.** Each run has [limits](#limits) on its time, memory and work, so a mistake such as an endless loop is stopped.
- **Every accepted call is recorded.** The request, the response, what the script logged and what it used are all in the Incoming Request Log.

Some things are still up to you. Give a script a security context with only the rights it needs, check the values it receives before you use them, and don't write passwords or tokens to the log.

## The environment

- **Plain, modern JavaScript.** GlueScript is standard JavaScript (ES2023), run by the QuickJS engine. It is not FlowCode, and FlowCode functions and libraries are not available.
- **A module, run from top to bottom.** There is no function to define or export. Because the script is a JavaScript module, it always runs in strict mode, so declare every variable with `const` or `let`, and `await` works at the top level.
- **A new environment for every call.** Nothing is kept from one call to the next.
- **The script ends when everything it started has finished,** including timers and promises. The response is taken then.
- **`return` doesn't work at the top level.** To stop early, put your code in a function.
- **An uncaught error fails the call.** So does a rejected promise that nothing handles. The call's status becomes `failed`, the error is written to the log, and a synchronous caller gets `500`, even if the script had already set a response. To send a different status, catch the error and set the response yourself.
- **The built-in objects can't be changed.** `request`, `response`, `log`, `esp` and the functions below are frozen. Don't use their names for your own variables, because yours would hide the built-in one.

## Globals

These are all the names a GlueScript can use, besides the standard JavaScript built-ins such as `JSON`, `Math`, `Date`, `Promise`, `Map` and `RegExp`.

|Name|What it is|
|:--|:--|
|[`request`](#request)|The incoming call|
|[`response`](#response)|What is sent back to the caller|
|[`log`](#log)|Writes to the call's processing log|
|[`console`](#console)|Also writes to the processing log|
|[`esp`](#esp)|Calls Hornbill APIs|
|[`http_request()`](#httprequest)|Calls another system over HTTP|
|[`http_request_async()`](#calling-several-things-at-once)|The same, returning a promise|
|[`setTimeout()`, `setInterval()`, `clearTimeout()`, `clearInterval()`](#timers)|Timers|
|[`btoa()`, `atob()`, `atob2()`, `md5()`](#encoding-helpers)|Base64 and MD5|

## request

The incoming call. It is read only.

|Member|Type|Contains|
|:--|:--|:--|
|`request.id`|string|The ID of this call, a UUID that is unique across all instances. It is the same if the call is run again, so use it to avoid doing the same thing twice.|
|`request.runId`|string|The ID of this run of the call, also a UUID. It is different each time the call is run.|
|`request.application`|string|The application in the URL, or `system`.|
|`request.name`|string|The name of the webhook script.|
|`request.method`|string|`POST`, `PUT`, `PATCH` or `GET`.|
|`request.path`|string|The URL path, without the query string.|
|`request.queryString`|string|The query string as it was sent, without the `?`. Empty if there isn't one.|
|`request.query`|object|The query string, decoded, as an object. A name that is repeated has an array of values.|
|`request.headers`|object|All the headers, with lower-case names. If a header is sent more than once, only the last value is kept.|
|`request.header(name)`|function|One header, with its name in any case, or `undefined` if it wasn't sent.|
|`request.body`|string|The body as text.|
|`request.json()`|function|The body parsed as JSON. It throws an error if the body isn't valid JSON.|
|`request.remoteAddr`|string|The caller's IP address.|

### Reading headers

```javascript
const event = request.header("X-GitHub-Event");          // any case
const type = request.headers["content-type"];            // lower case only
if (request.header("X-Signature") === undefined)
    log.warn("No signature header");
```

### Reading the query string

For a call to `.../orders?id=42&tag=a&tag=b`:

```javascript
request.queryString;   // "id=42&tag=a&tag=b"
request.query.id;      // "42", always a string
request.query.tag;     // ["a", "b"]
request.query.missing; // undefined
```

### Reading the body

```javascript
const order = request.json();      // throws if the body isn't JSON
log.info("Order", order.id, "from", request.remoteAddr);
```

The body is handled as text, so a binary body, such as an uploaded file, may not arrive intact. A form post isn't decoded for you:

```javascript
const form = {};
request.body.split("&").forEach(function (pair) {
    const i = pair.indexOf("=");
    const decode = s => decodeURIComponent(s.replace(/\+/g, " "));
    if (i > 0)
        form[decode(pair.substring(0, i))] = decode(pair.substring(i + 1));
});
```

## response

What a synchronous caller receives. In asynchronous mode the caller has already had `202`, so the response is only logged. If the script doesn't set a response, it is `200` with an empty body.

|Member|Does|
|:--|:--|
|`response.status(code)`|Sets the HTTP status, from 100 to 599.|
|`response.header(name, value)`|Sets a header. Setting it again replaces it.|
|`response.send(body)`|Sets the body: text, an `ArrayBuffer` or typed array, or an object, which is sent as JSON.|
|`response.json(value)`|Sets a JSON body, and sets `Content-Type` to `application/json` if you haven't set it.|

Each member returns `response`, so calls can be chained:

```javascript
response.status(201).header("X-Order", "42").json({ ok: true });
```

```javascript
response.header("Content-Type", "text/plain").send("Thank you");
```

- Nothing is sent until the script ends, and the last body you set is used.
- Set a `Content-Type` yourself when you send text.
- Header values can't contain line breaks, and an invalid status or header name throws an error.
- Connection headers, such as `Content-Length` and `Transfer-Encoding`, are set for you, and your values are ignored.
- `Set-Cookie`, `Access-Control-*` and other headers that would affect a browser beyond this response are not sent, and the log says so.
- The caller also gets an `X-Webhook-Call-Id` header with the ID of the call (`request.id`).

## log

Writes a line to the call's processing log, which you can see in the Incoming Request Log.

|Member|Level|
|:--|:--|
|`log.debug(...values)`|DEBUG|
|`log.info(...values)`|INFO|
|`log.warn(...values)`|WARN|
|`log.error(...values)`|ERROR|

Each takes any number of values, separated by spaces in the log. Objects are written as JSON, and an `Error` is written with where it happened.

```javascript
log.info("Received", request.method, "from", request.remoteAddr);
log.debug(request.query);
try {
    risky();
} catch (e) {
    log.error("Could not do it:", e);
}
```

Each line starts with the UTC time and the time since the run started, for example `2026-12-25 02:49:10Z +236.187ms INFO Received POST from 203.0.113.10`. The log of a run stops at 256 KB.

Don't log passwords, tokens or personal data, because administrators can read the log.

## console

`console.log()`, `console.info()`, `console.warn()`, `console.debug()` and `console.error()` write to the same processing log as `log`. `console.log()` and `console.info()` write at the INFO level. `console.clear()` does nothing.

Prefer `log`: it writes objects as JSON and errors with where they happened.

## esp

### esp.apicall(service, method, params)

Calls a Hornbill API and returns the API's output parameters as an object. `params` is optional.

```javascript
const run = esp.apicall("automation", "runbookRun", { name: "my-runbook" });
log.info("Started runbook", run.runbookId);
```

A GlueScript can only call these APIs. Any other API is refused, whatever rights the script has.

|Service|Method|Does|The script needs|
|:--|:--|:--|:--|
|`utility`|`hmac256`|Calculates an HMAC SHA-256, for checking signatures|Nothing: it works with no user|
|`activity`|`postMessage`|Posts to an activity stream|The "Can post activity message" right|
|`task`|`taskCreate2`|Creates a task|The rights to create and manage tasks|
|`automation`|`runbookRun`|Runs a runbook|The "Can spawn business process" right|

Hornbill maintains this list, and only customer-facing APIs can be in it. It can differ between instances. Service and method names are case sensitive.

- The call has the rights of the script's security context (the account it runs as, or no user), on your own instance only.
- It throws an `Error` with the API's message if the call fails or is refused. Use `try`/`catch` to carry on after an error.
- If there is no answer at all, the call is sent once more, so in rare cases a change could be made twice.

### esp.apicallAsync(service, method, params)

The same as `esp.apicall()`, but returns a promise of the result. See [Calling several things at once](#calling-several-things-at-once).

## http_request

`http_request(verb, url, body, headers)` calls another system and returns its answer. `body` and `headers` are optional.

```javascript
const result = http_request("POST", "https://api.example.com/orders", { reference: "A-42" }, {
    "Authorization": "Bearer replace-with-your-token"
});

if (result.status !== 201)
    throw new Error("The order was not created: " + result.status);

log.info("Created order", result.data.id);
```

|Argument|Value|
|:--|:--|
|`verb`|`GET`, `HEAD`, `POST`, `PUT`, `PATCH`, `DELETE` or `OPTIONS`|
|`url`|A full `http://` or `https://` URL. Encode values you add to it with `encodeURIComponent()`.|
|`body`|Text, an `ArrayBuffer` or typed array, or an object. An object is sent as JSON, or as a form if you set `Content-Type` to `application/x-www-form-urlencoded`.|
|`headers`|An object of header names and values.|

The result is an object:

|Member|Contains|
|:--|:--|
|`status`|The HTTP status, as a number|
|`contentType`|The `Content-Type` of the answer, or an empty string|
|`headers`|The headers, as an object with lower-case names|
|`data`|The answer: parsed JSON if the answer is JSON, text, or an `ArrayBuffer` for anything else. Not set if the answer is empty.|

- **A `404` or `500` is not an error.** Check `status` yourself. `http_request()` only throws if there is no answer, for example if the server can't be reached.
- **Only public addresses can be called.** Private, local and link-local addresses, such as `10.x.x.x` and `localhost`, are refused, and so are URLs with an IPv6 address.
- **Hornbill addresses are refused,** and so are Hornbill API keys and sessions in the headers. Use `esp.apicall()` instead.
- **Certificates are checked.** An `https://` server needs a valid certificate from a public authority. Use a host name, not an IP address.
- **Redirects are not followed.** You get the `3xx` status, with the new address in `result.headers.location`.
- **Nothing is retried,** and cookies are not kept between calls.
- `Host`, `Content-Length` and connection headers can't be set.
- The answer can be up to 16 MB, and the call fails if the server sends nothing for 30 seconds.
- The host and status of each call are written to the log. The path and query string are not, as they may hold secrets.

**Never build the URL from values in the call without checking them.** Otherwise a caller could choose where your script sends its data.

## Calling several things at once

`esp.apicallAsync()` and `http_request_async()` take the same arguments as `esp.apicall()` and `http_request()`, and have the same rules. They return a promise, so calls that don't depend on each other can run at the same time:

```javascript
const [customer, stock] = await Promise.all([
    http_request_async("GET", "https://api.example.com/customers/42"),
    http_request_async("GET", "https://api.example.com/stock/A-42")
]);
log.info(customer.status, stock.status);
```

Up to 8 calls run at once, and others wait their turn. If 1,000 are already waiting, another call fails. Always use `await`, or handle the error with `catch()`.

## Timers

`setTimeout(fn, delay, ...args)`, `setInterval(fn, delay, ...args)`, `clearTimeout(id)` and `clearInterval(id)` work as they do in a browser. The delay is in milliseconds.

```javascript
const id = setInterval(function () { log.info("Still working"); }, 1000);
// ...
clearInterval(id);
```

The script waits for its timers, so clear an interval when you have finished with it.

## Encoding helpers

|Function|Does|
|:--|:--|
|`btoa(data)`|Encodes text or binary data as base64|
|`atob(text)`|Decodes base64 to text|
|`atob2(text)`|Decodes base64 to a `Uint8Array`. Use it for binary data.|
|`md5(data)`|The MD5 checksum, in lower-case hex. Not suitable for security.|

```javascript
const encoded = btoa("user:password");   // "dXNlcjpwYXNzd29yZA=="
const text = atob(encoded);              // "user:password"
const bytes = atob2(encoded);            // Uint8Array
const sum = md5(request.body);
```

Give `btoa()` and `md5()` plain ASCII text or binary data. Other characters may be cut short.

## What isn't available

|Not available|Instead|
|:--|:--|
|`import` and `require()`|Put everything in the one script. `require()` exists but always throws an error.|
|`fetch()` and `XMLHttpRequest`|`http_request()`|
|Files, processes and environment variables|Nothing|
|`Intl`, and `toLocaleString()` on numbers and dates|Format values yourself, and use the UTC methods of `Date`, such as `toISOString()`.|
|Node.js modules, including `crypto` and `Buffer`|`utility::hmac256` for signatures, `atob2()` for binary data|
|FlowCode functions and libraries|Nothing|

## Limits

|Limit|Value|
|:--|:--|
|Request body|1 MB|
|Longest run|10 seconds less than the setting `system.webhook.inbound.claimTimeoutSeconds`, 290 seconds by default. Then the script is stopped and the call fails.|
|Work of a script|1,000 million VM ticks, a count of function calls, loops and branches|
|Memory of a script|256 MB|
|Wait for a synchronous response|10 seconds, set by `system.webhook.inbound.syncTimeoutSeconds`. The script carries on after that.|
|Processing log|256 KB for each run|
|Asynchronous calls|8 at once, and up to 1,000 waiting|
|`http_request()` answer|16 MB, and 30 seconds with nothing received|

The processing log of each run ends with a `--- metrics ---` block that shows how much of each limit the run used.

## A complete example

Handle a GitHub push event, and answer the caller:

```javascript
function handle() {
    if (request.header("X-GitHub-Event") !== "push") {
        log.info("Ignored event", request.header("X-GitHub-Event"));
        response.status(204).send();
        return;
    }

    const push = request.json();
    log.info("Push to", push.repository.full_name, "by", push.pusher.name);

    esp.apicall("automation", "runbookRun", { name: "on-github-push" });
    response.json({ received: request.id });
}

handle();
```
