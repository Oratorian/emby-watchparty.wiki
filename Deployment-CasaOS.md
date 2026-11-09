# Deployment: CasaOS

Import the project's [CasaOS Compose manifest](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/deploy/casaos/docker-compose.yml). It adds CasaOS app metadata and host paths around the same Watch Party service used by [Docker Compose](Deployment-Docker-Compose). This is a custom import; the manifest does not establish an AppStore listing.

> Examples use `ghcr.io/oratorian/emby-watchparty:3.0.0`; use that pin only after the image is published. Before the final release, substitute an exact published 3.0 beta tag from the [container package versions](https://github.com/Oratorian/emby-watchparty/pkgs/container/emby-watchparty), or build `3.0-dev`. See [Home](Home) for release status.

## Prepare storage and configuration

Choose a persistent app directory, normally `/DATA/AppData/emby-watchparty`, or edit every manifest host path consistently. Create:

| Host path beneath the app directory | Container path |
| --- | --- |
| `data/` | `/app/data`, required and writable |
| `images/avatars/` | `/app/images/avatars`, required and writable |
| `config.json` | `/app/config.json`, required writable file |
| `logs/` | `/app/logs`, optional |

With the container stopped, create `config.json` containing `{}` only if it is missing or a zero-byte regular file. Use the [guarded preparation command](Deployment-Docker-Compose#create-the-installation) at the actual app-directory host path. Do not create an empty file with `touch`, and do not allow the config path to become a directory. Correct a file/directory mismatch before recreating the container. An upgrade must retain every nonempty config, data, and avatars; do not delete appdata to repair a mount.

Keep the supplied `WATCH_PARTY_BIND=0.0.0.0`, `WATCH_PARTY_PORT=5000`, container target port `5000`, and one-worker command. Change only CasaOS's published host port if another service occupies it.

## Edit the imported manifest

Pin the selected published image. Before normal startup, fill these settings in the app's Compose/environment editor:

| Setting | Required production value |
| --- | --- |
| `APP_ENV` | `production` |
| `MEDIA_SERVER_TYPE` | `emby` or `jellyfin` |
| `MEDIA_SERVER_URL` | Media-server HTTP(S) URL reachable from this container |
| `MEDIA_SERVER_API_KEY` | Dedicated administrative API key issued by the selected server |
| `SESSION_SECRET` | Stable secret, at least 32 characters; generate once with `openssl rand -hex 32` |
| `SESSION_COOKIE_SECURE` | `true` |
| `CORS_ALLOWED_ORIGINS` | Exact public HTTPS origin, without a path or `*` |
| `ENABLE_HLS_TOKEN_VALIDATION` | `true` |
| `BEHIND_PROXY` | Explicit `true` for the TLS reverse proxy |
| `TRUSTED_PROXY_CIDRS` | Actual proxy peer addresses as seen by Watch Party, using narrow CIDRs |

The manifest intentionally leaves secrets blank and comments out `SESSION_COOKIE_SECURE` and `BEHIND_PROXY`. Uncomment and set them; do not leave placeholder values or duplicate keys. All boot-setting changes require container recreation. See [Configuration](Configuration).

Remove retired `EMBY_SERVER_URL`, `EMBY_API_KEY`, `JELLYFIN_SERVER_URL`, and `JELLYFIN_API_KEY` entries when migrating. A service name such as `http://emby:8096` works only if both containers share a network that resolves it. Otherwise use a reachable host address; `localhost` means Watch Party itself.

## Use HTTPS for the tile and browser

Set up a TLS reverse proxy using [Reverse Proxy](Reverse-Proxy). Limit the backend port to the proxy or private network. Use the public HTTPS address for the CasaOS tile rather than the generated manifest's default HTTP launcher. If using `/watchparty`, set `APP_PREFIX=/watchparty` and make the proxy preserve it; the CORS origin still contains no path.

Production rejects insecure cookies and wildcard origins. An HTTP browser session cannot use the secure production cookie even if the container starts successfully. Use only actual proxy source CIDRs, not a universal private-network range.

## Run preflight before startup

For an upgrade, disable automatic updates and follow [Migration to 3.0](Migration-to-3.0). Save the previous installed Compose, exact image tag/digest, environment values, networks/ports, and all mapped storage. Back up the data while Watch Party is stopped.

Use a temporary duplicate of the candidate app with identical environment and mounts. Give it a unique name, remove conflicting published ports/fixed `container_name`, and replace its normal command and restart policy with:

```yaml
command: ["python", "-m", "backend.migration_preflight", "--root", "/app", "--target", "production", "--deployment", "docker"]
restart: "no"
```

The preflight is read-only. Read its logs and stop for every `ERROR` or `REQUIRED ACTION`, even with a zero exit status. If CasaOS cannot safely express the override, use a secured copy of the installed Compose through supported host access; keep secrets out of command arguments.

After resolving all actions, remove the override, restore `restart: unless-stopped`, and start the normal app. Check `/api/health` and `/api/ready` at the final HTTPS URL, including any prefix. Health can return `200 setup_required` while readiness and normal routes return 503. Readiness `503 not_ready` can indicate media-server connectivity, API-key, or writable-storage issues. Complete the two-device playback and restart checks in [Docker Compose](Deployment-Docker-Compose#verify-the-deployment).

## GPU ownership and rollback

GPU passthrough is configured on the existing **Emby/Jellyfin container**, which runs FFmpeg. Do not add GPU devices, a media-library mount, or privileged mode to Watch Party. Use the Intel/AMD device-group and NVIDIA runtime examples in [Docker Compose](Deployment-Docker-Compose#gpu-passthrough-for-the-media-server), and [Hardware Requirements](Hardware-Requirements#hardware-acceleration).

For updates, retain the old installed Compose, environment, image digest, and full host-path backup. Rerun preflight on the candidate. CasaOS rollback is manual: stop the candidate and restore **all** of those together, including `config.json`, data, and avatars. A previous image alone does not restore appdata. Keep legacy files.

The manifest provides no protected secret primitive: host/CasaOS administrators can read saved environment values. Share only redacted configuration and relevant logs, never raw environment or container inspection. See [Troubleshooting](Troubleshooting).
