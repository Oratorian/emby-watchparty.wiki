# Deployment: TrueNAS SCALE

TrueNAS SCALE (Debian-based, replaced CORE as the primary Linux TrueNAS) supports hardware-accelerated transcoding via its Kubernetes-based Apps system. This page covers both the Watch Party app and making hardware encoding available to Emby.

> **Version note.** Examples target Watch Party **2.0**. To stay on
> 1.x, pin the image tag to `:legacy` (currently 1.6.7) instead of
> `:latest` - same env vars as 1.x, security-only maintenance
> through 2026-12-31. See the [Migration guide](https://github.com/Oratorian/emby-watchparty/blob/main/docs/Migration-HowTo.md)
> when you're ready to move. The 2.0 breaking changes vs 1.x: new
> image registry (`ghcr.io` instead of Docker Hub), `EMBY_USERNAME`
> / `EMBY_PASSWORD` are gone (per-user auth is in-app), three new
> env keys were added in beta18 for session-cookie hardening
> (`SESSION_SECRET`, `SESSION_COOKIE_SECURE`, `CORS_ALLOWED_ORIGINS`),
> and three volume mounts are now required (`/app/data`,
> `/app/images/avatars`, `/app/config.json`).

## TrueNAS SCALE versions

- **Dragonfish (24.04)** and **Electric Eel (24.10)**: Kubernetes-based Apps (the original system)
- **Fangtooth (25.04+)**: Docker Compose-based Apps (migrated away from K8s)

If you're on Fangtooth or newer, follow [Deployment: Docker Compose](Deployment-Docker-Compose) - SCALE now uses stock docker-compose syntax under the hood, and the Apps UI is a thin wrapper. The fragments in that guide apply directly.

The sections below cover the K8s-based versions (Dragonfish / Electric Eel).

## Part 1: Watch Party app

Watch Party doesn't need GPU access, so installing it via a Custom App is straightforward.

### Using Custom App (Launch Docker Image)

1. **Apps** → **Discover Apps** → **Custom App** (top right)
2. **Application Name:** `emby-watchparty`
3. **Image repository:** `ghcr.io/oratorian/emby-watchparty`
4. **Image tag:** `latest`

### Container configuration

**Environment variables (required):**
| Name | Value |
|---|---|
| `EMBY_SERVER_URL` | `http://<emby-app-ip>:8096` |
| `EMBY_API_KEY` | your Emby admin API key |
| `SESSION_SECRET` | generate ONCE with `openssl rand -hex 32` on any Linux box, paste the 64-char hex result. Must stay stable across restarts. Empty → ephemeral key + every restart kicks all users out |
| `SESSION_COOKIE_SECURE` | `true` for HTTPS deployments, `false` for LAN HTTP |

Per-user Emby authentication is an in-app action ("Login to Become
Host"); the backend never stores user-level credentials at rest.
`EMBY_USERNAME` / `EMBY_PASSWORD` do not exist in 2.0.

**Environment variables (advanced, optional):**
| Name | Value |
|---|---|
| `APP_PREFIX` | `/watchparty` for reverse-proxy subpath deployments, empty for root |
| `CORS_ALLOWED_ORIGINS` | Comma-separated origin allowlist for Socket.IO, or `*` (default) |
| `SESSION_EXPIRY` | Session cookie lifetime in seconds (default `86400` = 24h) |

**Networking:**
- **Port forwarding:** container port `5000` → node port `30500` (or any free port ≥ 9000 on older SCALE versions, or whatever your version allows)

**Storage (three required, one optional):**
| Host path | Container path |
|---|---|
| `/mnt/tank/apps/emby-watchparty/data` | `/app/data` - SQLite `avatars.db` |
| `/mnt/tank/apps/emby-watchparty/images/avatars` | `/app/images/avatars` - uploaded avatar files |
| `/mnt/tank/apps/emby-watchparty/config.json` | `/app/config.json` - runtime admin config (**`touch` the host file BEFORE first start**, or SCALE creates it as a directory and the backend crashes) |
| `/mnt/tank/apps/emby-watchparty/logs` | `/app/logs` (optional, only useful with `LOG_TO_FILE` enabled via `/admin`) |

Without `/app/data` and `/app/images/avatars`, every container
recreate wipes every member's chosen avatar - they'll need to
re-upload or re-link Gravatars. Without `/app/config.json`, every
`/admin` change is lost on container recreate.

Save, install, wait for the container to come up. Access at `http://<truenas-ip>:30500/`.

## Part 2: Emby with hardware acceleration

### Finding the GPU device on TrueNAS SCALE

SSH into your TrueNAS box:

```bash
ls -la /dev/dri
getent group render
getent group video
```

Note the render group GID (usually `107` on SCALE, but verify). The `/dev/dri` paths will show `card0` and `renderD128` (or similar).

### Installing Emby via TrueCharts or official app

The official Emby app and TrueCharts' Emby chart both support GPU passthrough. Configuration varies slightly between them.

#### Official Emby app (Dragonfish / Electric Eel)

1. Install Emby from the Apps catalog
2. Edit app config after install
3. **GPU Configuration** section: enable **Intel GPU** or **NVIDIA GPU** as appropriate
4. For NVIDIA: select the GPU UUID from the dropdown (populated from `nvidia-smi -L`)

Save and restart. The app system handles the device passthrough and group memberships automatically.

#### TrueCharts Emby chart

TrueCharts was deprecated for SCALE in late 2024 but many users still have it installed. If you're using it:

1. Edit the Emby chart configuration
2. **Advanced** → **GPU Configuration**
3. Enable the appropriate passthrough option
4. For custom GID: **Security Context** → add supplemental group for render GID

### Manual Custom App approach (if not using charts)

For full control, install Emby as a Custom App with explicit device passthrough:

**Container config:**
- **Image:** `emby/embyserver:latest`
- **Environment:**
  - `UID=568` (TrueNAS default `apps` user)
  - `GID=568`
  - `GIDLIST=107` (the render GID you found above)

**Storage:**
- Host path `/dev/dri` → container `/dev/dri` (mount as device, not volume - use the "Additional Storage" section)

**Pod security context:**
- Supplemental groups: `[107]` (or whatever your render GID is)

### NVIDIA on SCALE

SCALE bundles NVIDIA drivers for supported GPUs. Verify detection:

```bash
sudo nvidia-smi
```

If that works, the Apps system can pass the GPU through. When creating or editing the Emby app:

- **GPU Resources:** select your NVIDIA GPU
- **Environment variables** (add if not auto-set):
  - `NVIDIA_VISIBLE_DEVICES=all`
  - `NVIDIA_DRIVER_CAPABILITIES=compute,video,utility`

The `video` capability is required for NVENC/NVDEC - without it you'll see CUDA working but h264_nvenc will fail to initialize, and Emby will silently fall back to software.

### NVENC patch on SCALE

To lift the consumer 3-session cap, apply the [NVENC patch](https://github.com/keylase/nvidia-patch) to the host SCALE OS. The patch modifies the NVIDIA driver shared libraries - not trivial on SCALE because the driver is part of the read-only SCALE image.

Community workaround: use the init scripts feature to reapply the patch after every boot and driver update. Search the TrueNAS forums for "nvenc patch scale" for current working approaches. This is out-of-scope for this wiki but worth knowing it's possible.

## Part 3: Configure Emby to use the encoder

Same as all other platforms:

1. Emby web UI → **Settings** → **Transcoding**
2. **Hardware acceleration** → select encoder
3. Enable **Hardware Decoding** for NVIDIA
4. Restart Emby app
5. Verify with an active transcode in Emby's dashboard (look for `-c:v h264_qsv` / `h264_nvenc` / `h264_vaapi` in the ffmpeg command)

## Part 4: Networking between WatchParty and Emby

Both apps run in Kubernetes pods, so container-to-container networking uses the cluster IP, not the TrueNAS host IP.

**Find the Emby service IP:**
```bash
sudo k3s kubectl get svc -A | grep emby
```

Output will show something like `emby-ix-chart` with a Cluster-IP and port. Use that in WatchParty's `EMBY_SERVER_URL`:

```
EMBY_SERVER_URL=http://10.43.123.45:8096
```

Alternatively, expose Emby's port to the node (NodePort service) and use `http://<truenas-ip>:<nodeport>`.

On Fangtooth (Docker-based apps), containers can reach each other via the Docker network using container names: `http://emby:8096`.

## Common SCALE gotchas

### "GPU shows up in `nvidia-smi` but Emby still uses software"

Same issue as Docker Compose - missing `video` capability. Check the Emby app's env vars and make sure `NVIDIA_DRIVER_CAPABILITIES=compute,video,utility` is set.

### "Apps can't see /dev/dri"

Custom Apps on K8s SCALE don't get `/dev/dri` automatically. You need to explicitly add it as a host-path volume with `hostPath: /dev/dri` and mount as a device, not a filesystem volume.

### "Works then stops after SCALE update"

SCALE updates can reset Apps configurations or rename service IPs. After any major update, verify:

1. Emby still has GPU access (Settings → Transcoding → Hardware acceleration still set)
2. WatchParty's `EMBY_SERVER_URL` still resolves (the Emby cluster IP may have changed)

### "I'm on Fangtooth and nothing in this guide works"

Fangtooth moved away from K8s. Follow [Docker Compose deployment](Deployment-Docker-Compose) - the fragments in that guide translate directly to Fangtooth's app UI.

## Related pages

- [Hardware Requirements](Hardware-Requirements) - capacity planning
- [Docker Compose](Deployment-Docker-Compose) - underlying pattern, applies directly to Fangtooth
- [TrueNAS CORE](Deployment-TrueNAS-CORE) - if you're on the FreeBSD-based older TrueNAS
- [Troubleshooting](Troubleshooting) - after install issues
