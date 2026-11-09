# Deployment: Portainer

Deploy Watch Party as a **Docker Standalone** stack. This guide does not target Swarm or multiple replicas: the supplied app runs one worker and keeps party state in that process. An existing Emby or Jellyfin server supplies the media and performs transcoding.

> Examples use `ghcr.io/oratorian/emby-watchparty:3.0.0`; use that pin only after the image is published. Before the final release, substitute an exact published 3.0 beta tag from the [container package versions](https://github.com/Oratorian/emby-watchparty/pkgs/container/emby-watchparty), or build `3.0-dev`. See [Home](Home) for release status.

## Prepare the Docker endpoint

Create persistent directories and a valid `config.json` **on the Docker endpoint host**, which may be different from the machine running the Portainer web UI. Use absolute paths; for example:

| Docker-host path | Container path |
| --- | --- |
| `/srv/emby-watchparty/data` | `/app/data`, required and writable |
| `/srv/emby-watchparty/images/avatars` | `/app/images/avatars`, required and writable |
| `/srv/emby-watchparty/config.json` | `/app/config.json`, required writable file |
| `/srv/emby-watchparty/logs` | `/app/logs`, optional |

With the container stopped, create `config.json` containing `{}` only if it is missing or a zero-byte regular file. Use the [guarded preparation command](Deployment-Docker-Compose#create-the-installation) at the actual endpoint host path. Do not use `touch`: an empty file is invalid JSON. On migration, preserve every nonempty config and its settings. Verify file-versus-directory type and permissions before deployment; correct a mount mismatch before recreating the container without deleting appdata.

## Add the stack

Choose the Docker Standalone environment, then **Stacks > Add stack > Web editor**, or upload an edited Compose file. Portainer's [stack documentation](https://docs.portainer.io/user/docker/stacks/add) explains these methods and environment loading.

Use this minimal stack, replacing the image pin as explained above and every host path if needed:

```yaml
services:
  emby-watchparty:
    image: ghcr.io/oratorian/emby-watchparty:3.0.0
    env_file:
      - stack.env
    environment:
      WATCH_PARTY_BIND: "0.0.0.0"
      WATCH_PARTY_PORT: "5000"
    ports:
      - "5000:5000"
    volumes:
      - /srv/emby-watchparty/data:/app/data
      - /srv/emby-watchparty/images/avatars:/app/images/avatars
      - /srv/emby-watchparty/config.json:/app/config.json
      - /srv/emby-watchparty/logs:/app/logs
    restart: unless-stopped
```

On Docker Standalone, Portainer's `stack.env` passes the saved stack variables into the container. Add variables in the stack editor or use **Load variables from .env file**, as described by Portainer. A `.env` file on your client computer is not automatically a file on the Docker host. The alternative generated [Compose example](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/docker-compose.yml.example) uses explicit `${VARIABLE}` interpolation; when using that example, uncomment its required security/topology fields as well.

Fill these stack variables before normal startup:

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

Fill the blank secrets and replace the example addresses. Generate `SESSION_SECRET` once with `openssl rand -hex 32`; production requires at least 32 characters and the same secret after updates. Select `emby` or `jellyfin`, and use a dedicated administrative API key issued by that server. The server URL must connect from this container; `http://emby:8096` requires a shared Docker network with name resolution, and `localhost` means Watch Party itself.

Remove retired `EMBY_SERVER_URL`, `EMBY_API_KEY`, `JELLYFIN_SERVER_URL`, and `JELLYFIN_API_KEY` from saved stack variables as well as Compose. With `stack.env`, stale saved variables are also passed to the container. See [Configuration](Configuration).

## Configure TLS and networking

Use a TLS reverse proxy and open Watch Party through its final HTTPS URL. Production requires secure cookies, explicit public origins without `*`, and HLS token validation. Restrict the backend's published port to the proxy or private network.

Set `BEHIND_PROXY` explicitly. For this proxy deployment it is `true`, and `TRUSTED_PROXY_CIDRS` must contain the proxy's **actual peer address as seen by Watch Party**, using narrow CIDRs. Replace `192.0.2.20/32`; do not trust all private networks. For a subpath use `APP_PREFIX=/watchparty` and preserve that prefix upstream. The CORS origin contains scheme, host, and any nondefault port, without the subpath. See [Reverse Proxy](Reverse-Proxy).

Keep the normal one-worker command and container bind `0.0.0.0:5000`. Change only the left side of the published port mapping. Environment changes require recreation, not just a process restart.

## Run the read-only candidate preflight

Before an upgrade, disable stack webhooks/automatic updates. Save the old stack, its separately managed environment values, image tag/digest, endpoint, networks/ports/mounts, and a complete stopped storage backup. Follow [Migration to 3.0](Migration-to-3.0).

Before normal startup, temporarily add these settings under the candidate Watch Party service:

```yaml
command: ["python", "-m", "backend.migration_preflight", "--root", "/app", "--target", "production", "--deployment", "docker"]
restart: "no"
```

Use the exact candidate environment and mounts. A temporary duplicate stack is also suitable; give it a unique name and remove conflicting published ports/fixed container names. Do not let its command fall back to the normal app while sharing the candidate's data.

Deploy the preflight, open container **Logs**, and stop for every `ERROR` and `REQUIRED ACTION`, even if exit status is zero. `INFO` supplies context. After correcting all actions, remove the override, restore `restart: unless-stopped`, and redeploy the normal stack.

Check `/api/health` and `/api/ready` through the final HTTPS URL and prefix. A Docker health check can succeed while production setup is incomplete. `setup_required` causes normal routes to return 503; `not_ready` can indicate media-server connectivity, rejected API credentials, or storage problems. Complete the two-device playback and restart checks in [Docker Compose](Deployment-Docker-Compose#verify-the-deployment).

## GPU ownership, updates, and rollback

Configure GPU devices/runtime on the **Emby or Jellyfin service**, which runs FFmpeg. Watch Party needs no GPU, media-library mount, or privileged mode. Practical device/permission and NVIDIA reservation examples are in [Docker Compose](Deployment-Docker-Compose#gpu-passthrough-for-the-media-server) and [Hardware Requirements](Hardware-Requirements#hardware-acceleration).

For each update, preserve the previous stack, environment, image digest, and full host-path backup, then rerun candidate preflight. Portainer editor history is not data rollback, and saved environment values are separate from the stack text. Rollback stops the candidate and restores **the previous image, stack/environment/network settings, and matching config/data/avatar backup together**. Keep legacy storage and files.

Portainer administrators and raw container inspection can read environment values. Do not publish raw Inspect output, rendered stacks, cookies, or credentials. See [Troubleshooting](Troubleshooting) for application diagnosis.
