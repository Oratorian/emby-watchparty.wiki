# Deployment: TrueNAS SCALE

This guide uses the Linux TrueNAS Docker Apps system and an existing Emby or Jellyfin server. Watch Party serves and proxies the party; GPU access and transcoding configuration belong to the separate media-server app.

> Examples use `ghcr.io/oratorian/emby-watchparty:3.0.0`; use that pin only after the image is published. Before the final release, substitute an exact published 3.0 beta tag from the [container package versions](https://github.com/Oratorian/emby-watchparty/pkgs/container/emby-watchparty), or build `3.0-dev`. See [Home](Home) for release status.

## Choose the correct Apps workflow

**24.10 Electric Eel introduced the Docker Apps backend**, replacing the Kubernetes backend used by 24.04. It did not start with 25.04. This guide targets the Docker-based workflow in 24.10 and later; it does not provide a Kubernetes manifest for older releases. Confirm the workflow supported by your installed version before importing anything. See the [24.10 release notes](https://www.truenas.com/docs/scale/24.10/gettingstarted/scalereleasenotes/) and current [Custom Apps documentation](https://apps.truenas.com/managing-apps/installing-custom-apps/).

Upgrading TrueNAS itself is separate from migrating Watch Party. Follow the platform's current upgrade guidance; do not assume that historical automatic Kubernetes migration remains available.

## Prepare persistent datasets

Create dedicated app storage before opening the installer. Replace `POOL` below with your actual pool/dataset path:

| Host path example | Container path |
| --- | --- |
| `/mnt/POOL/emby-watchparty/data` | `/app/data` |
| `/mnt/POOL/emby-watchparty/images/avatars` | `/app/images/avatars` |
| `/mnt/POOL/emby-watchparty/config.json` | `/app/config.json` |
| `/mnt/POOL/emby-watchparty/logs` | `/app/logs`, optional |

The first three mounts are required and writable. `config.json` must be a **file containing valid JSON**. With the container stopped, initialize it with `{}` only if it is missing or a zero-byte regular file; use the [guarded preparation command](Deployment-Docker-Compose#create-the-installation) at the actual dataset path. Do not use `touch` or accept a directory at the config path. For an upgrade, preserve every nonempty config and stored setting. Correct a mount mismatch before recreating the container without deleting appdata. Confirm dataset permissions match the container's actual running user; do not assume another app's UID/GID applies.

## Install via YAML

Use the project's [TrueNAS Custom App manifest](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/deploy/truenas/custom-app.yml) as a starting point. It wraps the common Compose service with TrueNAS host paths; it is not a catalog app.

1. In the Docker Apps interface, open **Apps > Discover Apps > Install via YAML**, following the labels shown by your installed version. Current TrueNAS documentation describes a Compose YAML editor for this workflow.
2. Give the app a distinct name and paste an edited copy of the manifest.
3. Replace every `/mnt/POOL` path. Pin the candidate image as described above. Keep `WATCH_PARTY_BIND=0.0.0.0`, `WATCH_PARTY_PORT=5000`, the normal one-worker command, and the container target port `5000`. Change only the published host port if it conflicts with another service.
4. Fill `MEDIA_SERVER_TYPE=emby` or `jellyfin`, `MEDIA_SERVER_URL`, and `MEDIA_SERVER_API_KEY`. The URL must resolve and connect from this app; a catalog app name is not automatically a shared Docker DNS name. Use a reachable host address when the apps do not share a network.
5. Set `APP_ENV=production`, a stable `SESSION_SECRET` of at least 32 characters, `SESSION_COOKIE_SECURE=true`, an explicit `CORS_ALLOWED_ORIGINS` public HTTPS origin, and `ENABLE_HLS_TOKEN_VALIDATION=true`.
6. Uncomment and explicitly set `BEHIND_PROXY`. A TLS reverse proxy means `true`; provide `TRUSTED_PROXY_CIDRS` containing only its actual connecting addresses or narrow dedicated proxy network. Do not trust the entire private address space. Configure [Reverse Proxy](Reverse-Proxy), including WebSockets and any `APP_PREFIX`.

The generated manifest leaves secrets blank and comments out topology-dependent settings; it must be edited before production use. Replace existing keys rather than adding duplicate YAML keys. Remove retired `EMBY_SERVER_URL`, `EMBY_API_KEY`, `JELLYFIN_SERVER_URL`, and `JELLYFIN_API_KEY` entries. See [Configuration](Configuration).

Point any app portal/tile at the **final HTTPS URL**, not the backend's HTTP host port. Restrict that backend port to the proxy or private network. Do not grant Watch Party a GPU, privileged mode, or media-library mounts.

## Run the read-only preflight

Before a 2.x upgrade, disable automatic updates, save the old YAML/image digest/environment/network/port mappings, and snapshot or back up all mapped datasets with Watch Party stopped. Follow [Migration to 3.0](Migration-to-3.0).

Before normal candidate startup, temporarily add these settings under the Watch Party service:

```yaml
command: ["python", "-m", "backend.migration_preflight", "--root", "/app", "--target", "production", "--deployment", "docker"]
restart: "no"
```

Keep the exact candidate image, environment, and mounts. If editing the existing app is awkward, use a temporary Custom App copy with a unique name and no conflicting published port or fixed `container_name`. The preflight needs storage and environment, not a public listening port.

Deploy the preflight and inspect its logs. Stop for every `ERROR` or `REQUIRED ACTION`, even with exit status zero. `INFO` is context. After resolving all actions, remove the command override, restore `restart: unless-stopped`, and deploy the normal app.

Check `/api/health` and `/api/ready` through the final public URL, including any prefix. `setup_required` means production configuration is incomplete; normal routes intentionally return 503. Health `ok` with readiness `not_ready` can indicate media-server connectivity, rejected API credentials, or writable-storage problems. Complete the two-device playback and restart checks in [Docker Compose](Deployment-Docker-Compose#verify-the-deployment).

## GPU passthrough to the media-server app

The following changes are for **Emby or Jellyfin**, not Watch Party. Keep the media server's own library and configuration mounts. See [Hardware Requirements: hardware acceleration](Hardware-Requirements#hardware-acceleration).

### Intel Quick Sync and AMD VAAPI

Verify the TrueNAS host exposes `/dev/dri`, and identify the actual `render`/`video` groups and ownership with `ls -l /dev/dri` and `getent group render` / `getent group video`. In a YAML Custom App, merge this into the media-server service, replacing the group placeholders with those numeric IDs:

```yaml
services:
  media-server:
    devices:
      - /dev/dri:/dev/dri
    group_add:
      - "REPLACE_WITH_RENDER_GID"
      - "REPLACE_WITH_VIDEO_GID"
```

`media-server` is a placeholder for the existing Emby/Jellyfin service. A device belongs under `devices`, not as a media-storage bind mount. If the chosen image uses its own runtime-user variables, configure those supplementary groups too. For a catalog-installed media server, use that app's supported GPU allocation controls instead of editing generated platform files.

### NVIDIA NVENC/NVDEC

Use the driver and GPU allocation workflow supported by your TrueNAS release. Confirm `nvidia-smi -L` identifies the GPU on the host. For a media-server YAML Custom App on a host with the NVIDIA Docker runtime configured, use:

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
              device_ids: ["GPU-REPLACE-WITH-ACTUAL-UUID"]
              capabilities: [gpu]
```

Use the actual UUID; do not combine `device_ids` with `count`. A container's `nvidia-smi` working does not prove video-codec libraries are available, which is why `video` is included. Follow the platform's supported driver setup rather than installing arbitrary packages into the appliance OS. See [Docker's GPU reservation documentation](https://docs.docker.com/compose/how-tos/gpu-support/).

Restart Emby/Jellyfin, select its appropriate hardware encoder in transcoding settings, and deliberately start a video transcode by lowering quality. Check the **media server's** dashboard and FFmpeg logs for `h264_qsv`, `h264_vaapi`, or `h264_nvenc`; a stream copy does not test encoding. Test subtitle burn-in and tone mapping on your own content. Driver/codec support and real workload determine capacity.

## Update and rollback

For every update, retain the prior YAML, environment, image digest, and a consistent snapshot or backup of each host-path dataset. Rerun preflight with the candidate before accepting it.

Rollback restores **all** of those: stop the candidate, restore its previous app configuration and image, and restore the matching host-path data/config/avatar backup. An Apps UI rollback or a changed image tag is not a replacement for restoring separately managed host-path datasets. Keep legacy configuration and data; do not delete them after migration.

Saved YAML, environment fields, and container inspection can reveal secrets. Share only redacted configuration and relevant logs. See [Troubleshooting](Troubleshooting) for application diagnosis.
