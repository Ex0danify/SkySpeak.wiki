Settings live in two places. The `.env` file holds what the process needs before it can serve anything. Everything else is set in the admin console and stored in the database.

## The .env file

Copy `.env.example` to `.env`. It lists every variable with its default value. SkySpeak has no built-in defaults and refuses to start when a variable is missing. An empty value is fine where `.env.example` leaves it empty. A variable set in the environment overrides the one in `.env`.

| Variable | Default | Meaning |
| --- | --- | --- |
| `SKYSPEAK_MODE` | `gateway` | `gateway`, or `relay` for a [relay node](Administration#relays) |
| `SKYSPEAK_ADMIN_USERNAME` | `admin` | Name of the admin account created on a fresh database |
| `SKYSPEAK_ADMIN_PASSWORD` | empty | Its first password, at least 12 characters. Required on a fresh database |
| `SKYSPEAK_HOST` | empty | Address to listen on. Empty listens on all interfaces |
| `SKYSPEAK_PORT` | `3040` | Port of the web app, the API and the WebSocket |
| `SKYSPEAK_DATA_DIR` | `./data` | Folder for the database, the master key and the logs. With Docker, the host folder that is mounted into the container |
| `SKYSPEAK_TRUST_PROXY` | `0` | `1` behind a reverse proxy that sets `X-Forwarded-For` |
| `SKYSPEAK_SCREEN_SHARE_ICE_SERVERS` | empty | STUN and TURN servers for screen sharing, see below |
| `SKYSPEAK_TS_CLIENT_VERSION_PROFILE` | `ts3` | The client version the gateway reports to TeamSpeak: `ts3` (3.6.2) or `ts6` (6.0.0-beta5) |
| `SKYSPEAK_TS_CLIENT_VERSION_OVERRIDE` | empty | Another build to report, as `version\|platform\|sign` |
| `SKYSPEAK_RELAY_TOKEN` | empty | Relay mode only: the token gateways must present |
| `SKYSPEAK_RELAY_HOST` | `0.0.0.0` | Relay mode only: address to listen on |
| `SKYSPEAK_RELAY_PORT` | `39087` | Relay mode only: UDP port to listen on |
| `SKYSPEAK_RELAY_ALLOW_PRIVATE` | `0` | Relay mode only: `1` lets the relay connect to private addresses |
| `SKYSPEAK_UID`, `SKYSPEAK_GID` | `1000` | Docker Compose only: the user the container runs as |

### Screen sharing servers

Screen sharing runs peer to peer between the guests, the gateway only passes the negotiation on. To find a direct path it uses TeamSpeak's public STUN servers. If guests sit behind networks that block direct connections, add a TURN server you are allowed to use. The value is a JSON array, for example:

```json
[{"urls":"stun:turn.teamspeak.com:3478"},{"urls":"turns:turn.example.com:5349","username":"<username>","credential":"<credential>"}]
```

With a TURN server configured, the video may go through it. It never goes through the gateway.

## The admin console

TeamSpeak servers and their passwords, the access mode, invite links, WebRTC, relays, link previews, identity limits, the site texts and log retention are set in the admin console at `/admin`. A saved change applies to new connections. See [Administration](Administration).
