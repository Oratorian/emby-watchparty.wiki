# Deployment: TrueNAS SCALE

TrueNAS SCALE (Debian-based, replaced CORE as the primary Linux TrueNAS) supports hardware-accelerated transcoding via its Kubernetes-based Apps system. This page covers both the WatchParty app and making hardware encoding available to Emby.

## TrueNAS SCALE versions

- **Dragonfish (24.04)** and **Electric Eel (24.10)**: Kubernetes-based Apps (the original system)
- **Fangtooth (25.04+)**: Docker Compose-based Apps (migrated away from K8s)

If you're on Fangtooth or newer, follow [Deployment: Docker Compose](Deployment-Docker-Compose) — SCALE now uses stock docker-compose syntax under the hood, and the Apps UI is a thin wrapper. The fragments in that guide apply directly.

The sections below cover the K8s-based versions (Dragonfish / Electric Eel).

## Part 1: WatchParty app

WatchParty doesn't need GPU access, so installing it via a Custom App is straightforward.

### Using Custom App (Launch Docker Image)

1. **Apps** → **Discover Apps** → **Custom App** (top right)
2. **Application Name:** `emby-watchparty`
3. **Image repository:** `oratorian/emby-watchparty`
4. **Image tag:** `latest`

### Container configuration

**Environment variables:**
| Name | Value |
|---|---|
| `EMBY_SERVER_URL` | `http://<emby-app-ip>:8096` |
| `EMBY_API_KEY` | your Emby API key |

**Networking:**
- **Port forwarding:** container port `5000` → node port `30500` (or any free port ≥ 9000 on older SCALE versions, or whatever your version allows)

**Storage:**
- **Host Path volume:** `/mnt/tank/apps/emby-watchparty/logs` → container path `/app/logs`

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
- Host path `/dev/dri` → container `/dev/dri` (mount as device, not volume — use the "Additional Storage" section)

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

The `video` capability is required for NVENC/NVDEC — without it you'll see CUDA working but h264_nvenc will fail to initialize, and Emby will silently fall back to software.

### NVENC patch on SCALE

To lift the consumer 3-session cap, apply the [NVENC patch](https://github.com/keylase/nvidia-patch) to the host SCALE OS. The patch modifies the NVIDIA driver shared libraries — not trivial on SCALE because the driver is part of the read-only SCALE image.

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

Same issue as Docker Compose — missing `video` capability. Check the Emby app's env vars and make sure `NVIDIA_DRIVER_CAPABILITIES=compute,video,utility` is set.

### "Apps can't see /dev/dri"

Custom Apps on K8s SCALE don't get `/dev/dri` automatically. You need to explicitly add it as a host-path volume with `hostPath: /dev/dri` and mount as a device, not a filesystem volume.

### "Works then stops after SCALE update"

SCALE updates can reset Apps configurations or rename service IPs. After any major update, verify:

1. Emby still has GPU access (Settings → Transcoding → Hardware acceleration still set)
2. WatchParty's `EMBY_SERVER_URL` still resolves (the Emby cluster IP may have changed)

### "I'm on Fangtooth and nothing in this guide works"

Fangtooth moved away from K8s. Follow [Docker Compose deployment](Deployment-Docker-Compose) — the fragments in that guide translate directly to Fangtooth's app UI.

## Related pages

- [Hardware Requirements](Hardware-Requirements) — capacity planning
- [Docker Compose](Deployment-Docker-Compose) — underlying pattern, applies directly to Fangtooth
- [TrueNAS CORE](Deployment-TrueNAS-CORE) — if you're on the FreeBSD-based older TrueNAS
- [Troubleshooting](Troubleshooting) — after install issues
