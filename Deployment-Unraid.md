# Deployment: Unraid

This page covers deploying Emby WatchParty on Unraid, with specific attention to making hardware encoding available to the Emby container.

## Prerequisites

- Unraid 6.10+ (tested on 6.12 and 7.x)
- Community Applications plugin installed
- Emby already installed from the CA store (or willing to install it)
- Your Unraid server's CPU/GPU supports hardware encoding (see [Hardware Requirements](Hardware-Requirements))

## Part 1: WatchParty container

WatchParty itself needs no GPU access. Install via Community Applications, or add a container manually:

**Name:** `emby-watchparty`
**Repository:** `oratorian/emby-watchparty:latest`
**Network Type:** `bridge` (or same custom network as your Emby container)
**WebUI:** `http://[IP]:[PORT:5000]/`

**Port mappings:**
| Container Port | Host Port | Protocol |
|---|---|---|
| 5000 | 5000 | TCP |

**Variables:**
| Key | Value |
|---|---|
| `EMBY_SERVER_URL` | `http://192.168.1.10:8096` (your Emby container IP) |
| `EMBY_API_KEY` | your Emby API key |
| `EMBY_USERNAME` | your Emby username (required — Emby serves streams only to authenticated user sessions) |
| `EMBY_PASSWORD` | your Emby password (required) |

**Paths:**
| Container Path | Host Path |
|---|---|
| `/app/logs` | `/mnt/user/appdata/emby-watchparty/logs` |

Apply, start, done. WatchParty side is complete.

## Part 2: Emby container with hardware acceleration

This is where most Unraid users get tripped up. The Emby container from the CA store does **not** pass `/dev/dri` through by default, so QuickSync/VAAPI doesn't work out of the box.

### Enabling Intel QuickSync / AMD VAAPI

Edit the Emby container in the Docker tab:

**Extra Parameters** (toggle advanced view at the top right):
```
--device=/dev/dri:/dev/dri --group-add 109
```

**Important:** `109` is the `render` group GID on Unraid 6.12+. Verify on your system by running this from the Unraid console:

```bash
getent group render
```

If your GID is different (e.g. `104` on older Unraid versions), use that number instead.

### Enabling NVIDIA NVENC

Requires the **Nvidia Driver plugin** from Community Applications first. Install it, reboot, then configure the container:

**Extra Parameters:**
```
--runtime=nvidia
```

**Variables:**
| Key | Value |
|---|---|
| `NVIDIA_VISIBLE_DEVICES` | `all` (or your specific GPU UUID) |
| `NVIDIA_DRIVER_CAPABILITIES` | `compute,video,utility` |

**Critical:** the `video` capability is easy to miss. Without it NVENC/NVDEC don't expose even though `nvidia-smi` inside the container works. Symptom: Emby quietly falls back to software encoding.

### Getting the GPU UUID (for specific-GPU passthrough)

If you have multiple GPUs or want to pin Emby to a specific one:

```bash
nvidia-smi -L
```

Output like `GPU 0: GeForce GTX 1660 Ti (UUID: GPU-abc123...)`. Use the UUID in `NVIDIA_VISIBLE_DEVICES` instead of `all`.

## Part 3: Configure Emby to use the encoder

1. Restart the Emby container after adding the Extra Parameters
2. Open Emby web UI → **Settings** → **Transcoding**
3. **Hardware acceleration** → select your encoder type
4. For NVIDIA: also check **Enable Hardware Decoding**
5. **Save** and restart the Emby container one more time

Verify it's working: start a transcode of any video, watch the Emby dashboard for the active transcode, click it to see the ffmpeg command. Should include `-c:v h264_qsv` / `h264_nvenc` / `h264_vaapi` instead of `libx264`.

## Common Unraid gotchas

### "I see `/dev/dri` in the container but Emby still uses software encoding"

The container can see the device but can't access it — render group GID mismatch. Check the host's actual GID:

```bash
getent group render
```

Then update `--group-add NNN` in Extra Parameters with the correct number.

### "NVENC works but only for 3 concurrent streams"

Consumer NVIDIA cards are driver-capped at 3 sessions. For more, apply the [NVENC patch](https://github.com/keylase/nvidia-patch) — it modifies the NVIDIA driver on the Unraid host. The Nvidia Driver plugin has community instructions for applying the patch cleanly. Re-apply after every driver update.

### "My Unraid server is a headless Xeon with no iGPU"

Two options:

1. **Add an Arc A310** (~$70–100 used) — low-profile, single-slot, works via QSV. Drops in any PCIe x8 slot. No drivers needed beyond what's bundled with modern Unraid.
2. **Stay on software encoding** — tune expectations per [Hardware Requirements](Hardware-Requirements). 2–3 users on a single-CPU system, more on dual-socket boards.

### "N100 mini-PC running Unraid — how many users?"

N100 has strong UHD 24EU iGPU (QSV works great) but only 4 cores without hyperthreading. Enable QSV in Emby for 4–6 concurrent 1080p streams. Without QSV, expect 1–2 users max — the CPU is the bottleneck, not the GPU.

### "Can I share the iGPU between Emby and Frigate / Plex / Jellyfin?"

Yes — `/dev/dri` is not exclusive. Multiple containers can all mount it simultaneously and share the QSV hardware. Each container schedules its own workload on the Video engine. Total aggregate load is what matters (see `intel-gpu-top` for real-time engine utilization).

### "I don't see hardware acceleration options in Emby"

Emby Premiere (paid) unlocks hardware encoding. **Without Premiere, Emby is software-only regardless of your hardware.** This catches a lot of people. Jellyfin (free fork) includes hardware encoding without a license. If you're not willing to buy Premiere, consider switching to Jellyfin — WatchParty is being tested against Emby but most of the HLS API is shared.

## Monitoring hardware encoder usage on Unraid

**Intel/AMD iGPU:**
```bash
# Install if needed: nerd-tools → intel-gpu-tools
intel_gpu_top
```
Shows per-engine utilization (Video = QSV, Render/3D = scaler/filter).

**NVIDIA:**
```bash
nvidia-smi dmon -s u
```
Shows `enc` (NVENC) and `dec` (NVDEC) utilization columns.

Run these while a party is active to see real-time encoder load and confirm multiple streams are actually using the hardware.

## Related pages

- [Hardware Requirements](Hardware-Requirements) — capacity planning numbers
- [Docker Compose](Deployment-Docker-Compose) — the underlying fragments translated to Unraid Extra Parameters
- [Troubleshooting](Troubleshooting) — playback issues after the container is running
