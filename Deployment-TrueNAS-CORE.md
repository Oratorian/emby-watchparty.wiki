# Deployment: TrueNAS CORE

TrueNAS CORE is the original FreeBSD-based TrueNAS. **Hardware-accelerated video encoding is not available on FreeBSD** for any of the encoders Watch Party benefits from (Intel QSV, NVIDIA NVENC, AMD VAAPI). This page covers the options.

> **Version note.** Examples target Watch Party **2.0**. To stay
> on 1.x, pin the image tag to `:legacy` (currently 1.6.7) instead
> of `:latest` - security-only maintenance through 2026-12-31. The
> CORE story hasn't changed meaningfully between 1.x and 2.0 -
> both require running Emby in a Linux VM (or accepting CPU-only
> transcoding) and running Watch Party itself somewhere that has
> a usable Python 3 + Node toolchain. The jail recipe below is
> heavier in 2.0 than 1.x because the frontend now needs to be
> built with Node before serving, so the Linux-VM-with-Docker
> path is the recommended one. If you're starting fresh on CORE
> today, seriously consider migrating to SCALE before investing
> in a CORE-specific deployment.
>
> The 2.0 breaking changes and required env vars (`SESSION_SECRET`,
> `SESSION_COOKIE_SECURE`, `CORS_ALLOWED_ORIGINS`, three required
> volume mounts) are documented in the
> [Docker Compose guide](Deployment-Docker-Compose) - apply those
> when running Watch Party inside your Linux VM.

## The core problem

FreeBSD does not have ports of:
- Intel's `iHD` / `i965` VAAPI drivers (no QuickSync)
- NVIDIA's NVENC userspace libraries (no NVENC)
- AMD's VAAPI (no VAAPI)

The hardware exists on your machine. FreeBSD just can't talk to it in the ways that ffmpeg needs. This is unlikely to change - the Linux media stack is massive and vendor-specific, and porting it to FreeBSD has never been a serious upstream effort.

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
5. **Install Emby in the VM** - use standard Linux install or Docker inside the VM
6. **Point WatchParty at the VM's IP** instead of a local container

This is significantly more complex than a native SCALE install. If you're not comfortable with bhyve device passthrough, migrating to SCALE is almost always easier.

### Option 3: Accept software-only transcoding

If you want to stay on CORE and avoid VM complexity, Emby will transcode on the CPU via libx264. Capacity per [Hardware Requirements](Hardware-Requirements):

| CPU | Concurrent users (normal content) |
|---|---|
| Xeon E3-1230 v2 (4c/8t, typical CORE box) | 1-2 users |
| Xeon E5-2690 v4 (14c/28t, high-end) | 4-6 users |
| EPYC 7313 (16c/32t, modern) | 6-8 users |
| Ryzen 5950X in NAS duty (16c/32t) | 6-10 users |

These are rough numbers for 5-15 Mbps 1080p content. For 4K remux content at 40+ Mbps, halve them.

## Watch Party container on CORE

Watch Party doesn't need hardware acceleration (it doesn't transcode - Emby does), so where you run it is decoupled from the GPU question.

### Recommended: Linux VM with Docker

If you already have a Linux VM for Emby (Option 2 above), just run the Watch Party container in the same VM alongside Emby. Standard Docker compose deployment (see [Deployment-Docker-Compose](Deployment-Docker-Compose)) inside the VM. This is the simplest 2.0 path on CORE.

### Via iocage jail (advanced)

2.0 ships a Vue 3 + TypeScript frontend that must be built with Node (via Vite) before the backend can serve it, plus FastAPI + uvicorn on the backend. A jail-based install needs Python 3.12+ and Node 22+ - neither is currently in the FreeBSD ports tree at the right versions, so this path involves manual toolchain work that's out of scope for this wiki. If you've done it successfully, please contribute the recipe.

The Docker image (`ghcr.io/oratorian/emby-watchparty:latest`) bakes both build steps into a single multi-stage build and is the lowest-friction install. Running that in a Linux VM is significantly easier than trying to reproduce the toolchain inside a jail.

## Monitoring transcode load on CORE

Standard FreeBSD tools work:

```bash
top -P          # per-core CPU usage
gstat -p        # disk I/O
systat -vmstat 1   # overall system
```

Watch for Emby's ffmpeg processes pegging cores. If all cores sit at 90%+, you're at capacity. Unlike Linux with QSV/NVENC, there's no GPU engine to check - it's all CPU on CORE.

## Realistic recommendation

If you're on CORE today and running more than 2 people in a watch party, migrating to SCALE (or a Linux VM) is worth the time. The capacity gain from enabling QSV/NVENC typically goes from 2 users to 6+ on the same hardware, for zero additional CPU cost. That's hard to beat with pure software scaling.

## Related pages

- [Hardware Requirements](Hardware-Requirements) - capacity math
- [TrueNAS SCALE](Deployment-TrueNAS-SCALE) - after migration
- [Troubleshooting](Troubleshooting) - playback issues
