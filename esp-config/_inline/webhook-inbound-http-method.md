# Inbound Webhook HTTP Method

The HTTP method the sending system uses to call the webhook: POST, PUT, PATCH or GET. Most senders use POST.

Calls using any other method are refused with 405, and the script doesn't run. Choose **Any** only if the sender uses more than one method.

A GET call has no body, so for a GET webhook everything the script needs must be in the address or the headers.
