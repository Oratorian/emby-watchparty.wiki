# FAQ

Frequently-asked questions about Emby Watch Party.

> This page is written from the **2.0** perspective (1.x is in
> security-only support through 2026-12-31). Where 1.x and 2.0
> differ meaningfully, both are called out.

## General

### Do all users need an Emby account?

No. Watch Party has a **host-provider** auth model: one party
member promotes themselves to host by clicking "Login to Become
Host" inside the party and supplying their own Emby credentials.
The host's Emby `access_token` then signs every Emby call for the
whole party - library browses, video playback, all of it. Everyone
else in the party is anonymous from Emby's perspective; their only
identity to Emby is "another HLS connection on the host's
session." Nobody else needs an Emby account at all.

Practical effect: create a dedicated Emby user for whoever will be
host so library access permissions can be scoped to what you're
comfortable sharing, and so you can revoke it independently of
your personal account.

### Does Emby need to be exposed to the internet?

No, and you shouldn't expose it. Watch Party is specifically
designed to keep your Emby server on your internal network. Only
Watch Party itself needs to be reachable from the internet (or via
VPN / Tailscale / etc. for private parties).

### Can I use Watch Party with Jellyfin?

Not officially tested. The HLS transcoding API is largely shared
between Emby and Jellyfin (Jellyfin forked from Emby), so most of
Watch Party's logic should work against Jellyfin with minor
adjustments. The host-auth flow uses Emby's
`/Users/AuthenticateByName` endpoint specifically - Jellyfin's
equivalent should be compatible. If you try it, please report
results in an issue.

### What's the difference between Watch Party and Emby's built-in SyncPlay?

- **SyncPlay** requires every viewer to have their own Emby
  account and client. It's designed for households where everyone
  already has Emby accounts.
- **Watch Party** works for external friends who don't have Emby
  accounts. One member becomes host (with their own credentials),
  everyone else is anonymous to Emby and is identified only by a
  display name and persistent browser UUID.

Watch Party is for "I want to watch a movie with friends who
aren't on my server." SyncPlay is for "my partner and I want to
watch a movie together on two different TVs."

## Performance and capacity

### How many users can I support?

Capacity in 2.0 scales linearly with user count because every
viewer gets their own ffmpeg transcode on the Emby server. Rough
numbers:

- **With hardware encoding (QSV / NVENC / VAAPI):** 4-10+ users
  comfortably on most modern hardware
- **Software-only:** 2-6 users depending on CPU tier and content
  bitrate

In both versions, the watch-party app itself is not a bottleneck -
it just passes through HLS traffic. See
[Hardware Requirements](Hardware-Requirements) for detailed numbers.

If you're on 1.x and considering 2.0, note that 1.x's
shared-transcode model meant 5 users cost the same as 1 user
(everyone watched the same ffmpeg output). 2.0 ditched that for
per-user transcodes; this is a deliberate architectural choice -
see [Why per-user transcodes?](#why-per-user-transcodes) below.

### Why does Watch Party use CPU when Emby stream-copies?

2.0 defaults to **letting Emby decide**: h264 within the bitrate
cap gets stream-copied (no re-encode), non-h264 or out-of-cap
sources get real-encoded. This is much friendlier on the Emby
server than 1.x was, where every stream was forced to re-encode.

The tradeoff: stream-copied content keeps the source's original
keyframe spacing, which can be 10+ seconds apart. HLS.js doesn't
always seek into those wide keyframes cleanly, so a Skip Intro
button press or a large scrub-bar drag can occasionally restart
playback from 0. If that bites you, flip the **Force Transcode**
toggle in `/admin` - it puts `EnableAutoStreamCopy=false` on every
HLS request and Emby produces uniform 6-second segments at the
cost of always running a real encode.

### Why per-user transcodes?

The 1.x shared-transcode model had two architectural problems:

1. **Concurrent seek race.** When two users in the party seeked at
   nearly the same time, both clients sent seek-time tokens to
   Emby's `PlaySessionId`. Emby could spawn overlapping ffmpeg
   processes producing corrupted segments.
2. **Locked-together settings.** All users had to watch the same
   audio track, subtitle, and quality. Someone on hotel Wi-Fi
   couldn't drop their quality without dragging the rest of the
   party down with them. Someone who wanted English audio while
   the room watched the Japanese original couldn't.

Per-user transcodes solve both: each user has their own
`PlaySessionId` and their own ffmpeg, and `change_streams` events
update only the requesting user's stream silently. The cost is
higher aggregate CPU load on the Emby server - which is why
hardware acceleration matters more in 2.0.

### Is Emby Premiere required?

**For hardware encoding, yes.** Emby locks hardware acceleration
behind a Premiere subscription. Without it, Emby's UI shows the
hardware options but actually transcodes in software.

**For Watch Party itself, no.** Watch Party doesn't check Emby
licenses. But if you're using Watch Party with more than 1-2 users
and no Premiere, you're stuck on software encoding - which caps
your capacity significantly.

If you don't want to buy Premiere, consider switching to Jellyfin
(free, hardware encoding included). Watch Party hasn't been
officially tested against Jellyfin but the HLS API is mostly
shared.

## Deployment

### Which deployment method should I use?

- **Already running Docker on a Linux host:** use
  [Docker Compose](Deployment-Docker-Compose)
- **Unraid user:** use [Unraid deployment](Deployment-Unraid)
- **TrueNAS SCALE user:** use [SCALE deployment](Deployment-TrueNAS-SCALE)
- **TrueNAS CORE user:** see [CORE deployment](Deployment-TrueNAS-CORE) - you have tradeoffs to weigh
- **Bare metal / VM / other:** follow the [main README](https://github.com/Oratorian/emby-watchparty/blob/main/README.md) for manual installation

### Can I run Watch Party and Emby on different machines?

Yes. Watch Party just needs network access to Emby's HTTP port
(default 8096). The two can be on completely separate hosts,
VLANs, or even sites (via VPN). Watch Party doesn't care where
Emby lives as long as it can reach the API.

### Should I put Watch Party behind a reverse proxy?

If you want HTTPS: yes. Caddy, Nginx, and Traefik all work.
Remember to configure WebSocket support for the `/socket.io/`
path - Watch Party uses WebSockets for real-time sync between
users.

If you want to serve Watch Party at a subpath (e.g.
`https://example.com/watchparty/`), set `APP_PREFIX=/watchparty`
in `.env` and **do not strip the prefix in your reverse proxy** -
the backend mounts itself under that prefix end-to-end.

### Can I run multiple Watch Party instances?

Yes, each gets its own port and its own set of parties. They
don't coordinate with each other. Useful if you want separate
parties on separate domains, or for testing different versions
side-by-side.

## Features and functionality

### Can users create their own parties?

Yes. Any visitor to the home page can click "Create Party" and get
a 6-character room code. Share the code with friends, they join
via the same URL with the code. Whether the room creator becomes
host immediately depends on the `REQUIRE_LOGIN` admin setting:
when on, party creation requires Emby credentials (creator is
host atomically); when off (default), creation is anonymous and
any member can become host later by clicking "Login to Become Host."

### Is there a chat feature?

Yes, built-in chat in every party. No moderation controls in the
current release - anyone in the party can post, and there's no
kick/ban/mute functionality. Keep the party code private to
people you trust.

Each member can set their own avatar (upload an image, link a
Gravatar by email, or restore a previously-set avatar with their
three-word recovery code). The avatar UUID is stored in
IndexedDB / localStorage so it persists across refreshes.

### Can we watch anything my Emby server has?

Any video that Emby can transcode to h264/aac. Watch Party forces
h264 output (HLS.js limitation - Safari can do HEVC HLS but the
other browsers can't). 99% of movies and shows work.

### Does it support 4K HDR content?

Watch Party transcodes to h264 1080p by default. True 4K HLS
support would require h265 output, which breaks compatibility
with Chrome / Firefox / Edge. HDR → SDR tonemapping works
automatically via Emby's transcoder.

If you need 4K HDR for a small group and everyone's on Safari,
you could theoretically configure higher-bitrate quality presets
in `/admin` (the bitrate-granular quality picker lets you expose
specific bitrates per resolution) - but that's not the default
target.

### How does multi-version playback work?

When Emby has more than one source file for an item (theatrical /
director's cut, mp4 / mkv, 4K HDR / 1080p - anything that shows up
in Emby's "Versions" dropdown), the library shows a small picker
modal when the selector clicks the item. They pick one file, and
**that version is locked party-wide for the playback**. Audio /
subtitle / quality changes after the fact don't switch versions;
late joiners and vote-pass restarts land on the same source.

This is one decision per video, made at select time, by the
person picking - same model as Emby's own clients.

### Can I skip intro/credits?

Yes. Watch Party has a "Skip Intro" button that appears as a CSS
overlay during the intro segment. The button uses Emby's intro
detection data (chapter markers / intro timestamps) to know when
to show itself and where to seek to.

Requirements:

- Your Emby server needs intro/chapter data for the content. For
  shows using plugins like
  [Intro Skipper](https://github.com/ConfusedPolarBear/intro-skipper),
  this data is generated automatically.
- The file needs actual chapter markers or intro start/end
  markers. Raw untagged files won't show the button because
  there's no data to trigger it.

If the button doesn't appear when you expect it to, check Emby's
item details - if Emby doesn't know where the intro is, Watch
Party can't either.

### Are there jump-back / jump-forward buttons?

Yes. The controls strip has `-30s` / `-10s` / `+10s` / `+30s`
buttons next to Skip Intro. Each click is a relative seek (clamped
to `[0, runtime]`) that goes through the same socket seek path as
Skip Intro, so the server broadcast drives the seek for the whole
party rather than the clicker seeking ahead locally first.

### Does it work on mobile?

Yes. Safari on iOS, Chrome on Android. The chat panel slides in
over the video on narrow screens with a tap-to-dismiss backdrop.
Brave on iOS has a subtitle bug in fullscreen mode - use Safari
on iOS if you need subtitles.

## Watch-party flow

### What happens when someone joins late?

Existing users get a vote modal asking if they want to let the
latecomer in. If the vote passes, the video restarts from the
beginning for everyone (this is the only way to guarantee all
users are on identical transcodes - Emby rounds late-join start
times to the nearest keyframe, which can be 15-20s off from the
party clock). If the vote fails or times out, the latecomer is
rejected and the party enters a 30-second cooldown to prevent
URL-spam griefing.

A page refresh by an existing party member does NOT trigger a
vote - the persistent `client_id` in localStorage identifies them
as a known rejoiner.

### What happens when someone pauses?

Anyone can pause/play/seek, and the action synchronizes to
everyone else. The server is the authority on playback position;
all clients periodically send heartbeats and the server snaps any
client that drifts by more than 3 seconds back into line via a
`drift_correction` event.

### What happens when I seek mid-playback?

The party briefly pauses while everyone buffers at the new
position (a ready-check overlay shows who's ready and who's still
loading), then resumes once every member has reported ready. This
prevents the "I scrubbed but Andrew is still on the previous
scene" problem.

### Can we watch TV shows with auto-next-episode?

Yes. Binge-watching is a two-tier feature in 2.0:

1. **Admin toggle** (`BINGE_WATCH_ENABLED` in `/admin`, default off).
   When off, the feature is completely hidden. When on, hosts can
   opt in per session.
2. **Host per-session toggle** - a "Binge ON/OFF" pill in the
   control strip appears while an Episode is playing. Clicking it
   flips the room-wide flag. Movies and standalones hide the pill.

With binge armed, the next episode auto-advances after the current
one ends. A countdown card overlays the player showing the next
episode's title + episode number + a live progress bar. **Anyone**
in the room can hit Cancel during the countdown window. The
countdown length is tunable via `BINGE_WATCH_COUNTDOWN_SECONDS` in
`/admin` (default 4).

The library card that's queued up next also shows a magenta NEXT
badge from the moment the host arms binge - not just during the
countdown - so the room can see what's coming.

End-of-season is handled: when the current episode is the last in
its season, no advance is queued. The library auto-opens with a
"Season finished - pick another from the library" chat line so the
host can pick the next season or a different show.

## Bugs and edge cases

### "Seeking restarts from 0 / Skip Intro restarts from 0"

The source file is being stream-copied (default behaviour in 2.0)
and HLS.js can't seek into its wide keyframe boundaries cleanly.
Flip the **Force Transcode** toggle in `/admin` to put
`EnableAutoStreamCopy=false` on every HLS request - Emby will
produce uniform 6-second segments at the cost of extra CPU/GPU
load.

### "My drift correction keeps kicking in for one user"

Drift correction compares each user's `currentTime` to the
server's authoritative clock. If one user keeps drifting, it's
usually network jitter or their device is slow to process
segments. Check:

- Their network connection (Wi-Fi signal strength, bandwidth)
- Their device's CPU usage (older phones / tablets can be
  decode-limited)
- Whether the quality preset is too high for their connection
  (try dropping their quality to something the device can keep up
  with - per-user quality changes are silent)

### "The library shows 'Party is locked'"

The party has no host (the original host disconnected and the
5-second grace window expired, OR the party was created
anonymously and nobody has logged in yet). Any party member can
unlock by clicking "Login to Become Host" and supplying their own
Emby credentials.

If the lock fires during a video playback, the in-flight stream
keeps running until it ends naturally (PLAYING-ONLY state), at
which point the library re-locks.

### "I see errors about tokens / HLS segments returning 403"

Watch Party has optional HLS token validation
(`ENABLE_HLS_TOKEN_VALIDATION=true` in `/admin`, on by default).
If your reverse proxy is rewriting or stripping the `?token=...`
query parameter, you'll see 403s. Either fix the proxy to
preserve query strings, or disable token validation in `/admin`
for simpler setups.

### "The vote modal is blocking my screen"

That's intentional - the modal is blocking until you vote or the
timeout (default 20s) expires. Click **Accept** or **Decline** to
dismiss it.

## Contributing

### How do I report a bug?

GitHub issues on
[Oratorian/emby-watchparty](https://github.com/Oratorian/emby-watchparty/issues).
Include the info listed at the bottom of
[Troubleshooting](Troubleshooting).

### How do I contribute code?

Fork the repo, create a branch, PR against `main` (the 2.0 line).
For 1.x security fixes only, PR against `legacy`. Keep PRs focused
on one change. See [CONTRIBUTING.md](https://github.com/Oratorian/emby-watchparty/blob/main/CONTRIBUTING.md)
for the current guide, or look at recent merged PRs for style
conventions.

### How do I edit this wiki?

Click "Edit" at the top of any wiki page. Changes apply
immediately - no review process. If you deployed Watch Party on
hardware or a platform not yet documented here, please add your
findings.

## Related pages

- [Home](Home)
- [User Guide](User-Guide)
- [Hardware Requirements](Hardware-Requirements)
- [Troubleshooting](Troubleshooting)
