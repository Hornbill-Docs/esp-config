# Inbound Webhook Mode

|Mode|What the caller gets|
|:--|:--|
|**Asynchronous**|202 straight away. The script runs afterwards, and its response is only logged.|
|**Synchronous**|The script's response. The caller waits for the script, or gets 504 if it takes too long.|

Use asynchronous unless the caller needs an answer from the script. Most senders only need to know the call arrived, and some give up or send the call again if the answer is slow.

Calls in either mode are recorded in the Incoming Request Log, with the script's log and response.
