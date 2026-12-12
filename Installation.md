SkySpeak runs as one Node.js process. It serves the web app and holds the TeamSpeak connections of all guests. There are three ways to run it, and all of them read their settings from a `.env` file and keep their data in a `data/` folder.

| Method | Suited for | Needs |
| --- | --- | --- |
| Docker Compose | A server that runs SkySpeak permanently | Docker Engine with the Compose plugin, on x64 or arm64 |
| Release package | Running without installing Node.js | Windows x64 or Linux x64 |
| From source | Development | Node.js 22.5 or newer and Git |

## Docker Compose

The image is published on [Docker Hub](https://hub.docker.com/r/ex0danify/skyspeak) as `ex0danify/skyspeak`, for x64 and arm64. The `docker-compose.yml` in the repository pins the release it belongs to.

```bash
git clone --depth 1 https://github.com/Ex0danify/SkySpeak.git
cd SkySpeak
cp .env.example .env
mkdir data
```

Set `SKYSPEAK_ADMIN_PASSWORD` in `.env`, at least 12 characters, then start the container:

```bash
docker compose up -d
```

Releases up to 0.11.0 have no published image. Their `docker-compose.yml` has `build: .` instead of `image:`, and `docker compose up -d --build` builds the image from the repository.

Besides its exact version, each release is tagged with its minor version, such as `0.12`, which follows the patch releases, and with `latest`. Until 1.0 a new minor version can break the configuration and the database, so prefer a pinned version over `latest`.

The container uses host networking. That way it reaches a TeamSpeak server on the same host, and the WebRTC ports need no mapping. It runs as the user `SKYSPEAK_UID`:`SKYSPEAK_GID` from `.env` (1000 by default), which must be able to write to `data/`. `id -u` and `id -g` show your own ids.

```bash
docker compose ps
docker compose logs -f skyspeak
```

If the container keeps restarting, the log names the reason. The most common one is a fresh database without `SKYSPEAK_ADMIN_PASSWORD`.

## Release package

Download `skyspeak-v<version>-linux-x64.tar.gz` or `skyspeak-v<version>-windows-x64.zip` from the [releases page](https://github.com/Ex0danify/SkySpeak/releases/latest) and extract it into a folder of its own. The package contains the Node.js runtime and all dependencies.

Copy `.env.example` to `.env` in that folder, set `SKYSPEAK_ADMIN_PASSWORD`, and start it with `./start-skyspeak.sh` on Linux or `start-skyspeak.cmd` on Windows.

## From source

```bash
git clone https://github.com/Ex0danify/SkySpeak.git
cd SkySpeak
npm ci --ignore-scripts
npm --prefix web ci
npm run build
cp .env.example .env
```

Set `SKYSPEAK_ADMIN_PASSWORD` in `.env`, then start it with `npm start`.

## First sign-in

1. Open `http://<your-host>:3040/admin`. The port is `SKYSPEAK_PORT`.
2. Sign in with `SKYSPEAK_ADMIN_USERNAME` (`admin` by default) and `SKYSPEAK_ADMIN_PASSWORD`. The console asks for a new password of at least 12 characters right away.
3. Add your TeamSpeak servers under **Gateway → TeamSpeak servers**, see [Administration](Administration#teamspeak-servers).

The two admin variables only create the account on a fresh database. Changing them later has no effect, and you can empty `SKYSPEAK_ADMIN_PASSWORD` once you have signed in.

## HTTPS

Browsers only give a page access to the microphone over HTTPS, or on `localhost`. For anything beyond a local test, put SkySpeak behind a reverse proxy that terminates TLS and forwards both plain requests and WebSocket upgrades to port 3040. Set `SKYSPEAK_TRUST_PROXY=1` so the gateway takes the guest's address from `X-Forwarded-For`.

## Ports

| Port | Protocol | Used for |
| --- | --- | --- |
| 3040 | TCP | Web app, API and WebSocket (`SKYSPEAK_PORT`) |
| 40000–40099 | UDP | WebRTC, only when enabled. The range is set in the admin console |
| 39087 | UDP | Relay mode only (`SKYSPEAK_RELAY_PORT`) |

The gateway also needs to reach your TeamSpeak servers, on UDP 9987 unless they use another port.
