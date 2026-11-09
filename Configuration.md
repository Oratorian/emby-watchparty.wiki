# Configuration

Watchparty 3.0 has two kinds of settings: boot settings supplied through the environment, and runtime settings saved in `config.json` through the admin panel. There is no first-run setup form. Complete the environment before starting a production instance.

Upgrading from 2.x? Read [Migration to 3.0](Migration-to-3.0) before changing your container.

## Production settings

This example assumes an HTTPS reverse proxy. Replace the example addresses and fill the two blank secrets:

```dotenv
APP_ENV=production
MEDIA_SERVER_TYPE=emby
MEDIA_SERVER_URL=http://192.0.2.10:8096
MEDIA_SERVER_API_KEY=
SESSION_SECRET=
SESSION_COOKIE_SECURE=true
CORS_ALLOWED_ORIGINS=https://watchparty.example.com
ENABLE_HLS_TOKEN_VALIDATION=true
BEHIND_PROXY=true
TRUSTED_PROXY_CIDRS=192.0.2.20/32
```

The `192.0.2.*` addresses are placeholders. Set the server URL to an address reachable from Watchparty, and the trusted proxy address to the actual connecting peer seen by the application. A proxy on the Docker host can arrive through a bridge gateway instead of loopback.

Generate `SESSION_SECRET` once, for example with `openssl rand -hex 32`, and retain it across updates. Use a dedicated administrative API key issued by the selected media server. Keep both values outside tracked files and support reports.

Production requires HTTPS for browser sessions, even on a LAN. The connection from a TLS reverse proxy to Watchparty can remain HTTP. For local plain-HTTP development, see [Developer Reference](Developer-Reference).

## Boot settings reference

Every boot-setting change requires restarting a source process or recreating its container.

| Variable | What to set |
| --- | --- |
| `APP_ENV` | `production` for deployments; `development` for local development. |
| `MEDIA_SERVER_TYPE` | Explicitly select `emby` or `jellyfin`. The code default is `emby`; the server is not auto-detected. |
| `MEDIA_SERVER_URL` | HTTP(S) URL reachable from Watchparty. Container `localhost` means the Watchparty container itself. |
| `MEDIA_SERVER_API_KEY` | Dedicated administrative API key for that server; required in production. |
| `SESSION_SECRET` | Stable signing secret, at least 32 characters in production. Changing it invalidates existing cookies. |
| `SESSION_COOKIE_SECURE` | `true` in production. Secure cookies require the viewer's browser to use HTTPS. |
| `CORS_ALLOWED_ORIGINS` | Comma-separated public origins, including scheme and any nondefault port, without paths. Production rejects `*`. |
| `BEHIND_PROXY` | Declare `true` or `false` in production. `true` requires a nonempty trusted-proxy CIDR list in every environment. |
| `TRUSTED_PROXY_CIDRS` | Comma-separated CIDRs for actual proxy peers. Use the narrowest networks that cover them. Leave empty for a direct deployment. |
| `ENABLE_HLS_TOKEN_VALIDATION` | `true` in production. This is a boot setting, no longer an admin-panel toggle. |
| `WATCH_PARTY_BIND` | Supplied containers use `0.0.0.0`; keep that container-side value. |
| `WATCH_PARTY_PORT` | Supplied containers use `5000`; change the published host port instead. |
| `APP_PREFIX` | Empty for a dedicated hostname, or a slash-prefixed path such as `/watchparty`. The proxy must preserve it. |
| `SESSION_EXPIRY` | Session-cookie lifetime in seconds, default `86400`. Use `1209600` for the former 14-day cookie lifetime. |

For Jellyfin, change the provider and supply its URL and key:

```dotenv
MEDIA_SERVER_TYPE=jellyfin
MEDIA_SERVER_URL=http://jellyfin:8096
MEDIA_SERVER_API_KEY=
```

The hostname `jellyfin` works only on a network where it resolves. Changing providers requires a restart. Jellyfin support uses HLS; progressive/direct-file playback, Live TV, and Jellyfin SyncPlay are outside the supported path.

`EMBY_SERVER_URL`, `EMBY_API_KEY`, `JELLYFIN_SERVER_URL`, and `JELLYFIN_API_KEY` were retired. A declared old name causes a startup error, even if its value is empty or the new name is also present. Rename and remove it wherever it is declared.

## Where values come from

Boot settings resolve in this order:

1. Process or container environment.
2. The installation's `.env` file.
3. The old persisted `ENABLE_HLS_TOKEN_VALIDATION` value, for that setting only.
4. Code defaults.

Compose uses its project `.env` for interpolation; it does not automatically inject every line into the container. The supplied project example maps variables through `environment:`. The wiki's [Compose example](Deployment-Docker-Compose) uses `env_file:`. A service `environment:` entry overrides `env_file:`, including an empty value.

Check both locations when an edit seems ineffective. On Unraid, CasaOS, Portainer, and TrueNAS, edit the corresponding container or app environment fields. Recreate the container after a boot-setting change; `docker restart` does not replace a container's environment.

## Runtime settings and the admin panel

Open `/admin`, including any `APP_PREFIX`. Log in with a media-server administrator account. A party host whose account is an administrator can also open the in-party admin panel without a separate login.

| Admin section | Settings and behavior |
| --- | --- |
| Auth | `REQUIRE_LOGIN`, default `false`. When enabled, party creation requires media-server credentials and makes the creator the host. Guests can still join that party. |
| Playback | `FORCE_TRANSCODE`, default `false`; `BINGE_WATCH_ENABLED`, default `false`; countdown, default 4 seconds. Enabling binge support makes the room control available; it does not enable auto-advance for every existing party. |
| Quality | `ENABLED_QUALITY_OPTIONS` controls exposed resolutions and bitrates. A viewer's selected quality can change whether the media server copies or encodes video. |
| Logging | File and console levels, file path, format, rotation size, and file logging. Persist `/app/logs` if you need file logs across container recreation. |
| Security | Party-size cap, HLS token expiry, rate-limit enablement and individual action limits. `MAX_USERS_PER_PARTY=0` means no configured cap, not unlimited hardware capacity. |
| Session | Static-session enablement and ID. These do not make active room state survive an application restart. |
| Late Join Vote | Vote enablement, timeout, and retry cooldown. Defaults are enabled, 20 seconds, and 30 seconds. |

The default rate limits are:

| Setting | Default |
| --- | --- |
| `RATE_LIMIT_PARTY_CREATION` | `5 per hour` |
| `RATE_LIMIT_API_CALLS` | `1000 per minute` |
| `RATE_LIMIT_LOGIN` | `10 per 15 minutes` |
| `RATE_LIMIT_AVATAR_RECOVERY` | `10 per hour` |
| `RATE_LIMIT_CHAT` | `5 per 3 seconds` |
| `RATE_LIMIT_SOCKET_CONNECTIONS` | `30 per minute` |

Invalid rate-limit specifications are rejected without replacing or saving the previous value. Rate-limit feedback names the blocked action and provides a retry delay. Behind a proxy, correct [forwarded-client configuration](Reverse-Proxy#trusted-proxy-addresses) is needed to prevent unrelated viewers sharing the proxy's bucket.

Boot values cannot be changed through the runtime configuration API. In particular, a production installation that inherited disabled HLS token validation must set `ENABLE_HLS_TOKEN_VALIDATION=true` in its environment and restart.

## Persistence and process model

Preserve writable `/app/config.json`, `/app/data`, and `/app/images/avatars`. The config mount must be a file containing valid JSON; a zero-byte file made by `touch` is not valid JSON. With the container stopped, the [guarded preparation command](Deployment-Docker-Compose#create-the-installation) can initialize a missing or zero-byte file with `{}`. Preserve every nonempty existing config rather than replacing it. A directory at the config path must be corrected before recreating the container; do not delete appdata to repair it.

Run one Watchparty worker and one application instance for a deployment. Parties, administrator sessions, HLS grants, and rate-limit buckets are process-local. Multiple workers or independent replicas do not share that state. A restart ends active parties; stable signing secrets preserve cookie signing identity, not room memory.

## Startup errors and readiness

Invalid boot configuration leaves a diagnostic process running:

| Probe | Invalid configuration | Normal application |
| --- | --- | --- |
| `/api/health` | HTTP 200, `setup_required` | HTTP 200, `ok` |
| `/api/ready` | HTTP 503, `setup_required` | HTTP 200, `ready`, or HTTP 503, `not_ready` |
| Other routes | HTTP 503 | Normal application behavior |

Add `APP_PREFIX` to both probe URLs. Read the invalid field names in container stderr, correct the environment, and recreate the container. There is no setup page that can repair those values.

Normal readiness checks configuration, writable avatar storage, media-server reachability, and acceptance of the API key. Liveness deliberately does not contact the media server. See [Troubleshooting](Troubleshooting).

## Source references

- [Deployment schema and generated artifacts](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/deploy/schema.json)
- [Generated environment reference](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/docs/deployment/environment.md)
- [Boot validation and runtime defaults](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/src/config.py)
