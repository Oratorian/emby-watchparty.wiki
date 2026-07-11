# Deployment: Docker Compose

This page covers Docker Compose deployment for both the **Watch
Party** container and the **Emby server** container. Most of the
hardware-acceleration setup is on the Emby side - Watch Party
itself is a pure HTTP/WebSocket proxy and needs no special device
access.

> **Version note.** Examples target **2.0**. Pull from
> `ghcr.io/oratorian/emby-watchparty:latest` for the current 2.0
> stable, or pin to `:2.0.0`. For 1.x, use the `:legacy` tag
> (currently pinned to 1.6.7) and see the [Migration guide](https://github.com/Oratorian/emby-watchparty/blob/main/docs/Migration-HowTo.md)
> before switching. The 2.0 breaking changes: `EMBY_USERNAME` /
> `EMBY_PASSWORD` are gone from env (per-user auth is now an in-app
> action), three new env keys were added in beta18 for session-cookie
> hardening (`SESSION_SECRET`, `SESSION_COOKIE_SECURE`,
> `CORS_ALLOWED_ORIGINS`), and three volume mounts are now required
> (`/app/data`, `/app/images/avatars`, `/app/config.json`).

## Watch Party container (minimal)

Watch Party runs on a slim Python 3.12 base. It needs to reach the
Emby server, accept client connections, and persist avatars across
restarts.

```yaml
services:
  emby-watchparty:
    image: ghcr.io/oratorian/emby-watchparty:latest
    container_name: emby-watchparty
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      - EMBY_SERVER_URL=http://emby:8096
      - EMBY_API_KEY=your-admin-api-key-here
      # Session cookie hardening (new in beta18). Generate ONCE with
      # `openssl rand -hex 32` and paste the 64-char hex result; must
      # persist across restarts or every user is kicked out on every
      # boot. Leave empty for local dev only; production MUST set it.
      - SESSION_SECRET=paste-openssl-rand-hex-32-output-here
      # `true` for HTTPS deployments (Secure flag). `false` for local
      # http://localhost dev; wrong choice locks users out.
      - SESSION_COOKIE_SECURE=false
      # Comma-separated Socket.IO origin allowlist, or `*` for all.
      - CORS_ALLOWED_ORIGINS=*
    volumes:
      # All three REQUIRED for a clean 2.0 deployment:
      - ./data:/app/data                       # SQLite avatars.db
      - ./images/avatars:/app/images/avatars   # uploaded avatar images
      # Runtime admin config. `touch config.json` on the host BEFORE
      # first `docker compose up`, otherwise Docker creates it as a
      # DIRECTORY and the backend crashes on first write.
      - ./config.json:/app/config.json
      # Optional: persist file logs (only useful when /admin's
      # LOG_TO_FILE is enabled; default is console-only).
      - ./logs:/app/logs
    depends_on:
      - emby
    networks:
      - watchparty-net

networks:
  watchparty-net:
    driver: bridge
```

That's the entire Watch Party container. **No GPU access needed.**

**Note on credentials.** Only the **admin API key** is required.
Per-user authentication is an in-app action: any party member clicks
"Login to Become Host" inside the party and supplies their own Emby
credentials. The backend never stores long-lived user credentials at
rest, only the admin server key.

Create a dedicated Emby user for whoever will be host so library
permissions can be scoped and revoked independently of their
personal account - the host's session is what touches your media.

## Why those volume mounts matter

- **`/app/data`** (required) - holds `avatars.db`, the SQLite
  database that maps each member's persistent UUID to their chosen
  avatar / Gravatar / recovery-code hash. **Without this mount,
  every container recreate wipes every member's avatar.**
- **`/app/images/avatars`** (required) - uploaded avatar images.
  Same wipe story if missing.
- **`/app/config.json`** (required) - the runtime admin panel
  persists here. Without it, every `/admin` change survives restarts
  of the same container but is wiped on recreate. `touch config.json`
  on the host BEFORE the first `docker compose up` - otherwise
  Docker silently creates it as a directory and the backend crashes.
- **`/app/logs`** (optional) - only useful if you enable
  `LOG_TO_FILE` in `/admin`. Default is console-only (captured by
  `docker logs`).

## Reverse-proxy (subpath) deployment

If you want to serve Watch Party at a subpath (e.g.
`https://example.com/watchparty/`), set `APP_PREFIX` in the
environment:

```yaml
    environment:
      - EMBY_SERVER_URL=http://emby:8096
      - EMBY_API_KEY=your-admin-api-key-here
      - SESSION_SECRET=paste-openssl-rand-hex-32-output-here
      - SESSION_COOKIE_SECURE=true
      - CORS_ALLOWED_ORIGINS=https://example.com
      - APP_PREFIX=/watchparty
```

Then point your reverse proxy at the container with the prefix
**preserved in the upstream path** (do NOT strip it - the backend
mounts itself under that prefix and handles the SPA routing). The
Vite-built frontend reads the prefix at runtime via an injected
global, so one image works for any subpath without a rebuild.

## Emby container - hardware acceleration setup

This is where the real configuration work lives. Pick the fragment
matching your GPU.

### Intel QuickSync (iGPU)

```yaml
services:
  emby:
    image: emby/embyserver:latest
    container_name: emby
    restart: unless-stopped
    ports:
      - "8096:8096"
    environment:
      - UID=1000
      - GID=1000
      - GIDLIST=100,109
    devices:
      - /dev/dri:/dev/dri
    group_add:
      - "109"
    volumes:
      - ./emby-config:/config
      - /path/to/media:/media
    networks:
      - watchparty-net
```

**Critical detail:** `109` is the `render` group GID on
Debian/Ubuntu. This varies by distro:

```bash
getent group render
```

Use the GID that command returns for your host. On Alpine it's
often `104`, on some Arch installs `989`. If the container can see
`/dev/dri` but gets permission-denied errors when ffmpeg opens it,
the render group GID is wrong.

### NVIDIA NVENC

Requires `nvidia-container-toolkit` installed on the host first:

```bash
# Ubuntu/Debian
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt update && sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

Compose fragment:

```yaml
services:
  emby:
    image: emby/embyserver:latest
    container_name: emby
    restart: unless-stopped
    runtime: nvidia
    ports:
      - "8096:8096"
    environment:
      - UID=1000
      - GID=1000
      - NVIDIA_VISIBLE_DEVICES=all
      - NVIDIA_DRIVER_CAPABILITIES=compute,video,utility
    volumes:
      - ./emby-config:/config
      - /path/to/media:/media
    networks:
      - watchparty-net
```

**Critical detail:** the `video` capability is the one most guides
miss. Without it NVENC and NVDEC are not exposed to the container
even though `nvidia-smi` inside the container will work and CUDA
will be available. Symptom: Emby's ffmpeg falls back silently to
libx264.

### AMD VAAPI

Same device passthrough as Intel QSV - AMD and Intel share
`/dev/dri`:

```yaml
services:
  emby:
    image: emby/embyserver:latest
    container_name: emby
    restart: unless-stopped
    ports:
      - "8096:8096"
    environment:
      - UID=1000
      - GID=1000
      - GIDLIST=100,109,44
    devices:
      - /dev/dri:/dev/dri
    group_add:
      - "109"   # render group
      - "44"    # video group
    volumes:
      - ./emby-config:/config
      - /path/to/media:/media
    networks:
      - watchparty-net
```

AMD drivers additionally need the `video` group (`44` on most
distros - verify with `getent group video`) for legacy access paths.

### Apple Silicon (VideoToolbox)

macOS doesn't run Docker containers natively - Docker Desktop runs
them in a Linux VM, and **VideoToolbox is not available inside that
VM**. If you're on Apple Silicon:

1. Run Emby as a native `.app` on the host (not in Docker) to get
   VideoToolbox.
2. Run Watch Party in Docker (fine, no GPU needed) and point it at
   the host Emby via `host.docker.internal:8096`.

### Software only (no hardware encoding)

Omit `devices`, `runtime`, and `group_add`. Emby will fall back to
libx264:

```yaml
services:
  emby:
    image: emby/embyserver:latest
    container_name: emby
    restart: unless-stopped
    ports:
      - "8096:8096"
    environment:
      - UID=1000
      - GID=1000
    volumes:
      - ./emby-config:/config
      - /path/to/media:/media
    networks:
      - watchparty-net
```

In 2.0 every viewer counts as a full transcode (per-user model), so
software-only setups are more capacity-constrained than they were
under 1.x's shared-transcode model. Expect 2-6 concurrent users
depending on CPU and content bitrate. See
[Hardware Requirements](Hardware-Requirements).

## Full stack example: Watch Party + Emby + Intel QSV

```yaml
services:
  emby:
    image: emby/embyserver:latest
    container_name: emby
    restart: unless-stopped
    ports:
      - "8096:8096"
    environment:
      - UID=1000
      - GID=1000
      - GIDLIST=100,109
    devices:
      - /dev/dri:/dev/dri
    group_add:
      - "109"
    volumes:
      - ./emby-config:/config
      - /path/to/media:/media
    networks:
      - watchparty-net

  emby-watchparty:
    image: ghcr.io/oratorian/emby-watchparty:latest
    container_name: emby-watchparty
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      - EMBY_SERVER_URL=http://emby:8096
      - EMBY_API_KEY=your-admin-api-key-here
      - SESSION_SECRET=paste-openssl-rand-hex-32-output-here
      - SESSION_COOKIE_SECURE=false
      - CORS_ALLOWED_ORIGINS=*
    volumes:
      - ./data:/app/data
      - ./images/avatars:/app/images/avatars
      - ./config.json:/app/config.json
      - ./logs:/app/logs
    depends_on:
      - emby
    networks:
      - watchparty-net

networks:
  watchparty-net:
    driver: bridge
```

## Verifying hardware acceleration is working

After `docker compose up`:

1. Open Emby web UI.
2. Settings → Transcoding → Hardware acceleration → select your encoder.
3. Restart Emby: `docker compose restart emby`.
4. Start a transcode (any video - pick something via Watch Party).
5. Emby dashboard → Active transcodes → click the transcode → look
   at the ffmpeg command.

You should see:

- `-c:v h264_qsv` (Intel)
- `-c:v h264_nvenc` (NVIDIA)
- `-c:v h264_vaapi` (AMD)
- `-c:v h264_videotoolbox` (Apple Silicon - only if not running in
  Docker)

If you see `-c:v libx264`, hardware acceleration is not active.
Common causes:

- `/dev/dri` not mounted in the container.
- Wrong render group GID.
- Missing `video` capability for NVIDIA.
- Emby didn't restart after the settings change.
- Hardware acceleration not selected in Emby's settings.

If Emby shows `-c:v copy` (stream-copy), Emby decided the source
file's bitrate / codec was within the cap and is passing it through
verbatim. This is FINE for most sources and is the 2.0 default;
flip the `/admin` "Force Transcode" toggle if you specifically need
uniform 6-second segments (e.g. because Skip Intro / large scrub
seeks are restarting playback from 0 on a stream-copied source).

## Troubleshooting container-level issues

See [Troubleshooting](Troubleshooting) for playback issues. The most
common Docker-specific problem is GID mismatch on `/dev/dri` - fix
is always "check what group owns the device node on the host, add
that GID to the container".

Two 2.0-specific gotchas worth checking on first deploy:

- Forgetting the `/app/data` and `/app/images/avatars` mounts looks
  like everything works fine until the first container recreate, at
  which point every member's chosen avatar is wiped.
- Forgetting to `touch config.json` on the host before starting: Docker
  silently creates it as a directory and the backend crashes on
  first write to the admin config. Symptom: startup logs mention
  `IsADirectoryError` around `config.json`. Fix: stop the container,
  `rm -rf` the accidental directory, `touch config.json`, restart.
- Leaving `SESSION_SECRET` empty: the app boots with a loud warning
  and generates an ephemeral per-process key. Every restart kicks
  every user out with a 401 and forces them to re-join. Fine for
  local dev, catastrophic in production. Generate once with
  `openssl rand -hex 32` and paste it in.
