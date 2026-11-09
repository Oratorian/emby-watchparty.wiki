# Deployment: Docker Compose

Run Watch Party alongside an existing Emby or Jellyfin server. The media server reads your media and performs any transcoding. Watch Party serves the browser app, coordinates the party, and proxies playback; it needs no GPU, media-library mount, or privileged container.

> Examples use `ghcr.io/oratorian/emby-watchparty:3.0.0`; use that pin only after the image is published. Before the final release, substitute an exact published 3.0 beta tag from the [container package versions](https://github.com/Oratorian/emby-watchparty/pkgs/container/emby-watchparty), or build `3.0-dev`. Beta images can be published without a GitHub Release. See [Home](Home) for release status.

## Before starting

Use a Docker host supported by the image: Linux `amd64` or `arm64`. The supplied container listens on `0.0.0.0:5000` and runs one worker. Keep its normal command and container-side port; change only the published host port if necessary.

Production requires a public HTTPS URL. A reverse proxy can terminate TLS and forward HTTP to the container. Restrict the published backend port to the proxy or private network. Configure [Reverse Proxy](Reverse-Proxy) before inviting viewers.

For an existing installation, follow [Migration to 3.0](Migration-to-3.0) first. Disable automatic updates, record the old image tag or digest and all networks/ports/mounts, and back up the full installation while it is stopped. Keep the previous image, Compose file, environment, `config.json`, data, avatars, and optional logs.

## Create the installation

For a fresh installation, create a private directory and prepare persistent storage
on the Docker host with the container stopped. This also repairs a zero-byte
`config.json` placeholder without changing a nonempty config:

```sh
mkdir -p data images/avatars logs
if [ -e config.json ] && [ ! -f config.json ]; then
  printf '%s\n' 'config.json must be a file; correct the host path before starting.' >&2
  exit 1
fi
if [ ! -e config.json ] || [ ! -s config.json ]; then
  printf '%s\n' '{}' > config.json
fi
```

`config.json` must be a writable **file containing valid JSON**, not an empty file or directory. Do not use `touch`: it creates a zero-byte file rather than `{}`. The guarded command initializes only a missing or zero-byte regular file. On an upgrade, retain every nonempty config and its settings. If Docker already created a directory at the config path, inspect and preserve its contents before correcting that specific path and recreating the container. Do not delete appdata to repair a mount mismatch.

Save this as `docker-compose.yml`, replacing the image tag as explained above:

```yaml
services:
  emby-watchparty:
    image: ghcr.io/oratorian/emby-watchparty:3.0.0
    container_name: emby-watchparty
    env_file:
      - .env
    environment:
      WATCH_PARTY_BIND: "0.0.0.0"
      WATCH_PARTY_PORT: "5000"
    ports:
      - "5000:5000"
    volumes:
      - ./data:/app/data
      - ./images/avatars:/app/images/avatars
      - ./config.json:/app/config.json
      - ./logs:/app/logs
    restart: unless-stopped
```

Save this as `.env`. Fill both blank secrets and replace every example address with your deployment's values:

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
SESSION_EXPIRY=86400
APP_PREFIX=
```

- Set `MEDIA_SERVER_TYPE` to `emby` or `jellyfin`. The URL must be reachable **from the container**, and the dedicated administrative API key must come from that same server. `localhost` inside the container means Watch Party itself. A name such as `http://emby:8096` works only when both services share a Docker network where that name resolves.
- Generate `SESSION_SECRET` once with `openssl rand -hex 32`, paste its output into the blank field, and retain it across updates. Production requires at least 32 characters.
- `CORS_ALLOWED_ORIGINS` lists the exact public origin, including scheme and any nondefault port, without a path. Production rejects `*`. For a subpath, use `APP_PREFIX=/watchparty` and keep the origin unchanged.
- Declare `BEHIND_PROXY` explicitly. This example has a TLS proxy, so it is `true`. Replace `192.0.2.20/32` with the proxy's actual connecting address as seen by Watch Party, or the narrowest network covering only your proxies. A host proxy may arrive through a Docker gateway; do not assume its peer address is loopback. Do not trust all private networks or `0.0.0.0/0`. See [Reverse Proxy](Reverse-Proxy).
- Production requires `SESSION_COOKIE_SECURE=true` and `ENABLE_HLS_TOKEN_VALIDATION=true`. Use the HTTPS URL in the browser; an HTTP upstream connection from the TLS proxy is fine. An ordinary HTTP LAN URL cannot sustain a production party session.

The retired variables `EMBY_SERVER_URL`, `EMBY_API_KEY`, `JELLYFIN_SERVER_URL`, and `JELLYFIN_API_KEY` are rejected in 3.0. Remove them from both `.env` and any service `environment:` entries. All boot-setting changes require container recreation. See [Configuration](Configuration) for the complete contract.

## Check before normal startup

Pull the selected published image, then run the read-only migration preflight with the candidate service's exact environment and mounts:

```sh
docker compose pull emby-watchparty
docker compose run --rm --no-deps emby-watchparty \
  python -m backend.migration_preflight \
  --root /app --target production --deployment docker
```

Stop for every `ERROR` or `REQUIRED ACTION`. An exit status of zero can still accompany a required action. Review `INFO` entries as context. The preflight checks the existing configuration without rewriting it. Do not bypass a blocked migration by replacing the old `config.json` with `{}`.

After resolving the report:

```sh
docker compose up -d emby-watchparty
docker compose logs --tail=100 emby-watchparty
```

## Verify the deployment

Query the HTTPS public URL, including `APP_PREFIX` if set:

```sh
curl -fsS https://watchparty.example.com/api/health
curl -fsS https://watchparty.example.com/api/ready
```

| Health response | Readiness response | Action |
| --- | --- | --- |
| `200`, `ok` | `200`, `ready` | Continue to playback checks. |
| `200`, `ok` | `503`, `not_ready` | Check media-server reachability, API-key validity, and writable storage. |
| `200`, `setup_required` | `503`, `setup_required` | Correct production settings named in container stderr. Normal routes fail closed with 503. |
| Connection failure | Connection failure | Check container startup, port mapping, DNS, and proxy routing. |

A healthy process alone does not prove playback is ready. Create a party through the final HTTPS URL, join from another device, and test playback, pause/resume, seeking, audio/subtitles, quality changes, and reconnecting. Restart once and repeat readiness. Jellyfin playback uses HLS; progressive files, Live TV, and SyncPlay are outside its supported path. See [User Guide](User-Guide) and [Troubleshooting](Troubleshooting).

## GPU passthrough for the media server

Apply these additions to your **Emby or Jellyfin service**, which runs FFmpeg. Keep Watch Party as configured above. Its backend requests streams from the selected provider and proxies the result; it does not launch a local FFmpeg transcoder. See [Hardware Requirements: hardware acceleration](Hardware-Requirements#hardware-acceleration) for codec support and verification.

### Intel Quick Sync and AMD VAAPI

On the Docker host, identify the actual devices and groups:

```sh
ls -l /dev/dri
getent group render
getent group video
```

Merge this fragment into the existing media-server service, replacing the two group variables with the numeric groups that own its device nodes. `media-server` is a placeholder for your existing `emby` or `jellyfin` service; keep that service's own image, media mounts, and persistent configuration:

```yaml
services:
  media-server:
    devices:
      - /dev/dri:/dev/dri
    group_add:
      - "${RENDER_GID}"
      - "${VIDEO_GID}"
```

The GPU must be supported by the host driver and the media-server image. A visible device without read/write permission is insufficient. For an image that uses its own user-management variables, such as Emby's `GIDLIST`, include the required device-group IDs there as well. Do not copy another host's fixed `109`, `107`, or `44` values.

Select Intel QSV or the appropriate VAAPI backend in the media server's transcoding settings. AMD on Linux normally uses VAAPI. Follow the provider's [Emby Linux guidance](https://emby.media/support/articles/Hardware-Acceleration-Overview.html) or [Jellyfin hardware guidance](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/) for the driver and codec combination.

### NVIDIA NVENC and NVDEC

Install a supported NVIDIA host driver and configure [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) for Docker first. Confirm the host sees the GPU with `nvidia-smi`. Merge this into the media-server service:

```yaml
services:
  media-server:
    environment:
      NVIDIA_DRIVER_CAPABILITIES: compute,video,utility
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
```

For a specific GPU, replace `count: 1` with `device_ids: ["GPU-REPLACE-WITH-ACTUAL-UUID"]`; never set both. Obtain the UUID with `nvidia-smi -L`. The `video` capability supplies the video-codec libraries; `nvidia-smi` alone does not prove NVENC works. These reservations are supported by [Docker Compose's GPU configuration](https://docs.docker.com/compose/how-tos/gpu-support/).

Enable the NVIDIA encoder/decoder in Emby or Jellyfin, then force a real video transcode by selecting a lower quality. Inspect that server's playback dashboard and FFmpeg log for a hardware encoder such as `h264_qsv`, `h264_vaapi`, or `h264_nvenc`. Also verify subtitles and tone mapping on representative content; CPU work can remain even with GPU encoding enabled. An ordinary stream copy will not exercise the encoder.

## Persistence, updates, and rollback

| Container path | Preserve |
| --- | --- |
| `/app/data` | Application databases, including avatar identity and recovery metadata. |
| `/app/images/avatars` | Uploaded avatar files. |
| `/app/config.json` | Runtime admin settings. |
| `/app/logs` | Optional file logs when enabled. |

The first three mounts are required and must be writable. Record their exact host paths before recreating the container. Back up database files with the application stopped, or use a consistent snapshot.

For each update, record the running image digest, back up all configuration and storage, pull the candidate, rerun preflight, and recreate only Watch Party. Keep the old version until the complete playback acceptance succeeds.

Rollback restores **the previous image and its complete matching configuration and storage backup**, including `.env`, Compose/network/port settings, `config.json`, data, and avatars. Stop the candidate before restoring. Changing the image alone is not a data rollback. Keep the old backup and legacy files.

Environment files, `docker inspect`, and rendered `docker compose config` output can expose secrets. Share only redacted configuration and relevant log messages.
