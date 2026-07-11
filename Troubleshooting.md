# Troubleshooting

Common problems and what they actually mean. Organized by symptom.

> This page targets Watch Party **2.0**. For 1.x installs pinned
> to the `:legacy` Docker tag, code lives on the `legacy` branch
> of the main repo; the wiki content there predates 2.0 features
> like the host model, per-user transcodes, and the vote flow, so
> some symptoms and fixes here won't apply verbatim.

## Playback issues

### "Skip Intro / large scrub-bar seeks restart from 0"

The source file is being **stream-copied** (Emby's default when
the source is h264 within the bitrate cap), so its keyframes are
at the source's original spacing - often 10+ seconds apart. HLS.js
doesn't always seek into wide-keyframe segments cleanly, so a seek
that lands between keyframes can make the player restart from the
beginning.

**Fix:** flip the **Force Transcode** toggle in `/admin`. It puts
`EnableAutoStreamCopy=false` on every HLS request, so Emby always
re-encodes and produces uniform 6-second segments that HLS.js can
seek into reliably. The tradeoff is extra CPU/GPU load on the
Emby server - if you have hardware acceleration that's nearly
free; if you're CPU-only, you'll lose 1-2 concurrent-user slots.

If Force Transcode is on and seek still restarts from 0, check the
Emby active-transcode dashboard:

- If you see `-c:v copy` - something is overriding the flag. File
  an issue.
- If you see `-c:v libx264` / `h264_qsv` / `h264_nvenc` - the
  flag is working and the issue is elsewhere (network, Emby
  segment timing, HLS.js bug).

### "Playback stutters, buffers constantly, or drops frames"

**Usual cause:** Emby's transcode can't keep up with realtime.
ffmpeg is producing HLS segments slower than playback consumes
them. In 2.0 this is more common than 1.x because every viewer is
their own transcode session - five viewers = five concurrent
encodes.

**Diagnose:**

1. **Check Emby server CPU/GPU during playback**
   - Linux with iGPU: `intel_gpu_top` - if Video engine is at
     100% sustained, you're at QSV's ceiling
   - Linux with NVIDIA: `nvidia-smi dmon -s u` - `enc` column is
     NVENC load
   - Any OS: watch total CPU % - sustained 100% across all cores
     = software encoder overloaded
2. **Count concurrent transcodes in Emby** - dashboard shows all
   active sessions (in 2.0 you should see one per party member)
3. **Check the source file's bitrate** - 4K remux at 60+ Mbps is
   5-10x harder to decode than a 1080p web release

**Fixes:**

- Drop quality in the per-user quality dropdown (silent - won't
  pause the rest of the party)
- Reduce concurrent users
- Enable hardware acceleration if available (see
  [Hardware Requirements](Hardware-Requirements))
- If on a Xeon without iGPU, consider an Arc A310 transcode card
- For 4K remux content, expect lower concurrent user capacity

### "Video plays but audio is out of sync"

Typically this is browser-side, not Watch Party. Try:

1. Refresh the page
2. Switch browsers (Chrome > Firefox > Safari on desktop; Safari
   > Chrome on iOS)
3. Disable any browser extensions that might be intercepting media

If it persists across browsers and machines, it's likely an Emby
transcoding issue - check the source file's audio streams. Files
with DTS-HD MA or Atmos sometimes confuse the transcode selector.
Pick a specific audio track in the Audio dropdown instead of
relying on the default.

### "One user is seeing the wrong scene while others are fine"

This used to be the **late-joiner drift** issue: Emby rounds
`StartTimeTicks` to the nearest keyframe, so a late joiner's
segment 0 doesn't start at exactly the same PTS as everyone else.

**Fix in 2.0:** accept the late-joiner vote flow and restart from
the beginning. This gives everyone a fresh shared timing baseline.
If the vote fails, the late joiner is rejected and can try again
after the cooldown.

If someone is "wrong scene" mid-playback (not a late-join), it's
usually drift correction failing to catch them. Manual fix: have
them refresh the page (they'll rejoin via persistent `client_id`
without triggering a vote).

## Host / library lock issues

### "The library shows 'Party is locked' or 'Login to Become Host'"

The party has no host. Two ways this happens:

1. **Anonymous party creation** with `REQUIRE_LOGIN=false` (the
   default). The party starts LOCKED until any member clicks
   "Login to Become Host" and supplies their own Emby credentials.
2. **Host disconnected** and the 5-second grace window expired
   without them returning. If a video was playing when they left,
   the party stays in PLAYING-ONLY mode (the in-flight stream
   keeps running until it ends), then transitions to LOCKED.
   Any member can become the new host by logging in.

The host's Emby account is what touches your media, so pick a
trusted member with the right library scopes.

### "I am the host but my browser dropped me as host on refresh"

The host-reclaim grace window is 5 seconds. If your refresh
exceeded that, the party transitioned to LOCKED (or PLAYING-ONLY)
and you have to log in again. Causes that exceed 5 seconds:

- Slow page load (Cloudflare cold start, slow CDN, etc.)
- Browser stalled / hung mid-refresh
- Manual close + reopen of the tab (much slower than refresh)

If this happens frequently, raise it as an issue - the grace
window is fixed at 5s in code today but could become configurable
if there's a real-world need.

### "Late-joiner vote modal never resolves"

In beta9 and earlier, two bugs could leave a vote modal hanging:

- The watchdog cancelled its own task before emitting the result
- The selector tiebreak looked up a `client_id` in the sid-keyed
  votes map

Both fixed in beta9. If you're on beta9+ and still seeing this,
upgrade to the latest beta and report which build was running.

If you're stuck right now with the modal hanging, an existing user
explicitly voting (yes or no) usually unsticks it.

## CPU / performance issues

### "CPU is at 100% with just one user"

Hardware acceleration is not active. Emby is transcoding with
`libx264` (software) even if you have a capable iGPU or GPU.

**Verify:**

1. Emby dashboard → active transcode → click the transcode →
   check ffmpeg command
2. If you see `-c:v libx264`, hardware acceleration is not enabled

**Fix:**

1. Emby web UI → Settings → Transcoding → Hardware acceleration
2. Select the correct encoder for your hardware
3. **Restart Emby**
4. Verify again with a new transcode

If hardware acceleration is selected but ffmpeg still uses
libx264, the container doesn't have access to the GPU device. See
the relevant deployment guide:

- [Docker Compose](Deployment-Docker-Compose)
- [Unraid](Deployment-Unraid)
- [TrueNAS SCALE](Deployment-TrueNAS-SCALE)

Most common cause on Linux: `/dev/dri` not mounted, or wrong
render group GID.

### "Hardware acceleration is selected but Emby still uses software encoding"

Check, in order:

1. **Container can see the device:**
   ```bash
   docker exec emby ls -la /dev/dri
   ```
   If no output, the device isn't mounted. Fix your compose /
   Unraid / SCALE configuration.

2. **Container user can access the device:**
   ```bash
   docker exec emby sh -c 'vainfo 2>&1 | head -20'
   ```
   If you see permission denied, the render group GID is wrong.
   Check the host's render GID and update `group_add` / `GIDLIST`
   / `--group-add`.

3. **Drivers are installed in the container:** most Emby images
   include the right drivers. If you built a custom image, you
   may be missing `intel-media-va-driver` or NVIDIA runtime.

4. **NVIDIA specifically: `video` capability:**
   ```bash
   docker exec emby env | grep NVIDIA
   ```
   Should show `NVIDIA_DRIVER_CAPABILITIES=...,video,...`.
   Missing `video` = no NVENC/NVDEC even though CUDA works.

5. **Emby Premiere license:** Emby requires Premiere for hardware
   encoding. Without it, the UI shows the options but transcoding
   falls back to software silently. **This catches a lot of
   people.** Jellyfin (free fork) includes hardware encoding.

### "Only 2 users work before everything breaks"

Depending on your hardware, this might actually be your capacity
limit. Check [Hardware Requirements](Hardware-Requirements).

Common culprits:

- **N100 / Celeron mini-PC without QSV enabled:** 1-2 users max
  on software. Enable QSV.
- **Raspberry Pi:** 1-2 users max. Hardware encoding is limited.
- **Old Xeon (Sandy/Ivy Bridge era) without iGPU:** single-digit
  IPC per stream. Expect 2-3 users max.
- **High-bitrate source material:** even capable hardware chokes
  on 70+ Mbps 4K remux. Lower the source bitrate or use lower-
  quality releases for parties.

## Network / connection issues

### "Other users can't connect to the watch party"

Watch Party's FastAPI + uvicorn app needs to be reachable from
every user's browser. The Emby server doesn't need to be public -
Watch Party proxies all traffic.

**Check:**

1. Is the Watch Party port (default 5000) open in your firewall?
2. Are you behind CGNAT? Use Tailscale / ZeroTier / Headscale to
   create a shared overlay network.
3. Is your DNS pointing at the right IP?
4. Is Watch Party bound to `0.0.0.0` (all interfaces) and not
   `127.0.0.1` (localhost only)? Check `WATCH_PARTY_BIND` in
   `.env` and the startup logs.

**Do NOT expose Emby directly to the internet.** Watch Party is
designed so only Watch Party needs to be reachable - Emby stays on
your local network.

### "Users connect but disconnect randomly mid-movie"

Watch Party uses WebSockets. Some hosting setups or reverse
proxies break long-lived WebSocket connections.

**Fixes:**

- **Behind Nginx/Caddy/Traefik:** enable WebSocket proxying.
  Nginx example:
  ```nginx
  location /socket.io/ {
      proxy_pass http://watchparty:5000;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_read_timeout 3600s;
  }
  ```
- **Behind Cloudflare:** WebSockets work on free tier but
  aggressive idle timeouts apply. Consider Cloudflare Tunnel or
  a direct VPN.
- **Flaky client Wi-Fi:** nothing the server can fix.

### "WebSocket upgrade 404s when APP_PREFIX is set"

This was a bug in early 2.0 betas (pre-beta11) where the engineio
ASGI driver's `socketio_path` was set to the relative segment
(`socket.io`) but Starlette's Mount preserved the full URL path,
producing a startswith mismatch. **Fixed in beta11.** If you're
on a pre-beta11 image with `APP_PREFIX` set, upgrade.

### "Hard refresh of a nested SPA route gives 404s on /assets/*"

Also a pre-beta11 bug: Vite's relative-base asset URLs were
resolving against the current route depth instead of the SPA
root. Fixed in beta11 by injecting `<base href="${PREFIX}/">`
into the served `index.html`. Upgrade.

### "Stream loads but never plays (buffering forever)"

Usually means the first HLS segment isn't arriving. Check:

1. **Emby is reachable from the Watch Party container:**
   `docker exec emby-watchparty curl -I http://emby:8096`
   should return 200
2. **Emby API key is valid:** wrong key = 401s on segment requests
3. **Host hasn't hit Emby's stream limit:** Emby Premiere has
   concurrent-stream caps per user. In 2.0, every party member is
   a transcode session under the host's account, so a party of N
   counts as N concurrent streams on the host.
4. **HLS token validation matches:** if you've left
   `ENABLE_HLS_TOKEN_VALIDATION` on in `/admin` (default), every
   segment request needs the matching token. A reverse proxy that
   strips query strings breaks this.

## Configuration issues

### "Emby API key doesn't work"

API keys in Emby are created under **Settings** → **API Keys**
(admin-only section). Make sure:

- You're using an API key, not a user password.
- The key hasn't been revoked.
- Emby server URL includes the protocol (`http://` or `https://`).
- No trailing slash in the URL.

### "Avatars vanish every time the container restarts"

You're missing the `/app/data` and/or `/app/images/avatars` volume
mounts on the Watch Party container - these are new in 2.0 and not
needed in 1.x. Add them per the relevant deployment guide. Once
the mounts are in place, freshly-uploaded avatars persist across
restarts. **Existing avatars are not recoverable** - they were in
the now-wiped SQLite DB.

### "Default audio/subtitle tracks aren't selected"

Watch Party picks the default based on Emby's `Default` flag on
each stream. If multiple streams have the `Default` flag, or none
do, selection can be wrong.

**Workaround:** use the Audio / Subtitles dropdowns in the
controls strip to pick explicitly. Your selection is silent
(per-user transcode) and doesn't affect other party members.

### "Image-based subtitles (PGS/VobSub) don't appear"

PGS and VobSub are bitmap subtitles - HLS.js can't render them
natively. Watch Party detects these and sets
`SubtitleMethod=Encode` so Emby burns them into the video frames.

This takes effect at stream start - if you switch from text subs
to PGS mid-playback, the silent stream rebuild handles it
transparently (this is a 2.0 behaviour; in 1.x you had to refresh
the stream).

### "Text subtitles disappeared after I switched quality"

This was a pre-beta10 bug. Emby returns the same `media_source_id`
across transcode sessions for the same item, so the subtitle-
preload watcher early-outed on quality change. **Fixed in
beta10.** Upgrade.

## When to file a bug report

If you've tried the above and the issue persists, file an issue on
GitHub with:

1. **Watch Party version** (visible in `/version` page, or
   `backend/src/__init__.py` → `__version__`)
2. **Emby server version** (Emby dashboard → bottom of page)
3. **Deployment platform** (Docker Compose / Unraid / SCALE /
   bare metal)
4. **Hardware** (CPU, GPU, iGPU)
5. **Hardware acceleration status** (which encoder is Emby using?
   include the ffmpeg command line from a transcode)
6. **Source file details** (codec, bitrate, resolution -
   `mediainfo` output if possible)
7. **Browser + version**
8. **Logs** from both Watch Party and Emby during the failure
9. **APP_PREFIX value** (if set) - many edge cases are
   prefix-related

That's enough info to diagnose most problems without back-and-
forth.

## Related pages

- [Hardware Requirements](Hardware-Requirements)
- [FAQ](FAQ)
- [User Guide](User-Guide)
- Relevant deployment guide for your platform
