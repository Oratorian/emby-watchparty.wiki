# Emby WatchParty Wiki

Welcome! This wiki is the operator handbook for **Emby WatchParty** — a synchronized watch-party frontend that proxies HLS streams from your Emby server to a group of viewers who all stay in sync.

The main repository is at [Oratorian/emby-watchparty](https://github.com/Oratorian/emby-watchparty). This wiki covers deployment, hardware planning, and troubleshooting. The code-level docs (API, architecture, changelog) live in the repo itself.

## Start here

New to Emby WatchParty? Read these in order:

1. **[Hardware Requirements](Hardware-Requirements)** — how many concurrent users can your hardware support?
2. **Deployment guide for your platform:**
   - [Docker Compose](Deployment-Docker-Compose) — the generic path
   - [Unraid](Deployment-Unraid) — community template parameters
   - [TrueNAS SCALE](Deployment-TrueNAS-SCALE) — app catalog / K8s YAML
   - [TrueNAS CORE](Deployment-TrueNAS-CORE) — FreeBSD, software encoding only
3. **[Troubleshooting](Troubleshooting)** — seeking, CPU usage, capacity limits
4. **[FAQ](FAQ)** — recurring questions

## Why a wiki (and why this one exists)

The watch-party app went through three patch releases (v1.6.1–v1.6.3) chasing a subtle Emby HLS seek bug. Along the way we ran stress tests on an i9-9900K + UHD 630 system and discovered that the real-world hardware story — who runs what, how much it transcodes, where the ceilings actually are — is very different from the theoretical numbers in the codebase comments.

The wiki lets users who figure out a deployment quirk (Unraid template tweak, specific CPU model capacity, container device-passthrough gotcha) contribute that knowledge back without needing a code PR. If you've deployed this on hardware or a platform not documented here, please add it.

## Reference: how transcoding works here

Emby WatchParty proxies Emby's HLS streams. Every user in the party gets their **own** ffmpeg transcode on the Emby server (per-user `PlaySessionId`, per-user segments). This is why concurrent capacity is gated by your Emby server's hardware, not by the watch-party app itself.

The watch-party app forces Emby to **real-encode** every stream (not stream-copy) via the `EnableAutoStreamCopy=false` flag. This guarantees seeking works reliably with HLS.js, but means every user counts as a full transcode session. If your Emby server has hardware encoding (Intel QSV, NVIDIA NVENC, AMD VAAPI, Apple VideoToolbox), the cost is near-zero. On CPU-only servers you need to plan capacity.

Background reading: [Emby quirks we learned the hard way](https://github.com/Oratorian/emby-watchparty/blob/main/docs/Emby%20quirks%20we%20learned%20the%20hard%20way.md) — the rant/technical-findings doc that spawned this wiki.

## Contributing

Found a deployment quirk, a capacity number for different hardware, or a fix for a common error? Edit the relevant wiki page directly (the "Edit" button at the top of any page). There's no review process for wiki edits — keep it accurate and we'll catch regressions through issue reports.

For code changes, use the usual fork → PR flow on the main repo.
