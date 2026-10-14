# Migration to 3.0

Watchparty 3.0, Director's Cut, supports Emby and Jellyfin and changes production configuration. Upgrading from 2.1.x requires environment edits before the new container can serve the application.

Keep your previous image and a complete backup until a real party works through the final public URL. For a 1.x installation, first follow the [1.x to 2.x migration guide](https://github.com/Oratorian/emby-watchparty/blob/v2.1.5/docs/Migration-HowTo.md), then return here. In that historical guide, replace `:latest` with a pinned 2.x image such as `:2.1.5`; once `:latest` moves to 3.x it no longer performs the intermediate 2.x upgrade.

## Before changing the deployment

1. Disable automatic image updates and record the running image tag and digest.
2. Record the effective environment, port mappings, networks, reverse-proxy route, and every host storage path privately.
3. Stop Watchparty and back up `.env`, the container or Compose definition, `config.json`, `data/`, `images/avatars/`, and any logs you need. Emby or Jellyfin can stay online.
4. Keep the old image and matching backup available for rollback.
5. Select an exact published 3.0 image. Examples elsewhere use `:3.0.0`; before that stable image is published, substitute the exact beta tag you intend to test. Do not assume `:latest` selects 3.0 during the beta period.

Do not create a new `config.json` over an existing one, delete avatar storage, or remove legacy files to make the migration look clean. Preserve the inputs the preflight needs to inspect.

## Rename the media-server variables

| Previous name | 3.0 name |
| --- | --- |
| `EMBY_SERVER_URL` | `MEDIA_SERVER_URL` |
| `JELLYFIN_SERVER_URL` | `MEDIA_SERVER_URL` |
| `EMBY_API_KEY` | `MEDIA_SERVER_API_KEY` |
| `JELLYFIN_API_KEY` | `MEDIA_SERVER_API_KEY` |

Keep the corresponding value and remove the old declaration. There is no compatibility alias. Even `EMBY_API_KEY=` with an empty value is a declared retired field and blocks startup. Check both `.env` and a Compose `environment:` block, or the fields in your appliance's app settings.

Select `MEDIA_SERVER_TYPE=emby` or `MEDIA_SERVER_TYPE=jellyfin` explicitly. It chooses the provider; the shared URL and API key must belong to that server. If the old environment carries values for both providers, choose the pair for the server you are actually deploying.

Guests do not need media-server accounts. The dedicated server API key is boot configuration; users who become hosts supply their own account credentials through the app.

## Complete the production settings

Production requires:

- `APP_ENV=production`.
- A stable `SESSION_SECRET` of at least 32 characters.
- `SESSION_COOKIE_SECURE=true` and an HTTPS browser URL.
- Explicit `CORS_ALLOWED_ORIGINS`, with no wildcard.
- A configured `MEDIA_SERVER_URL` and `MEDIA_SERVER_API_KEY`.
- `ENABLE_HLS_TOKEN_VALIDATION=true`.
- An explicit `BEHIND_PROXY=true` or `false`.
- Valid, nonempty `TRUSTED_PROXY_CIDRS` when `BEHIND_PROXY=true`.

`BEHIND_PROXY` is a new required production declaration. Behind a proxy, trusted CIDRs must identify its actual connecting address as Watchparty sees it. The public viewer's address is not the proxy peer. Do not copy a broad private-network CIDR without checking your topology.

For a direct deployment, declare `BEHIND_PROXY=false` and leave proxy trust empty. The supplied application process serves HTTP; normal production deployments therefore use a TLS terminator. See [Reverse Proxy](Reverse-Proxy) and [Configuration](Configuration).

### HLS validation moved out of the admin panel

If you turned off HLS token validation in 2.x, 3.0 reads that persisted value from `config.json`. Production then refuses to serve until you override it with:

```dotenv
ENABLE_HLS_TOKEN_VALIDATION=true
```

This is now a restart-required boot setting. You cannot repair it from the old admin toggle because that toggle no longer exists and the misconfigured app does not serve the admin panel.

### Session lifetime now follows its setting

`SESSION_EXPIRY` now controls the signed session cookie lifetime. Its default is `86400` seconds, rather than the old hardcoded 14 days. To retain that former lifetime, set:

```dotenv
SESSION_EXPIRY=1209600
```

Administrator sessions renew their idle timeout on use. Logging out still revokes the session.

## Run the read-only preflight

Update the service definition to the candidate 3.0 image and pull it before running preflight; the module does not exist in a 2.x image. Use the same environment, network, and mounts as the intended deployment:

```sh
docker compose pull emby-watchparty
docker compose run --rm --no-deps emby-watchparty \
  python -m backend.migration_preflight \
  --root /app --target production --deployment docker
```

| Report prefix | What to do |
| --- | --- |
| `ERROR` | Stop. An input could not be inspected or was invalid. |
| `REQUIRED ACTION` | Complete the named operator action before upgrading. |
| `INFO` | Review the effective setting or behavior change. |

Exit status `0` means inspection completed, not that every action is resolved or that a backup exists. Exit status `1` means inspection failed. Read the full report.

The module reads migration inputs without rewriting settings, moving malformed files, or printing secret values. On appliance platforms, run it as a temporary one-shot container or command override with the candidate app's environment and storage, and disable restart for that check. See your [deployment guide](Home#deployment-guides).

If you previously used an early 3.0 interactive setup build, copy settings that existed only in `data/bootstrap.json` into the environment before upgrading. That file and `data/setup-token` are no longer configuration sources and are cleaned up after a successful boot.

## Start and validate

After resolving the report, start only Watchparty:

```sh
docker compose up -d emby-watchparty
docker compose logs --tail=100 emby-watchparty
```

Check the public URL, including any `APP_PREFIX`:

```sh
curl -fsS https://watchparty.example.com/api/health
curl -fsS https://watchparty.example.com/api/ready
```

Liveness must return `ok`, rather than merely HTTP 200 with `setup_required`. Readiness must return HTTP 200 with `ready`. A `not_ready` response can identify unreachable media-server networking, a rejected API key, or unavailable storage.

Then create a real party and join from another browser profile or device. Test login/logout, library browsing, playback, pause/resume, forward and backward seeking, audio, subtitles, quality and version changes, late joining, and host/viewer reconnection. Confirm the media server uses hardware encoding for a test that actually needs a transcode. Restart Watchparty once, then create a new party and repeat readiness.

Active parties and their grants live in memory and do not survive a process restart. Persistent configuration and avatars do. Keep exactly one application worker.

## Scripts and third-party clients

The replaced media and host-authentication routes under `/api` have been removed. They return 404 rather than redirecting to v2. Response shapes changed too; update callers against the running instance's OpenAPI contract.

| Old operation | 3.0 operation |
| --- | --- |
| `GET /api/libraries` | `GET /api/v2/libraries` |
| `GET /api/items`, `POST /api/items/query` | `POST /api/v2/items/query` |
| `GET /api/search` | `GET /api/v2/items/search` |
| `GET /api/item/{id}` | `GET /api/v2/items/{id}` |
| `GET /api/item/{id}/streams` | `GET /api/v2/items/{id}/streams` |
| `GET /api/image/{id}` | `GET /api/v2/items/{id}/images/{image_type}` |
| `/api/auth/login`, `/logout`, `/status` | Corresponding routes under `/api/v2/auth` |
| `/api/playlists` | Corresponding routes under `/api/v2/playlists` |

Party, admin, avatar, health, readiness, version, quality, and HLS routes retain their existing route families. Add `APP_PREFIX` to every external URL. See [Developer Reference](Developer-Reference) for contracts and [Socket.IO API](SOCKET_API) for real-time clients.

## Source installations

Use Python 3.12.x and a fresh virtual environment, rather than upgrading the old environment in place. Keep the old environment available with your rollback copy. The hashed dependency lock is compiled for Python 3.12; Python 3.13 is outside the supported project range.

Build the frontend with a Node version accepted by `frontend/package.json` and `npm ci` before starting the backend. The Docker builder and CI use Node 24. Run `python -m backend.migration_preflight --deployment source` against the candidate checkout before normal startup.

Windows source installs remain a best-effort local-development convenience. Docker/Linux is the primary deployment path. See [Developer Reference](Developer-Reference) for commands.

## Rollback

1. Stop 3.0.
2. Restore the previous image reference and the complete matching environment/container configuration, networks, ports, `config.json`, data, and avatars from your backup.
3. Start the old version and verify its health and playback.

Changing the image alone does not restore data or settings that the candidate used. Do not point the old version at a partially restored installation. Keep the backup and old files until the migration has passed your playback checks.

The [source migration guide](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/docs/Migration-HowTo.md) contains the full boot-setting and API migration detail.
