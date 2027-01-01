# Proposal

## Why

Alerts exist, but people only see them if they look at the page. Whoever is responsible for a job should be told where they already are: in Slack, in Discord, by email, or through a webhook of their own.

This change builds on `alert-on-failed-runs`, which has to be built and archived first.

## What Changes

- **Channels:** an admin says where messages can go. The address and the passwords of a channel are encrypted, and nobody can read them back.
- **Routes:** they say which alerts go to which channel, for example everything critical in `production` to the channel of the team on call.
- **Two messages for each alert:** one when it opens, and one when it's over. If Slack is down, the server tries again for a day.
- **Who was told:** each alert shows where its messages went, and what went wrong.
- **Trying it out:** an admin can send a test message, and learns at once whether it got through.
- **Muting a job:** during maintenance, its alerts open as usual, but nobody is told. If something is still wrong afterwards, the message goes out then.

**Left out for now:**

- **Reminders, and telling someone else if nobody reacts.** Whoever needs that can connect a tool for on-call teams through a webhook.
- **Other services,** such as Microsoft Teams. Until they're there, a webhook is the way.
- **Texts of one's own.** All messages look the same.
- **Changing a route.** People add the new one and delete the old one.

## Capabilities

### New Capabilities

- `notification`: tells people about alerts, and lets admins say how

### Modified Capabilities

- `ui`: pages for channels and routes, the messages about an alert, and muting a job

## Impact

- **Code:** `jobplane-server` gets the module `notification`. It needs a library for email and one for calling webhooks safely.
- **APIs:** nine new operations for people, `listChannels`, `createChannel`, `updateChannel`, `deleteChannel`, `testChannel`, `listRoutes`, `createRoute`, `deleteRoute` and `listDeliveries`. A job can also be muted with `updateJob`. What a webhook receives becomes something that others rely on, so it's written down next to the API contracts.
- **Database:** three new tables, and one more column for the settings of a job.
- **Whoever runs it** has to set a key for the encryption, or the server doesn't start. The server also has to be able to reach Slack, Discord or the mail server.
