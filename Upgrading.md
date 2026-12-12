Back up the data folder before every upgrade, see [Administration](Administration#backups). Until 1.0, read the release notes on the [releases page](https://github.com/Ex0danify/SkySpeak/releases) for breaking changes first.

## Docker Compose

```bash
git pull --ff-only
docker compose pull
docker compose up -d
```

`git pull` moves the image tag in `docker-compose.yml` to the latest release. If the file still has `build: .` instead of `image:`, there is no published image yet, so run `docker compose up -d --build` instead of the last two commands.

## Release package

Extract the new version into a new folder and copy `.env` and `data/` over from the old one. Start the new version, and keep the old folder until the new one runs.

## From source

```bash
git pull --ff-only
npm ci --ignore-scripts
npm --prefix web ci
npm run build
```

Then restart the process.

## From WebSpeak

SkySpeak was called WebSpeak up to version 0.11. The rename changed names that are stored or configured outside the code, and nothing is migrated.

- The environment variables are now called `SKYSPEAK_*` instead of `WEBSPEAK_*`. Rename them in `.env`. As long as only the old names are set, the gateway refuses to start and says so.
- The database is now `data/gateway.db` and the log `data/logs/gateway.log`. The gateway does not read `webspeak.db`, so it starts with an empty database. Set `SKYSPEAK_ADMIN_PASSWORD`, sign in and add your servers again. The old files can be deleted.
- The Docker Compose service is now called `skyspeak`. Run `docker compose down` before you pull, otherwise the old `webspeak` container keeps running and holds the port.
- The release package starts with `start-skyspeak.sh` or `start-skyspeak.cmd`.
- Browsers keep their data under new names, so guests start without their settings, favourites and remembered identities, and admins sign in again. A guest who wants to keep a TeamSpeak identity exports it under **Device identity options → Manage…** before the upgrade and imports it afterwards. Otherwise servers see them as a new user, and server groups tied to the old identity are gone.
