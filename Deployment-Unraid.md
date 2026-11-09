# Deployment: Unraid

Run Watch Party as a Docker container and connect it to an existing Emby or Jellyfin server. Watch Party needs network access and persistent appdata. GPU passthrough belongs to the **media-server container**, which runs FFmpeg; the setup is covered below.

> The separate `emby-watchparty-3` template follows stable `:3`; use it only after a stable 3.x image is published. Before that release, substitute an exact published 3.0 beta tag from the [container package versions](https://github.com/Oratorian/emby-watchparty/pkgs/container/emby-watchparty), or build `3.0-dev`. The retained `emby-watchparty` template follows `:2`. See [Home](Home) for release status.

## Configure the Watch Party container

Use the Docker container editor or the separate **emby-watchparty-3** Community Applications template. The maintainer manages [Unraid templates in a separate repository](https://github.com/Oratorian/unraid-templates). The 2.x template remains available as **emby-watchparty**; its catalog image is pinned to `:2`. An installed user template can retain `:latest`, so explicitly change that saved Repository to `:2` before the next major release. Check every field rather than applying an old 2.x template unchanged.

| Field | Setting |
| --- | --- |
| Name | `emby-watchparty-3` |
| Repository | `ghcr.io/oratorian/emby-watchparty:3`, subject to the release note above |
| Network | Bridge or an appropriate existing custom network |
| Port | Host `5001` by default to container `5000`, TCP; change the host port if needed |
| Container bind | `WATCH_PARTY_BIND=0.0.0.0` |
| Container port | `WATCH_PARTY_PORT=5000` |
| Public HTTPS Web UI | Your public HTTPS URL, including any prefix; the template supplies Unraid's launcher through its Web UI label |

Keep the supplied one-worker command. Do not assign a GPU, `/dev/dri`, media-library mount, or privileged mode to Watch Party.

Add these environment variables. Example addresses must be replaced:

| Variable | Value |
| --- | --- |
| `APP_ENV` | `production` |
| `MEDIA_SERVER_TYPE` | `emby` or `jellyfin` |
| `MEDIA_SERVER_URL` | URL reachable from Watch Party, such as `http://192.0.2.10:8096` |
| `MEDIA_SERVER_API_KEY` | Dedicated administrative API key issued by that server |
| `SESSION_SECRET` | Stable secret of at least 32 characters; generate once with `openssl rand -hex 32` |
| `SESSION_COOKIE_SECURE` | `true` |
| `CORS_ALLOWED_ORIGINS` | Exact public origin, such as `https://watchparty.example.com`; no path or wildcard |
| `ENABLE_HLS_TOKEN_VALIDATION` | `true` |
| `BEHIND_PROXY` | Explicit `true` when a reverse proxy terminates connections |
| `TRUSTED_PROXY_CIDRS` | Actual proxy peer addresses as seen by Watch Party, using narrow CIDRs, required when behind a proxy |
| `SESSION_EXPIRY` | `86400`, or your chosen session lifetime in seconds |
| `APP_PREFIX` | Empty at the domain root; `/watchparty` only when actually serving that subpath |

Production needs TLS in front of the HTTP container. Restrict its published port to the proxy or private network and configure [Reverse Proxy](Reverse-Proxy). Do not use the Unraid HTTP tile URL for a production party session. Do not copy an entire private-network range into `TRUSTED_PROXY_CIDRS`; a Docker proxy may connect from a bridge address rather than its public IP.

A service name such as `http://emby:8096` works only on a shared network with container-name resolution. Otherwise use the media server's reachable host address. `localhost` means the Watch Party container itself.

Remove retired `EMBY_SERVER_URL`, `EMBY_API_KEY`, `JELLYFIN_SERVER_URL`, and `JELLYFIN_API_KEY` entries from the template. These are rejected by 3.0. See [Configuration](Configuration) for the full contract.

## Persist appdata

| Host path example | Container path | Mode |
| --- | --- | --- |
| `/mnt/user/appdata/emby-watchparty-3/data` | `/app/data` | Read/write, required |
| `/mnt/user/appdata/emby-watchparty-3/avatars` | `/app/images/avatars` | Read/write, required |
| `/mnt/user/appdata/emby-watchparty-3/config.json` | `/app/config.json` | Read/write **file**, required |
| `/mnt/user/appdata/emby-watchparty-3/logs` | `/app/logs` | Read/write, optional file logs |

Create the directories before applying the template. With the container stopped,
initialize only a missing or zero-byte `config.json` file with `{}`:

```sh
config=/mnt/user/appdata/emby-watchparty-3/config.json
if [ -e "$config" ] && [ ! -f "$config" ]; then
  printf '%s\n' 'config.json must be a file; correct the host path before starting.' >&2
  exit 1
fi
if [ ! -e "$config" ] || [ ! -s "$config" ]; then
  printf '%s\n' '{}' > "$config"
fi
```

Use the actual host path from your saved template, including the separate 2.x path
if that is the installed template. Preserve every nonempty config. Do not use
`touch`, which creates invalid empty JSON. If the path is already a directory,
inspect and preserve its contents before correcting that specific mapping and
recreating the container from the template. Do not delete the appdata directory,
an existing configuration or a backup. Restarting the old container alone does
not correct a file/directory mount mismatch.

The 3.x defaults are separate from 2.x so both can coexist. Never share live config or avatar storage. For a deliberate migration, copy a stopped 2.x backup, including its existing `avatars` directory, into the separate 3.x paths. Keep the original installation for rollback.

Use different public hostnames for concurrent 2.x and 3.x installations. Both use the root-path `ewp_session` cookie; different ports or app prefixes on one hostname do not isolate browser sessions. Separate browser profiles can isolate a local comparison test.

## Preflight, validation, and updates

For an upgrade, disable automatic updates and follow [Migration to 3.0](Migration-to-3.0). Save the old template/XML, image tag or digest, all variable values, port/network/path mappings, and the full stopped appdata backup. Retain the old `config.json`, data, and avatars.

Before normal candidate startup, run a temporary container with the **same candidate image, variables, and mounts**, automatic restart disabled, and this command override:

```sh
python -m backend.migration_preflight --root /app --target production --deployment docker
```

If the template editor cannot express a one-shot command safely, use a secured equivalent Compose file and the preflight command in [Docker Compose](Deployment-Docker-Compose). Keep secrets in the protected environment configuration, not command arguments.

Read the preflight container logs. Stop for every `ERROR` and `REQUIRED ACTION`, even if the process exits zero. After resolving them, remove the override and start the normal container.

Check `/api/health` and `/api/ready` through the final HTTPS URL, with `APP_PREFIX` if set. `200 setup_required` health plus `503 setup_required` readiness means production settings need correction. A healthy container with `503 not_ready` still needs media-server connectivity, API-key, or writable-storage diagnosis. Only `200 ready` permits playback acceptance: join from two devices, play, pause, seek, change available tracks/quality, reconnect, and repeat readiness after a restart.

Rollback restores the old image **and** its saved template, environment, networks/ports/mounts, and complete appdata backup while Watch Party is stopped. Reverting the repository field alone does not restore data. Keep the old files until migration acceptance succeeds; do not delete legacy storage.

## Pass the GPU to Emby or Jellyfin

Edit the **media-server container** in Unraid's Docker tab, keeping its existing media and configuration mounts. See [Hardware Requirements: hardware acceleration](Hardware-Requirements#hardware-acceleration) for supported codecs and provider settings.

### Intel Quick Sync or AMD VAAPI

Check the host devices and actual groups:

```sh
ls -l /dev/dri
getent group render
getent group video
```

Add `/dev/dri` as a **Device** mapping to the media server. If its running user needs supplementary groups, add the actual numeric IDs under advanced Extra Parameters, replacing the placeholders:

```text
--group-add=RENDER_GID --group-add=VIDEO_GID
```

Do not paste the literal placeholders. Where an image manages its own runtime user, apply its supported group variables too; Emby's image uses `GIDLIST`. A device path appearing inside a container does not prove that the media-server user can open it.

### NVIDIA NVENC/NVDEC

Install the NVIDIA driver integration supported for your Unraid release and confirm `nvidia-smi -L` works on the host. Use the media-server image's supported NVIDIA container configuration. For a runtime-based template, select the NVIDIA runtime in advanced Extra Parameters:

```text
--runtime=nvidia
```

Add `NVIDIA_VISIBLE_DEVICES` with the actual GPU UUID from `nvidia-smi -L`, and `NVIDIA_DRIVER_CAPABILITIES=compute,video,utility` to **Emby/Jellyfin**. The runtime must already be registered by the host integration; adding the parameter alone does not install a driver. The `video` capability is needed for video-codec libraries.

Restart the media-server container, choose its hardware encoder in the provider's transcoding settings, and test a real transcode by lowering playback quality. Confirm the provider's FFmpeg log uses the intended encoder, such as `h264_qsv`, `h264_vaapi`, or `h264_nvenc`. Test subtitles and tone mapping too. Do not infer encoder capacity from `nvidia-smi` visibility or use a fixed concurrent-stream promise.

Provider references: [Emby hardware acceleration](https://emby.media/support/articles/Hardware-Acceleration-Overview.html), [Jellyfin hardware acceleration](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/). For application symptoms after installation, see [Troubleshooting](Troubleshooting).
