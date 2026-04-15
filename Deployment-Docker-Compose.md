# Deployment: Docker Compose

This page covers Docker Compose deployment for both the **WatchParty** container and the **Emby server** container. Most of the hardware-acceleration setup is on the Emby side — WatchParty itself is a pure HTTP/WebSocket proxy and needs no special device access.

## WatchParty container (minimal)

WatchParty runs on any modern Python 3.8+ base image. Only needs to reach the Emby server and accept client connections.

```yaml
services:
  emby-watchparty:
    image: oratorian/emby-watchparty:latest
    container_name: emby-watchparty
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      - EMBY_SERVER_URL=http://emby:8096
      - EMBY_API_KEY=your-api-key-here
      - EMBY_USERNAME=your-emby-username
      - EMBY_PASSWORD=your-emby-password
    volumes:
      - ./logs:/app/logs
    depends_on:
      - emby
    networks:
      - watchparty-net

networks:
  watchparty-net:
    driver: bridge
```

That's the entire WatchParty container. No GPU access needed.

**Note on credentials:** both the API key **and** a username/password are required. Emby only serves HLS streams to authenticated user sessions — the API key alone isn't enough. Create a dedicated Emby user for WatchParty so you can scope library permissions and revoke it independently of your personal account.

## Emby container — hardware acceleration setup

This is where the real configuration work lives. Pick the fragment matching your GPU.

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

**Critical detail:** `109` is the `render` group GID on Debian/Ubuntu. This varies by distro:

```bash
getent group render
```

Use the GID that command returns for your host. On Alpine it's often `104`, on some Arch installs `989`. If the container can see `/dev/dri` but gets permission-denied errors when ffmpeg opens it, the render group GID is wrong.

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

**Critical detail:** the `video` capability is the one most guides miss. Without it NVENC and NVDEC are not exposed to the container even though `nvidia-smi` inside the container will work and CUDA will be available. Symptom: Emby's ffmpeg falls back silently to libx264.

### AMD VAAPI

Same device passthrough as Intel QSV — AMD and Intel share `/dev/dri`:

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

AMD drivers additionally need the `video` group (`44` on most distros — verify with `getent group video`) for legacy access paths.

### Apple Silicon (VideoToolbox)

macOS doesn't run Docker containers natively — Docker Desktop runs them in a Linux VM, and **VideoToolbox is not available inside that VM**. If you're on Apple Silicon:

1. Run Emby as a native `.app` on the host (not in Docker) to get VideoToolbox
2. Run WatchParty in Docker (fine, no GPU needed) and point it at the host Emby via `host.docker.internal:8096`

### Software only (no hardware encoding)

Omit `devices`, `runtime`, and `group_add`. Emby will fall back to libx264:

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

Expect 2–6 concurrent users depending on CPU. See [Hardware Requirements](Hardware-Requirements).

## Full stack example: WatchParty + Emby + Intel QSV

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
    image: oratorian/emby-watchparty:latest
    container_name: emby-watchparty
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      - EMBY_SERVER_URL=http://emby:8096
      - EMBY_API_KEY=your-api-key-here
    volumes:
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

1. Open Emby web UI
2. Settings → Transcoding → Hardware acceleration → select your encoder
3. Restart Emby: `docker compose restart emby`
4. Start a transcode (any video)
5. Emby dashboard → Active transcodes → click the transcode → look at the ffmpeg command

You should see:

- `-c:v h264_qsv` (Intel)
- `-c:v h264_nvenc` (NVIDIA)
- `-c:v h264_vaapi` (AMD)
- `-c:v h264_videotoolbox` (Apple Silicon — only if not running in Docker)

If you see `-c:v libx264`, hardware acceleration is not active. Common causes:

- `/dev/dri` not mounted in the container
- Wrong render group GID
- Missing `video` capability for NVIDIA
- Emby didn't restart after the settings change
- Hardware acceleration not selected in Emby's settings

## Troubleshooting container-level issues

See [Troubleshooting](Troubleshooting) for playback issues. The most common Docker-specific problem is GID mismatch on `/dev/dri` — fix is always "check what group owns the device node on the host, add that GID to the container".
