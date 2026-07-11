# Emby Watch Party Wiki

Welcome! This wiki is the operator handbook and end-user guide for
**Emby Watch Party 2.0** - a synchronized watch-party frontend that
proxies HLS streams from your Emby server to a group of viewers who
all stay in sync.

The main repository is at
[Oratorian/emby-watchparty](https://github.com/Oratorian/emby-watchparty).
This wiki covers deployment, hardware planning, the end-user
experience, and troubleshooting. The code-level docs (REST OpenAPI,
Socket.IO event protocol, changelog) live in the repo itself.

> **Version note.** This wiki targets **2.0**. The 1.x line
> (1.0.0 → 1.6.7) is in security-only support through
> **2026-12-31** and pinned to the `legacy` branch + `:legacy`
> Docker tag. If you're running 1.x and not migrating yet, most of
> the *deployment* pages still apply (Docker / Unraid / TrueNAS
> mechanics are unchanged), but the *user experience* pages here
> describe 2.0 features that don't exist in 1.x (host model,
> per-user transcodes, late-join vote, multi-version playback,
> bitrate-granular quality, A-Z library bar, custom avatars).
> Unraid users: the CA catalog now carries two templates,
> `emby-watchparty` (2.0) and `emby-watchparty-legacy` (1.x). See
> the [Migration guide](https://github.com/Oratorian/emby-watchparty/blob/main/docs/Migration-HowTo.md)
> when you're ready to move.

## Start here

New to Emby Watch Party? Read these in order:

1. **[Hardware Requirements](Hardware-Requirements)** - how many
   concurrent users can your hardware support?
2. **Deployment guide for your platform:**
   - [Docker Compose](Deployment-Docker-Compose) - the generic path
   - [Unraid](Deployment-Unraid) - community template parameters
   - [TrueNAS SCALE](Deployment-TrueNAS-SCALE) - app catalog / K8s YAML
   - [TrueNAS CORE](Deployment-TrueNAS-CORE) - FreeBSD, software encoding only
3. **[User Guide](User-Guide)** - the party flow from a viewer's
   perspective: creating, joining, the late-joiner vote, per-user
   audio / subtitles / quality / version, chat, admin panel.
4. **[Troubleshooting](Troubleshooting)** - seeking, sync, CPU usage,
   capacity limits, host-leave / library-locked states.
5. **[FAQ](FAQ)** - recurring questions, including the 1.x → 2.0
   migration story.

## Reference: how transcoding works here

Emby Watch Party proxies Emby's HLS streams. **Each user in the
party gets their own ffmpeg transcode** on the Emby server (per-user
`PlaySessionId`, per-user segments). This is the central
architectural change in 2.0 vs 1.x: 1.x ran a single shared
transcode for the whole party (everyone watched the same audio /
subtitle / quality track from one ffmpeg process), 2.0 runs one per
viewer. Concurrent capacity is gated by your Emby server's
hardware, not by the watch-party app itself.

By default the watch-party app lets Emby decide whether to
**stream-copy** or **real-encode** per source: h264 within the
bitrate cap is stream-copied (cheap, but seeking into the wide
keyframe boundaries of stream-copied content can stall on HLS.js).
For deployments where Skip Intro or scrub-bar seeks must work
reliably even on stream-copied content, the admin panel has a
`FORCE_TRANSCODE` toggle that puts `EnableAutoStreamCopy=false` on
every HLS request - forcing a real re-encode with uniform 6-second
segments. The tradeoff is extra CPU/GPU cost. See
[FAQ](FAQ#why-does-watchparty-use-cpu-when-emby-stream-copies)
for the long version.

If your Emby server has hardware encoding (Intel QSV, NVIDIA NVENC,
AMD VAAPI, Apple VideoToolbox), the cost of forced re-encoding is
near-zero. On CPU-only servers you need to plan capacity per user.

Background reading:
[Emby quirks we learned the hard way](https://github.com/Oratorian/emby-watchparty/blob/main/docs/Emby%20quirks%20we%20learned%20the%20hard%20way.md)
- the rant / technical-findings doc that spawned this wiki.

## What changed in 2.0

A short, no-detail summary so you can decide whether to migrate now
or stay on 1.x for a bit longer. The full per-beta breakdown is in
the [CHANGELOG](https://github.com/Oratorian/emby-watchparty/blob/main/CHANGELOG.md).

- **Per-user transcodes.** Each viewer has their own audio
  language, subtitle track, bitrate / quality, and (when the file
  has alternates) version. Changes are silent - they don't pause
  the rest of the party.
- **Host-provider auth model.** Every party has a host: the
  Emby-authenticated member whose token signs every Emby call.
  Three-state lock (UNLOCKED / PLAYING-ONLY / LOCKED). The host's
  Emby credentials never leave their browser.
- **Late-joiner vote.** Joining a party mid-playback triggers a
  vote among existing members. Pass → restart from segment 0 so
  everyone is exactly in sync. Fail → joiner is rejected.
- **Multi-version playback.** When Emby has more than one file
  for an item (theatrical / director's cut, mp4 / mkv, 4K HDR /
  1080p), the selector picks one in the library and that version
  is locked party-wide.
- **Bitrate-granular quality.** Admin chooses exactly which
  bitrates per resolution are exposed in the per-user quality
  dropdown. Default mirrors Emby's own table.
- **Reverse-proxy support.** `APP_PREFIX=/watchparty` again works
  end-to-end (was 1.x's flag, broken on the rewrite, back in
  beta11).
- **Visual refresh.** "Refined Cyber" design language -
  cyan/magenta/violet palette, glass surfaces, chip/pill controls,
  iOS-style A-Z library jump bar, live equalizer badge on the
  currently-playing item.
- **Custom avatars.** Upload / Gravatar / recover-by-3-words. No
  email registration. Identity is an opaque UUID stored in
  IndexedDB; recovery codes are bcrypt-at-rest.

## Contributing

Found a deployment quirk, a capacity number for new hardware, a
gotcha that bit you for hours? Edit the relevant wiki page directly
(the "Edit" button at the top of any page). There's no review
process for wiki edits - keep it accurate and the issue tracker
will catch regressions.

For code changes, use the usual fork → PR flow on the main repo.
The project is small enough that there's no formal contribution
guide; recent merged PRs are the style reference.
