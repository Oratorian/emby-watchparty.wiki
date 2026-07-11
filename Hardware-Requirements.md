# Hardware Requirements

Emby WatchParty capacity is limited by the **Emby server's** transcoding hardware, not by the watch-party app itself. How many concurrent users your hardware can support depends on which version you're running:

- **1.x (security-only support through 2026-12-31):** one shared transcode serves the whole party. Capacity is bounded by "can my server transcode one stream?" rather than by user count.
- **2.0 (current release):** each user gets an independent ffmpeg transcode on the Emby server, so capacity scales linearly with user count.

The numbers below cover both architectures so you can plan for whichever you're deploying.

## TL;DR - what hardware do I need?

**For 1.x (shared transcode):** any hardware that can transcode a single stream is enough. The party size doesn't multiply the transcode cost. Capacity is limited by the source bitrate and the single-stream ceiling of your encoder.

**For 2.0 (per-user transcodes):**

| Users | Hardware path |
|---|---|
| 1-2 users | Almost anything. Even a Raspberry Pi 4 with hardware-accelerated h264 encode can handle 2 users on 1080p content. |
| 3-6 users | Any CPU from the last ~8 years with QSV/NVENC/VAAPI. This is the sweet spot. |
| 6-10 users | Decent hardware encoder (Intel 10th gen+ iGPU, NVIDIA GTX 1660+, Arc A310+, Apple Silicon). |
| 10+ users | Dedicated encoder card (Arc A310/A380, NVIDIA T400/T600, or patched consumer NVENC). |

## Shared transcode vs per-user transcode

### 1.x - shared transcode

All users in a party consume the **same** HLS segments from a single `PlaySessionId`. Emby runs one ffmpeg process, produces one set of segments, and WatchParty serves them to every connected viewer. This is cheap on the server - 5 users cost the same as 1 user in terms of transcoding.

The tradeoff: everyone in the party is locked to the same audio track, subtitle track, and quality setting. When one user seeks, it affects the whole party (by design - it's a watch party). It also has a known race condition where concurrent seeks on the shared `PlaySessionId` can cause Emby to spawn overlapping ffmpeg processes with conflicting segment output. This is the main reason 2.0 moved to per-user transcodes.

### 2.0 - per-user transcodes

Each user gets:

- Their own Emby `PlaySessionId`
- Their own ffmpeg process on the Emby server
- Their own HLS segment directory
- Independent choice of audio track, subtitle track, and quality preset

Capacity now scales linearly with users - 3 users = 3 ffmpeg processes running concurrently. In exchange you get the silent per-user stream change (`change_streams`) without disturbing other users, clean seek behavior with no race conditions, and the late-joiner vote flow for alignment guarantees.

## Stream-copy vs real transcode: the capacity difference

In 2.0, WatchParty lets Emby decide per source: h264 within the bitrate cap gets stream-copied (near-zero CPU cost, just a container remux), everything else gets a real ffmpeg transcode. This is the default. See [Emby quirks we learned the hard way](https://github.com/Oratorian/emby-watchparty/blob/main/docs/Emby%20quirks%20we%20learned%20the%20hard%20way.md) for the full story.

The tradeoff of stream-copy is that the segments Emby produces inherit the source's original (often irregular) keyframe boundaries, and HLS.js does not always seek into wide-keyframe segments cleanly. A Skip Intro or a 30-second scrub-bar drag can restart playback from 0 on a stream-copied source.

The admin panel `FORCE_TRANSCODE` toggle puts `EnableAutoStreamCopy=false` on every HLS request, forcing Emby to real-encode every stream with uniform 6-second segments. The tradeoff is CPU/GPU load: with force-transcode on, every viewer costs a real ffmpeg process, and hardware acceleration goes from "nice to have" to "load-bearing." Plan capacity per-user with force-transcode on; with force-transcode off, most sources stream-copy and the numbers in this page overstate the load.

**Practical effect:** if you're planning hardware and you know you'll leave `FORCE_TRANSCODE` on for reliable seeks, use the numbers below as-is. If you'll leave it off (the default) and your library is mostly h264 within your cap, real transcoding load will be significantly lower than the numbers suggest.

## Real measurements: i9-9900K + UHD 630

The following numbers come from actual stress tests on a worst-case source - *Your Name* (2016) in 4K remux at 70+ Mbit/s with heavy x264 encoder settings baked into the bitstream (`subme=10`, `me_range=24`, large reference frame count). Normal party content (5-15 Mbps 1080p) will perform **significantly better**.

### Intel QuickSync (UHD 630 iGPU)

| Concurrent streams | Video engine | Render/3D | Power draw | Verdict |
|---|---|---|---|---|
| 2 | ~97% | ~71% | ~10 W | Clean |
| 3 | ~99% | ~90% | ~10 W | Clean |
| 4 | ~99% (saturated) | ~89% | ~10 W | Time-sliced, no stalls |

**Interpretation:** UHD 630 is ~2017 silicon. It handles 4 pathological 70 Mbit/s 4K streams without falling over. For normal 5-15 Mbps 1080p party content, expect 6+ concurrent users. The engine is content-dependent, not a fixed per-stream count.

### Software x264 (9900K, no QSV)

| Concurrent streams | CPU utilization | Temperature | Verdict |
|---|---|---|---|
| 4 | All 16 threads 70-90% | ~65 °C | Heavy but stable |
| 5 | All 16 threads ~90% | ~68 °C | Saturated, seeks still work |
| 6 | All 16 threads ~90% | ~70 °C | Stable, usable |

**Interpretation:** pure software x264 on a tuned 9900K handles 6 concurrent pathological streams without thermal throttling. For normal 5-15 Mbps content the same hardware likely manages 10+ users. The 9900K hits ~4.8 GHz all-core (with MCE / MultiCore Enhancement enabled on most Z-series boards), which is 300 MHz above Intel's published all-core boost.

### Head-to-head

- QSV: **~10 W**, CPU idle for everything else
- Software: **~150-180 W** package power, CPU mostly unavailable for other work
- Both paths: reliable seeking, no dropped frames at tested counts

If you have any iGPU available, **use it**. The capacity is similar at the tested loads, but QSV leaves your CPU free for the OS, other services, and any other workload on the same machine.

## Encoder availability by platform

| CPU / GPU | Encoder | Notes |
|---|---|---|
| Intel 5th gen+ desktop/laptop (Broadwell onward) | QSV via iGPU | Even "low-end" UHD graphics work. Check `vainfo` on Linux. |
| AMD APUs (Raven Ridge onward) and Ryzen with iGPU | VAAPI | Linux works well, Windows driver support varies. |
| NVIDIA GTX 600 series+ (discrete) | NVENC | Consumer cards capped at 3 concurrent streams by driver. See NVENC patch note below. |
| NVIDIA Quadro / Tesla / RTX A-series | NVENC (unlocked) | No concurrent stream limit. |
| Apple Silicon (M1/M2/M3) | VideoToolbox | Works out of the box. |
| Intel Arc A-series (A310/A380/A750/A770) | QSV (Xe gen) | 8-12+ concurrent 1080p h264 encodes. ~$100 for A310. |
| Raspberry Pi 4 | h264_v4l2m2m | ~2 concurrent 1080p. Limited but functional. |
| Server CPUs without iGPU (Xeon, EPYC without graphics) | Software only | Plan capacity accordingly or add a transcode card. |

### The NVENC patch

NVIDIA artificially caps consumer-tier GeForce cards at 3 concurrent NVENC sessions via the driver, regardless of the hardware's actual capability. The community-maintained NVENC patch ([keylase/nvidia-patch](https://github.com/keylase/nvidia-patch)) removes this cap. The patch works on Linux and Windows, is actively maintained, and is widely used in media-server deployments.

**Safety:** the patch modifies the driver's user-mode DLL / shared library. Worst case on a failed patch is the driver refuses to load until reverted - it does not damage hardware. NVIDIA occasionally breaks the patch with driver updates; check the project's release matrix before updating drivers.

Unpatched, a 3-user cap is enough for small watch parties. Patched, a 1660 Ti or similar can easily handle 8-12+ concurrent streams.

## Platform-specific reality checks

### Unraid users

Unraid deployments often repurpose consumer Intel or Ryzen systems. If your CPU has an iGPU (most non-F-suffix Intel chips, and AMD APUs), **you have hardware encoding available** even if you've never used it for display output. See [Deployment: Unraid](Deployment-Unraid) for how to pass `/dev/dri` into the Emby container.

### TrueNAS SCALE users

SCALE is Debian-based, so QSV/VAAPI/NVENC all work via the standard `/dev/dri` and NVIDIA runtime paths. See [Deployment: TrueNAS SCALE](Deployment-TrueNAS-SCALE).

### TrueNAS CORE users

CORE is FreeBSD. **QSV is not available** on FreeBSD - the Linux driver stack doesn't port. Options:

1. Migrate to SCALE for hardware encoding
2. Accept software-only transcoding (realistic for 1-3 users on a capable CPU)
3. Run Emby in a Linux VM on top of CORE with GPU passthrough

### Low-core N100 / Celeron mini-PCs

The N100 and similar small PCs have strong QSV (UHD 24EU, ~9th-11th gen equivalent) but only 4 CPU cores with no hyperthreading. Software fallback on these boxes is rough - expect 1-2 users max without hardware acceleration. **Enable QSV in Emby's transcoding settings** or capacity will be disappointing.

### Xeon servers without iGPU

Common on /r/homelab. Two paths:

1. **Stay software-only** - expect 2-4 users depending on CPU tier and content bitrate. A dual-socket E5-2690v4 will outperform a modern N100 here on raw thread count.
2. **Add a transcode card** - an Arc A310 (~$100 new, ~$70 used) or a low-profile Quadro T400 drops into any PCIe x8 slot and handles 8+ concurrent encodes with no CPU cost.

## Enabling hardware acceleration in Emby

Hardware acceleration is configured on the **Emby server**, not in WatchParty:

1. Emby web UI → **Settings** → **Transcoding**
2. **Hardware acceleration** → select `Intel QSV` / `NVENC` / `VAAPI` / `VideoToolbox` as appropriate
3. For NVENC: check **Enable Hardware Decoding** too (NVDEC + NVENC)
4. For Intel: on Linux, verify the container has `/dev/dri` access first

Restart the Emby server after changing these settings. Verify by starting a transcode and watching `ffmpeg` command line in the Emby dashboard - it should show `-c:v h264_qsv` / `h264_nvenc` / `h264_vaapi` instead of `libx264`.

## Benchmarking your setup

Rough process:

1. Start WatchParty, create a party, add yourself as one user
2. Note CPU % / GPU engine % during playback
3. Have friends join, or open additional browser windows as separate users
4. Scale up until you see buffering or dropped frames
5. That's your realistic ceiling for that source bitrate

Keep in mind this is source-bitrate-dependent. A party watching a 5 Mbps release will support 3-5x more concurrent users than a party watching a 70 Mbps remux on the same hardware.
