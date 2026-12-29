# Inbound Webhook Expression

An optional check of each call, before the script runs. If the expression isn't true for a call, the call is refused with 403 and the script doesn't run. Use it to accept only calls you expect, such as calls from the sender's addresses.

The expression is checked after the caller has been checked by [who can call the webhook](https://docs.hornbill.com/esp-config/_inline/webhook-inbound-authentication).

The editor lists the identifiers and functions as you type.

## Identifiers

|Identifier|Description|
|:--|:--|
|`method`|The HTTP method of the call, such as POST.|
|`path`|The path of the address that was called.|
|`queryString`|The query string of the address, without the `?`.|
|`remoteAddr`|The caller's IP address.|
|`contentType`|The Content-Type of the call.|
|`contentLength`|The size of the body, in bytes.|
|`application`|The application the script belongs to.|
|`name`|The name of the script.|

## Functions

|Function|Description|
|:--|:--|
|`header(name)`|The value of a request header.|
|`query(name)`|The value of a query parameter.|
|`contains(value, a, ...)`|True if the value equals any of the others. It doesn't look for part of the text.|

## Examples

|Expression|Accepts|
|:--|:--|
|`method = 'POST' AND remoteAddr LIKE '140.82.%'`|POST calls from addresses starting 140.82.|
|`header('X-Test-Token') = 'abc'`|Calls with that header value|
|`contains(query('source'), 'crm', 'erp')`|Calls with the query parameter `source` set to `crm` or `erp`|
