# Deployment: TrueNAS CORE

TrueNAS CORE is the original FreeBSD-based TrueNAS. **Hardware-accelerated video encoding is not available on FreeBSD** for any of the encoders WatchParty benefits from (Intel QSV, NVIDIA NVENC, AMD VAAPI). This page covers the options.

## The core problem

FreeBSD does not have ports of:
- Intel's `iHD` / `i965` VAAPI drivers (no QuickSync)
- NVIDIA's NVENC userspace libraries (no NVENC)
- AMD's VAAPI (no VAAPI)

The hardware exists on your machine. FreeBSD just can't talk to it in the ways that ffmpeg needs. This is unlikely to change — the Linux media stack is massive and vendor-specific, and porting it to FreeBSD has never been a serious upstream effort.

## Your options

### Option 1: Migrate to TrueNAS SCALE

SCALE is the Linux-based successor to CORE. It supports all the hardware encoders your GPU/iGPU provides. Migration is nontrivial (different pool management, different app ecosystem) but is the path iXsystems actively develops.

See [Deployment: TrueNAS SCALE](Deployment-TrueNAS-SCALE) after migration.

### Option 2: Run Emby in a Linux VM on top of CORE

CORE supports bhyve VMs. Pass the iGPU or discrete GPU through to a Linux VM, run Emby there, and let hardware encoding work natively inside Linux.

High-level steps:

1. **Verify IOMMU/VT-d is enabled** in your motherboard BIOS
2. **Create a Debian or Ubuntu VM** via the CORE web UI
3. **Isolate the GPU from the host** (bhyve passthrough via `ppt` devices)
4. **Install NVIDIA drivers or Intel media drivers** in the VM
5. **Install Emby in the VM** — use standard Linux install or Docker inside the VM
6. **Point WatchParty at the VM's IP** instead of a local container

This is significantly more complex than a native SCALE install. If you're not comfortable with bhyve device passthrough, migrating to SCALE is almost always easier.

### Option 3: Accept software-only transcoding

If you want to stay on CORE and avoid VM complexity, Emby will transcode on the CPU via libx264. Capacity per [Hardware Requirements](Hardware-Requirements):

| CPU | Concurrent users (normal content) |
|---|---|
| Xeon E3-1230 v2 (4c/8t, typical CORE box) | 1–2 users |
| Xeon E5-2690 v4 (14c/28t, high-end) | 4–6 users |
| EPYC 7313 (16c/32t, modern) | 6–8 users |
| Ryzen 5950X in NAS duty (16c/32t) | 6–10 users |

These are rough numbers for 5–15 Mbps 1080p content. For 4K remux content at 40+ Mbps, halve them.

## WatchParty container on CORE

WatchParty doesn't need hardware acceleration (it doesn't transcode — Emby does), so running WatchParty on CORE is straightforward via iocage jail or a Docker-in-VM setup.

### Via iocage jail

```bash
iocage create -r LATEST -n emby-watchparty \
  ip4_addr="vnet0|192.168.1.50/24" \
  defaultrouter="192.168.1.1" \
  vnet="on" \
  boot="on"
iocage console emby-watchparty
```

Inside the jail:
```bash
pkg update
pkg install python39 py39-pip git
git clone https://github.com/Oratorian/emby-watchparty.git
cd emby-watchparty
pip install -r requirements.txt
cp .env.example .env
# edit .env with your Emby details
python app.py
```

Wrap `python app.py` in a startup script or rc.d service.

### Via a Linux VM

If you already have a Linux VM for Emby (Option 2 above), just run WatchParty in the same VM alongside Emby. Simpler than a jail.

## Monitoring transcode load on CORE

Standard FreeBSD tools work:

```bash
top -P          # per-core CPU usage
gstat -p        # disk I/O
systat -vmstat 1   # overall system
```

Watch for Emby's ffmpeg processes pegging cores. If all cores sit at 90%+, you're at capacity. Unlike Linux with QSV/NVENC, there's no GPU engine to check — it's all CPU on CORE.

## Realistic recommendation

If you're on CORE today and running more than 2 people in a watch party, migrating to SCALE (or a Linux VM) is worth the time. The capacity gain from enabling QSV/NVENC typically goes from 2 users to 6+ on the same hardware, for zero additional CPU cost. That's hard to beat with pure software scaling.

## Related pages

- [Hardware Requirements](Hardware-Requirements) — capacity math
- [TrueNAS SCALE](Deployment-TrueNAS-SCALE) — after migration
- [Troubleshooting](Troubleshooting) — playback issues
