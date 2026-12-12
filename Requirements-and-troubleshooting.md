## Requirements

| Area | Requirement |
| --- | --- |
| Gateway host | Docker on x64 or arm64, a Windows x64 or Linux x64 machine for the release package, or Node.js 22.5 or newer |
| TeamSpeak | The gateway host must reach the TeamSpeak server, on UDP 9987 unless it uses another port. TeamSpeak 3 and TeamSpeak 6 servers both work, the protocol is detected automatically |
| IPv6 | Supported. The host or container needs routed IPv6. Write literal addresses as `[2001:db8::1]:9987` |
| Browser | A current Chrome or Edge. The microphone and audio sharing need HTTPS. Sharing audio works on desktop browsers only and needs WebRTC on the gateway |
| Load | One gateway accepts up to 100 browser sessions at a time |

## Troubleshooting

**The gateway doesn't start, or the container keeps restarting.** The log names the reason (`docker compose logs skyspeak` with Docker). Usually a variable is missing from `.env`, or the database is fresh and `SKYSPEAK_ADMIN_PASSWORD` is empty. A message saying the `WEBSPEAK_*` variables are now called `SKYSPEAK_*` means an old `.env`, see [Upgrading](Upgrading#from-webspeak).

**The microphone isn't available.** The page is not served over HTTPS, or the browser has blocked microphone access for the site.

**Voice works, but with a noticeable delay, although WebRTC is on.** The WebRTC port range is probably closed, and guests fall back to the WebSocket. Open the range in the firewall and in the cloud security group, see [Administration](Administration#webrtc).

**"This identity is already used by another active connection."** An identity can only be connected once at a time. Choose another identity for the second connection.

**After a ban, no guest can connect any more.** Every guest reaches the TeamSpeak server from the gateway's address. A ban from the native TeamSpeak client bans the identity and that address, so it locks out all guests. Delete the entry with the gateway's IP address from the server's ban list and keep the identity entry. A ban from SkySpeak's member menu only bans the identity.

**Reporting a bug.** Download the diagnostic bundle under **Diagnostics**, look through it, and attach it to an [issue](https://github.com/Ex0danify/SkySpeak/issues).
