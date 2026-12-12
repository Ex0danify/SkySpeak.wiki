The admin console is at `/admin` on the gateway. Its pages are **Dashboard**, **Gateway**, **Web**, **Users** and **Diagnostics**. A saved change applies to new connections, guests who are already connected keep the old settings until they reconnect.

## TeamSpeak servers

Add servers under **Gateway → TeamSpeak servers → Add server**. A server has a name, an address, a port and, if it needs one, a password. **Test connection** checks that the gateway can reach it. Guests see the servers by name, in the order of the list.

Guests never see the address or the password. That way you can offer a server on the LAN or on the same host without opening the gateway to those networks.

## Access mode

**Gateway → Which servers can guests join?** has two options.

- **Only the configured servers**: guests choose from the list.
- **Also allow other TeamSpeak servers**: guests can also type the address of a public TeamSpeak server. Private and reserved networks are blocked for typed addresses.

## Invite links

**Users → Managed invites** creates links for a server and, optionally, a channel. Each link expires after the number of hours you set and can be limited to a number of uses. You can revoke it at any time. The server password is never part of the link.

## WebRTC

Without WebRTC, voice runs over the WebSocket. That works on any network but adds latency. With WebRTC, voice takes a direct UDP path, and guests can share the audio of a tab or window. The gateway provides WebRTC itself and needs no separate media server.

1. Under **Gateway → WebRTC**, set the UDP port range while WebRTC is still off. The default is 40000–40099.
2. Open that range in the host firewall, and in the cloud provider's security group if there is one.
3. Turn on **Enable WebRTC** and save.

New connections then use WebRTC, and fall back to the WebSocket when the browser or the network can't. The port range is locked while WebRTC is on. To change it, turn WebRTC off, save, change the range and update the firewall. Public use needs HTTPS.

## Relays

A relay forwards a session's TeamSpeak traffic from another location. Use one when a TeamSpeak server refuses connections from the gateway's region, or when the direct path is unreliable. A relay is not a VPN. It only carries traffic of SkySpeak sessions, and guests still choose the server on the join page.

A relay is the same program, started with `SKYSPEAK_MODE=relay`. It has no web page and no admin console, and it only accepts sessions that present its token. Use a random token of at least 16 characters.

### Run a relay

With a release package on Linux:

```bash
export SKYSPEAK_MODE=relay
export SKYSPEAK_RELAY_TOKEN='replace-with-a-long-random-token'
export SKYSPEAK_RELAY_HOST='0.0.0.0'
export SKYSPEAK_RELAY_PORT='39087'
export SKYSPEAK_RELAY_ALLOW_PRIVATE='0'
./runtime/node ./dist/index.js
```

On Windows, set the same variables in PowerShell with `$env:SKYSPEAK_MODE = "relay"` and so on, then run `.\runtime\node.exe .\dist\index.js`.

With Docker, replace `<version>` with the release to run, such as the one in `docker-compose.yml`:

```bash
docker run -d --name skyspeak-relay --restart unless-stopped --network host \
  -e SKYSPEAK_MODE=relay \
  -e SKYSPEAK_RELAY_TOKEN='replace-with-a-long-random-token' \
  -e SKYSPEAK_RELAY_HOST='0.0.0.0' \
  -e SKYSPEAK_RELAY_PORT='39087' \
  -e SKYSPEAK_RELAY_ALLOW_PRIVATE='0' \
  ex0danify/skyspeak:<version>
```

Releases up to 0.11.0 have no published image. For those, run `docker build -t skyspeak .` in a clone of the repository first and use `skyspeak` as the image.

From source, run `npm ci --ignore-scripts` and `npm run build:gateway`, set the variables and start `node dist/index.js`.

Open the relay's UDP port, 39087 by default, on the relay host.

### Add it to the gateway

Under **Gateway → Relay server → Add relay node**, enter a display name, the relay's address such as `relay.example.com:39087` and its token, then save. The join page then lets guests choose between the direct connection and the relays, by their display names. The token is stored encrypted and never sent to a browser.

## Site texts and privacy link

**Web → Site identity** sets the site name and a welcome message for each language. An empty welcome message uses the built-in text. The **Privacy notice link** appears in the footer of the join page, see [Data and privacy](Data-and-privacy).

## Link previews

When a chat message contains a link, the gateway fetches a preview card for it. **Gateway → Link previews** sets the size limits for those fetches. How previews work is described in [Data and privacy](Data-and-privacy#link-previews).

## Identity security levels

The gateway creates new TeamSpeak identities for guests. **Gateway → Identity minting limits** sets the highest security level it creates, how many it computes in parallel and how many requests may wait. Higher levels and more parallel workers use more CPU. When a server requires a higher level than a guest's existing identity has, the guest's browser raises it, not the gateway.

## Sessions and connection records

**Users → Active sessions** lists the current browser connections, and **Terminate** ends one. **Users → User connection records** keeps past connections with how they ended and a summary of the audio path, which helps when a guest reports bad audio.

## Diagnostics and logs

**Diagnostics** shows system information and the **Event log**, and sets **Log retention**. It also offers two downloads:

- The **diagnostic bundle** is meant for a public bug report. Addresses, nicknames and host names are replaced by labels. Look through it before you post it.
- The **database backup** contains everything, including accounts and addresses. Keep it private.

## Backups

Stop the gateway and copy the data folder. `gateway.db` and `master.key` belong together, the key decrypts the server passwords and relay tokens stored in the database. To restore, stop the gateway and put both files back.

## Lost admin password

Run the reset command where the gateway runs:

```bash
docker compose exec skyspeak node dist/index.js reset-admin-password   # Docker Compose
./runtime/node dist/index.js reset-admin-password                      # release package, in its folder
npm run admin:reset-password                                            # from source
```

On Windows, the release package command is `.\runtime\node.exe dist\index.js reset-admin-password`. The command asks for a new password twice, at least 12 characters. It requires a change at the next sign-in and signs out every admin session. Add `--username <name>` to change the username as well.
