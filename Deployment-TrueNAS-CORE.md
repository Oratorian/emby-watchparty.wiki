# Deployment: TrueNAS CORE

TrueNAS CORE is FreeBSD-based. The official Watch Party image targets **Linux** `amd64` and `arm64`; it cannot run natively in a CORE jail. Keep CORE as storage and run Watch Party on a separate Linux Docker host, or in an appropriate Linux VM. An Emby/Jellyfin server can be elsewhere on the network.

> Examples use `ghcr.io/oratorian/emby-watchparty:3.0.0`; use that pin only after the image is published. Before the final release, substitute an exact published 3.0 beta tag from the [container package versions](https://github.com/Oratorian/emby-watchparty/pkgs/container/emby-watchparty), or build `3.0-dev`. See [Home](Home) for release status.

## Choose where to run the Linux container

**A separate supported Linux Docker host** gives Watch Party an ordinary container environment while CORE continues to manage storage. It does not need the media library mounted locally: it requests playback from the configured media server.

**An existing Linux VM** can also run Docker Compose. If considering CORE's built-in virtualization, check the installed release's support status first. The [CORE 13.3 UI documentation](https://www.truenas.com/docs/core/13.3/uireference/printview/) marks virtual machines, jails, and plugins obsolete and unsupported for community users. Do not treat this page as a recommendation to add a new production workload to an unsupported VM feature.

Migrating the NAS to the Linux TrueNAS line is another option, but is a separate storage/platform change. Follow TrueNAS's current migration guidance and backups before doing so. The [TrueNAS SCALE deployment](Deployment-TrueNAS-SCALE) then covers Watch Party's Docker Apps setup.

## Configure Watch Party on the Linux host or VM

Follow [Docker Compose](Deployment-Docker-Compose) on the Linux machine, keeping the container's `0.0.0.0:5000` bind and one-worker command. Change only its published host port. Keep app databases on storage suitable for SQLite and provide all three writable mounts:

| Container path | Storage |
| --- | --- |
| `/app/data` | Persistent application data and databases |
| `/app/images/avatars` | Persistent uploaded avatars |
| `/app/config.json` | Writable file containing valid JSON |
| `/app/logs` | Optional persistent file logs |

With the container stopped, create `config.json` containing `{}` only if it is missing or a zero-byte regular file, using the [guarded preparation command](Deployment-Docker-Compose#create-the-installation) on the Linux Docker host. Preserve every nonempty config during migration; an empty file made with `touch` is invalid JSON. Correct a file/directory mount mismatch before recreating the container without deleting appdata. Do not assume that backing up the NAS pool captures configuration or virtual disks on a separate Linux host.

Set `MEDIA_SERVER_TYPE=emby` or `jellyfin`, a `MEDIA_SERVER_URL` reachable from the Linux container, and the dedicated administrative `MEDIA_SERVER_API_KEY` from that same provider. A CORE jail's address or an external media-server host can be used if reachable; `localhost` refers to Watch Party's own container. Remove retired provider-specific URL/key environment names.

Production requires `APP_ENV=production`, a stable `SESSION_SECRET` of at least 32 characters, `SESSION_COOKIE_SECURE=true`, explicit public `CORS_ALLOWED_ORIGINS`, and `ENABLE_HLS_TOKEN_VALIDATION=true`. Generate the signing secret once with `openssl rand -hex 32` and keep it across updates.

Put a TLS reverse proxy in front and explicitly set `BEHIND_PROXY=true`, with `TRUSTED_PROXY_CIDRS` restricted to its actual connecting addresses as seen inside Watch Party. Do not trust all private networks. Preserve any configured `APP_PREFIX` through the proxy, and use the final HTTPS URL in the browser. See [Configuration](Configuration) and [Reverse Proxy](Reverse-Proxy).

## Place GPU access with the media server

Watch Party does not run a local FFmpeg transcoder, so passing a GPU to its VM or container does not accelerate playback. The **Emby or Jellyfin host/container** owns the decoder, encoder, device drivers, and transcoding settings.

If that provider runs in a Linux VM and hardware acceleration is needed, passthrough must reach **that VM**, followed by device/runtime access inside **that provider's container**. Hardware isolation, IOMMU, and platform support determine whether this is feasible; not every integrated GPU can be assigned safely to a guest. Alternatively, run the provider on a separate supported GPU-capable Linux host and point Watch Party at it.

Apply the practical Intel/AMD `/dev/dri` and NVIDIA runtime/device examples in [Docker Compose](Deployment-Docker-Compose#gpu-passthrough-for-the-media-server) on the Linux media-server host. See [Hardware Requirements: hardware acceleration](Hardware-Requirements#hardware-acceleration). Verify an actual transcode in the provider's dashboard and FFmpeg logs; do not infer FreeBSD codec support or fixed viewer capacity from the NAS CPU model.

## Migration, acceptance, and rollback

Disable automatic updates and back up the previous image/digest, full environment and deployment configuration, `config.json`, databases, avatars, and optional logs with the application stopped. Preserve VM disk/network configuration as appropriate. Follow [Migration to 3.0](Migration-to-3.0).

On the Linux Docker host, run the read-only preflight with the exact candidate service environment and mounts:

```sh
docker compose run --rm --no-deps emby-watchparty \
  python -m backend.migration_preflight \
  --root /app --target production --deployment docker
```

Resolve every `ERROR` and `REQUIRED ACTION`, even if the process exits zero, before normal candidate startup.

Check `/api/health` and `/api/ready` under the configured public prefix. Health alone can be `200` while setup is required or readiness is `503`. Correct the named production settings, media-server connectivity/API credentials, or writable storage as indicated. Then test playback from two devices, pause/seek, available tracks and quality, reconnecting, and readiness after a restart.

Rollback restores the previous Linux container image **and** its matching environment, configuration, network/port/mount settings, and complete application-data backup. A CORE boot-environment rollback alone does not restore a separate Linux application's data. Stop the candidate before restoring; keep the old files and legacy storage. See [Troubleshooting](Troubleshooting) if acceptance fails.
