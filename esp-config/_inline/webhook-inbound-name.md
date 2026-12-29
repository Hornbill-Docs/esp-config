# Inbound Webhook Name

The name identifies the script, and is part of the address other systems call:

`https://<webhook host>/<instance>/<application>/<name>`

The page shows the full address, with a button to copy it.

- The name must be unique within its application.
- Renaming the script changes its address straight away, so every system that calls the old address must be updated.
- The name is not part of a published version. A rename takes effect on the live endpoint immediately, without publishing.
