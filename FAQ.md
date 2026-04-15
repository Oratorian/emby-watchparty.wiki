# FAQ

Frequently-asked questions about Emby WatchParty.

## General

### Do all users need an Emby account?

No. Only the person running WatchParty needs Emby credentials — specifically **both an API key and a username/password**. The API key is used for administrative calls (library browsing, item lookup), but Emby only serves HLS streams to authenticated user sessions, which is why WatchParty also needs the username/password to acquire an access token.

Once WatchParty has those credentials configured in `.env`, other users just need a browser and the WatchParty URL. They don't authenticate against Emby at all — WatchParty proxies every stream using the configured user's session.

Practical effect: create a dedicated Emby user for WatchParty (separate from your personal account) so library access permissions can be scoped and you can revoke it independently if needed.

### Does Emby need to be exposed to the internet?

No, and you shouldn't expose it. WatchParty is specifically designed to keep your Emby server on your internal network. Only WatchParty itself needs to be reachable from the internet (or via VPN / Tailscale / etc. for private parties).

### Can I use WatchParty with Jellyfin?

Not officially tested, but the HLS transcoding API is largely shared between Emby and Jellyfin (Jellyfin forked from Emby). Most of WatchParty's logic should work against Jellyfin with minor adjustments. If you try it, please report results in an issue.

### What's the difference between WatchParty and Emby's built-in SyncPlay?

- **SyncPlay** requires every viewer to have their own Emby account and client. It's designed for households with multiple Emby users.
- **WatchParty** works for external friends who don't have Emby accounts. It uses a single Emby account to proxy streams to anonymous browser viewers.

WatchParty is for "I want to watch a movie with friends who aren't on my server". SyncPlay is for "my partner and I want to watch a movie together on two different TVs".

## Performance and capacity

### How many users can I support?

Depends on which version you're running **and** your Emby server's hardware.

**1.x (current release, shared transcode):** capacity is bounded by "can my server transcode one stream?" — the whole party consumes the same HLS segments from a single ffmpeg process. 5 users cost the same as 1. Any hardware that can transcode one stream can host a party of any size, as long as network bandwidth to your viewers holds up.

**2.0-Rework (per-user transcodes):** capacity scales linearly with user count. Rough numbers:

- **With hardware encoding (QSV/NVENC/VAAPI):** 4–10+ users comfortably on most modern hardware
- **Software-only:** 2–6 users depending on CPU tier and content bitrate

In both versions, the watch-party app itself is not a bottleneck — it just passes through HLS traffic. See [Hardware Requirements](Hardware-Requirements) for detailed numbers.

### Why does WatchParty use more CPU than Emby's web player?

WatchParty forces Emby to **real-encode** every stream instead of stream-copying. This is required for HLS.js to seek reliably (see [the quirks doc](https://github.com/Oratorian/emby-watchparty/blob/main/docs/Emby%20quirks%20we%20learned%20the%20hard%20way.md) for the technical reason).

On hardware-accelerated setups, the cost is near-zero. On software-only setups, the extra re-encode is significant. This is the price of reliable seeking with a standard HLS player.

### Does every user count as a full Emby transcode?

**Depends on the version.**

- **1.x (current release):** no. All users in a party share a single transcode and the same HLS segments. 5 users cost the same as 1 user in transcoding terms.
- **2.0-Rework:** yes. Each user gets their own `PlaySessionId` and their own ffmpeg process on the Emby server. 5 users = 5 concurrent transcodes.

The move to per-user transcodes in 2.0 is deliberate — it eliminates a race condition where concurrent seeks on the shared `PlaySessionId` could cause Emby to spawn overlapping ffmpeg processes, producing corrupted segments. The tradeoff is higher aggregate CPU load, which is why hardware acceleration matters more in 2.0.

### Can two users share a transcode to save CPU?

**In 1.x:** yes, by design. The whole party shares one transcode. This is cheap on the server but forces everyone to the same audio/subtitle/quality settings and has the concurrent-seek race condition.

**In 2.0:** no. Per-user transcodes are a deliberate architectural choice to eliminate the seek race and allow independent quality/audio/subtitle selection per user. The tradeoff is higher aggregate CPU load, which is why hardware acceleration becomes important.

If you want the shared-transcode behavior (cheaper server, locked-together settings) stay on 1.x. If you want independent per-user streams and clean seek handling, use 2.0 once it's released.

### Is Emby Premiere required?

**For hardware encoding, yes.** Emby locks the hardware acceleration options behind a Premiere subscription. Without it, Emby's UI shows the hardware options but actually transcodes in software.

**For WatchParty itself, no.** WatchParty doesn't check licenses. But if you're using WatchParty with more than 1–2 users and no Premiere, you're stuck on software encoding — which caps your capacity significantly.

If you don't want to buy Premiere, consider switching to Jellyfin (free, hardware encoding included).

## Deployment

### Which deployment method should I use?

- **Already running Docker on a Linux host:** use [Docker Compose](Deployment-Docker-Compose)
- **Unraid user:** use [Unraid deployment](Deployment-Unraid)
- **TrueNAS SCALE user:** use [SCALE deployment](Deployment-TrueNAS-SCALE)
- **TrueNAS CORE user:** see [CORE deployment](Deployment-TrueNAS-CORE) — you have tradeoffs to weigh
- **Bare metal / VM / other:** follow the [main README](https://github.com/Oratorian/emby-watchparty/blob/main/README.md) for manual installation

### Can I run WatchParty and Emby on different machines?

Yes. WatchParty just needs network access to Emby's HTTP port (default 8096). The two can be on completely separate hosts, VLANs, or even sites (via VPN). WatchParty doesn't care where Emby lives as long as it can reach the API.

### Should I put WatchParty behind a reverse proxy?

If you want HTTPS: yes. Caddy, Nginx, and Traefik all work. Remember to configure WebSocket support for the `/socket.io/` path — WatchParty uses WebSockets for real-time sync between users.

### Can I run multiple WatchParty instances?

Yes, each gets its own port and its own set of parties. They don't coordinate with each other. Useful if you want separate parties on separate domains, or for testing different versions.

## Features and functionality

### Can users create their own parties?

Yes. The first user to arrive creates a party and gets a 5-character room code. Share the code with friends, they join via the same URL with the code.

### Is there a chat feature?

Yes, built-in chat in every party. No moderation controls in the current release — anyone in the party can post, and there's no kick/ban/mute functionality. Keep the party code private to people you trust.

### Can we watch anything my Emby server has?

Any video that Emby can transcode to h264/aac. WatchParty forces h264 output (HLS.js limitation — Safari can do HEVC HLS but the other browsers can't). 99% of movies and shows work.

### Does it support 4K HDR content?

WatchParty transcodes to h264 1080p by default. True 4K HLS support would require h265 output, which breaks compatibility with Chrome/Firefox/Edge. HDR → SDR tonemapping works automatically via Emby's transcoder.

If you need 4K HDR for a small group and everyone's on Safari, you could theoretically configure higher quality presets — but that's not the default target.

### Can I skip intro/credits?

Yes. WatchParty has a "Skip Intro" button that appears as a CSS overlay on the video during the intro segment. The button uses Emby's intro detection data (chapter markers / intro timestamps) to know when to show itself and where to seek to. It was introduced around v1.4 and is one of the reasons WatchParty needs an Emby API key — the intro/chapter metadata is fetched via the authenticated API, not the public HLS endpoint.

Requirements:

- Your Emby server needs intro/chapter data for the content. For shows using plugins like [Intro Skipper](https://github.com/ConfusedPolarBear/intro-skipper) (Jellyfin) or Emby's built-in chapter extraction, this data is generated automatically.
- The file needs actual chapter markers or intro start/end markers. Raw untagged files won't show the button because there's no data to trigger it.

If the button doesn't appear when you expect it to, check Emby's item details — if Emby doesn't know where the intro is, WatchParty can't either.

### Does it work on mobile?

Yes. Safari on iOS, Chrome on Android. Brave on iOS has a subtitle bug in fullscreen mode — use Safari for iOS if you need subtitles.

## Watch-party flow

### What happens when someone joins late?

**In 2.0:** existing users get a vote modal asking if they want to let the latecomer in. If the vote passes, the movie restarts from the beginning for everyone (this is the only way to guarantee all users are on identical transcodes). If the vote fails or times out, the latecomer is rejected.

**In 1.x:** latecomers can join mid-playback but may be slightly offset from existing users due to keyframe rounding in Emby. Drift correction reduces this over time.

### What happens when someone pauses?

In both versions, anyone can pause/play/seek, and the action synchronizes to everyone else. The server is the authority on playback position, and all clients periodically sync to the server's clock.

### What happens when I seek?

Your seek is broadcast to everyone. In 2.0 each user's independent transcode handles the new position on their own, so the server just tells every client "jump to time X". HLS.js then requests the appropriate segments from each user's own transcode pipeline.

### Can we watch TV shows with auto-next-episode?

Yes. WatchParty has an **autoplay** toggle (sometimes called "binge mode") that automatically queues and plays the next episode in the library when the current one ends. Added around v1.4/1.5.

How it works:

- Toggle **Autoplay: ON** in the party UI
- When the video reaches its end, a countdown overlay appears showing the next episode
- If nobody cancels, the next episode auto-loads and starts playing for everyone in the party
- Cancel mid-countdown with the **Cancel** button to stay on the current video or pick something else manually

Autoplay uses Emby's library data to find the next item in sequence, so it works best for properly tagged TV shows where Emby knows the season/episode order. Movies and untagged content will stop at the end as expected (nothing to queue).

## Bugs and edge cases

### "Seeking doesn't work reliably"

Update to 1.6.3 or later. If you're on 2.0-Rework, the EnableAutoStreamCopy=false fix is already in. See [Troubleshooting](Troubleshooting) for more detail.

### "My drift correction keeps kicking in for one user"

In 2.0, drift correction compares each user's `video.currentTime` to the server's authoritative clock. If one user keeps drifting, it's usually network jitter or their device is slow to process segments. Check:

- Their network connection (WiFi signal strength, bandwidth)
- Their device's CPU usage (older phones/tablets can be decode-limited)
- Whether the quality preset is too high for their connection

### "The party exists but I can't join"

Party codes expire after the party ends. If you're getting "party not found", the party creator may have closed the tab or the server may have restarted.

### "I see errors about tokens / HLS segments returning 403"

WatchParty has optional HLS token validation. If `ENABLE_HLS_TOKEN_VALIDATION=true` is set but your frontend URL builder isn't including tokens correctly, you'll see 403s. Either configure the tokens correctly or disable validation for simpler setups.

## Contributing

### How do I report a bug?

GitHub issues on [Oratorian/emby-watchparty](https://github.com/Oratorian/emby-watchparty/issues). Include the info listed at the bottom of [Troubleshooting](Troubleshooting).

### How do I contribute code?

Fork the repo, create a branch, PR against `dev` (not `main`). Keep PRs focused on one change. The project is small enough that there's no formal contribution guide, but look at recent merged PRs for style conventions.

### How do I edit this wiki?

Click "Edit" at the top of any wiki page. Changes apply immediately — no review process. If you deployed WatchParty on hardware or a platform not yet documented here, please add your findings.

## Related pages

- [Home](Home)
- [Hardware Requirements](Hardware-Requirements)
- [Troubleshooting](Troubleshooting)
