Whoever runs a gateway decides what it keeps, and is the one who has to tell guests about it. This page lists what the gateway stores, to help you write that notice. It is not legal advice. Under **Web → Site identity** you can set a **Privacy notice link**, which guests then see in the footer of the join page.

## What is stored

| Where | What | Why | Kept |
| --- | --- | --- | --- |
| Connection records (database) | Nickname, the guest's IP address, target server and relay, start, end and duration, how it ended, a summary of the audio path (packet counts, longest gaps, ICE connection type and round trip) and the browser's user agent | Show who connected, and find out why a connection failed or sounded bad | 30 days and 10,000 records by default |
| Event log (database) | Session start and end with nickname, IP address and server. Admin sign-ins with the IP address, a failed one also with the user name that was tried. Changes to settings, servers and invites with the admin's IP address | Audit trail and security | 90 days and 5,000 events by default |
| Log file `data/logs/gateway.log` | Operating messages with nickname, IP address, server, TeamSpeak client ids and error details | Troubleshooting | 30 days by default, at most 10 MB per file, the current file and the three before it. The same lines go to standard output, where your container runtime applies its own rules |
| Cookie `skyspeak_visitor_number` | A number for the "visitor #N" line on the join page | Cosmetic | One year |
| The guest's browser | Nickname, language, theme, audio devices and screen-share settings, TeamSpeak identities, favourites and recent servers, whether link previews are on | Convenience. It stays on the guest's device, and **Clear local data** on the join page removes it | Until cleared |

Retention for the connection records, the event log and the log files is set under **Diagnostics → Log retention**. A smaller limit applies at once.

Audio is relayed live and never recorded. Chat messages are passed on without being saved. A guest's identity is used to connect and is not stored by the gateway. The TeamSpeak server sees the nickname and identity the guest uses and the address of the gateway, not the guest's IP address.

The cookie is not needed for voice to work. In some places, for example under the EU's ePrivacy rules, a cookie like that needs the visitor's consent. Ask your legal advisor whether that applies to you.

## Link previews

When a chat message contains a web link, the gateway opens that address itself and sends the guest a card with the title and description, or the picture. The guest's browser never contacts the linked site. The site sees the address of the gateway and the user agent `SkySpeak-LinkPreview`.

The gateway only opens public addresses on ports 80 and 443. It reads pages as text, never runs anything it fetched, and passes on a picture only after checking its file type. An SVG is passed on only without scripts or external references. What it fetched stays in memory for up to an hour and is gone when the gateway restarts. Nothing is written to disk.

The size limits are set under **Gateway → Link previews**. A saved change applies to the next preview. Each guest can turn previews off with the link button in the chat header.

## Files that leave the gateway

Two files leave the gateway on request, both from **Diagnostics**.

- The **diagnostic bundle** is meant for a public bug report. Addresses, nicknames, user names, TeamSpeak client ids and host names are replaced by labels, and sessions name the browser (for example "Firefox 140") instead of the full user agent. The labels are pseudonyms, not anonymisation, so look through the bundle before you post it.
- The **database backup** holds everything above and the account data. Keep it private and never attach it to an issue.
