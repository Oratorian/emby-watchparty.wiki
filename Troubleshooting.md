# Troubleshooting

Common problems and what they actually mean. Organized by symptom.

## Playback issues

### "Seeking jumps to the wrong scene or shows 404 errors"

**Cause:** you're running a WatchParty version before 1.6.3, which didn't force Emby to re-encode. Emby was stream-copying h264 sources and HLS.js was getting segments with irregular real durations despite uniform playlist timings.

**Fix:** update to **1.6.3 or later**. The fix is the `EnableAutoStreamCopy=false` flag added in that version. No configuration needed on your end — it's automatic now.

If you're already on 1.6.3+ and still seeing this, check the ffmpeg command Emby is running (Emby dashboard → Active transcodes):
- If it shows `-c:v copy`, something is overriding the flag. File an issue.
- If it shows `-c:v libx264` or `-c:v h264_qsv` / `h264_nvenc`, the flag is working and the issue is elsewhere (network, Emby segment timing, HLS.js bug).

### "Playback stutters, buffers constantly, or drops frames"

**Usual cause:** Emby's transcode can't keep up with realtime. ffmpeg is producing HLS segments slower than playback consumes them.

**Diagnose:**

1. **Check Emby server CPU/GPU during playback**
   - Linux with iGPU: `intel_gpu_top` — if Video engine is at 100% sustained, you're at QSV's ceiling
   - Linux with NVIDIA: `nvidia-smi dmon -s u` — `enc` column is NVENC load
   - Any OS: watch total CPU % — sustained 100% across all cores = software encoder overloaded
2. **Count concurrent transcodes in Emby** — dashboard shows all active sessions
3. **Check the source file's bitrate** — 4K remux at 60+ Mbps is 5–10x harder to decode than a 1080p web release

**Fixes:**
- Reduce concurrent users or drop quality in the quality selector
- Enable hardware acceleration if available (see [Hardware Requirements](Hardware-Requirements))
- If on a Xeon without iGPU, consider an Arc A310 transcode card
- For 4K remux content, expect lower concurrent user capacity

### "Video plays but audio is out of sync"

Typically this is browser-side, not WatchParty. Try:

1. Refresh the page
2. Switch browsers (Chrome > Firefox > Safari on desktop; Safari > Chrome on iOS)
3. Disable any browser extensions that might be intercepting media

If it persists across browsers and machines, it's likely an Emby transcoding issue — check the source file's audio streams. Files with DTS-HD MA or Atmos sometimes confuse the transcode selector. Pick a specific audio track in WatchParty's audio dropdown instead of relying on the default.

### "One user is seeing the wrong scene while others are fine"

This is the **late-joiner drift** issue in WatchParty 2.0. A user joining a party mid-playback gets their own Emby transcode starting at `StartTimeTicks=<party_time>`, but Emby rounds that to the nearest keyframe, so the late joiner's segment 0 doesn't start at exactly the same PTS as everyone else.

**Fix in 2.0:** accept the late-joiner vote flow and restart from the beginning. This gives everyone a fresh shared timing baseline. If the vote fails, the late joiner is rejected.

**For pre-2.0 branches:** there's no clean fix — late joiners will always be slightly offset from the existing party. Workaround: have the late joiner manually seek to match the existing users.

## CPU / performance issues

### "CPU is at 100% with just one user"

Hardware acceleration is not active. Emby is transcoding with `libx264` (software) even if you have a capable iGPU or GPU.

**Verify:**

1. Emby dashboard → active transcode → click the transcode → check ffmpeg command
2. If you see `-c:v libx264`, hardware acceleration is not enabled

**Fix:**

1. Emby web UI → Settings → Transcoding → Hardware acceleration
2. Select the correct encoder for your hardware
3. **Restart Emby**
4. Verify again with a new transcode

If hardware acceleration is selected but ffmpeg still uses libx264, the container doesn't have access to the GPU device. See the relevant deployment guide:
- [Docker Compose](Deployment-Docker-Compose)
- [Unraid](Deployment-Unraid)
- [TrueNAS SCALE](Deployment-TrueNAS-SCALE)

Most common cause on Linux: `/dev/dri` not mounted, or wrong render group GID.

### "Hardware acceleration is selected but Emby still uses software encoding"

Check, in order:

1. **Container can see the device:**
   ```bash
   docker exec emby ls -la /dev/dri
   ```
   If no output, the device isn't mounted. Fix your compose / Unraid / SCALE configuration.

2. **Container user can access the device:**
   ```bash
   docker exec emby sh -c 'vainfo 2>&1 | head -20'
   ```
   If you see permission denied, the render group GID is wrong. Check the host's render GID and update `group_add` / `GIDLIST` / `--group-add`.

3. **Drivers are installed in the container:**
   - Most Emby images include the right drivers. If you built a custom image, you may be missing `intel-media-va-driver` / `nvidia-container-toolkit` runtime.

4. **NVIDIA specifically: `video` capability:**
   ```bash
   docker exec emby env | grep NVIDIA
   ```
   Should show `NVIDIA_DRIVER_CAPABILITIES=...,video,...`. Missing `video` = no NVENC/NVDEC even though CUDA works.

5. **Emby Premiere license:**
   Emby requires a Premiere subscription for hardware encoding. Without it, the UI shows the options but transcoding falls back to software silently. **This catches a lot of people.** Jellyfin (free) includes hardware encoding.

### "Only 2 users work before everything breaks"

Depending on your hardware, this might actually be your capacity limit. Check [Hardware Requirements](Hardware-Requirements).

Common culprits:
- **N100 / Celeron mini-PC without QSV enabled**: 1–2 users max on software. Enable QSV.
- **Raspberry Pi**: 1–2 users max. Hardware encoding is limited.
- **Old Xeon (Sandy/Ivy Bridge era) without iGPU**: single-digit IPC per stream. Expect 2–3 users max.
- **High-bitrate source material**: even capable hardware chokes on 70+ Mbps 4K remux. Lower the source bitrate or use lower-quality releases for parties.

## Network / connection issues

### "Other users can't connect to the watch party"

WatchParty's Flask/FastAPI app needs to be reachable from every user's browser. The Emby server doesn't need to be public — WatchParty proxies all traffic.

**Check:**

1. Is the WatchParty port (default 5000) open in your firewall?
2. Are you behind CGNAT? Use Tailscale/ZeroTier/Hamachi to create a shared overlay network.
3. Is your DNS pointing at the right IP?
4. Is WatchParty bound to `0.0.0.0` (all interfaces) and not `127.0.0.1` (localhost only)? Check the startup logs.

**Do NOT expose Emby directly to the internet.** WatchParty is designed so only WatchParty needs to be reachable — Emby stays on your local network.

### "Users connect but disconnect randomly mid-movie"

WatchParty uses WebSockets. Some hosting setups or reverse proxies break long-lived WebSocket connections.

**Fixes:**

- **Behind Nginx/Caddy/Traefik:** enable WebSocket proxying. Nginx example:
  ```nginx
  location /socket.io/ {
      proxy_pass http://watchparty:5000;
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_read_timeout 3600s;
  }
  ```
- **Behind Cloudflare:** WebSockets work on free tier but aggressive idle timeouts apply. Consider Cloudflare Tunnel or a direct VPN.
- **Flaky client Wi-Fi:** nothing the server can fix.

### "Stream loads but never plays (buffering forever)"

Usually means the first HLS segment isn't arriving. Check:

1. **Emby is reachable from the WatchParty container:** `docker exec emby-watchparty curl -I http://emby:8096` should return 200
2. **Emby API key is valid:** wrong key = 401s on segment requests
3. **User hasn't hit Emby's stream limit:** Emby Premiere has concurrent-stream caps per user
4. **HLS token validation matches:** if you've set `ENABLE_HLS_TOKEN_VALIDATION=true`, every segment request needs the matching token

## Configuration issues

### "Emby API key doesn't work"

API keys in Emby are created under **Settings** → **API Keys** (admin-only section). Make sure:
- You're using an API key, not a user password
- The key hasn't been revoked
- Emby server URL includes the protocol (`http://` or `https://`)
- No trailing slash in the URL

### "Default audio/subtitle tracks aren't selected"

WatchParty picks the default based on Emby's `Default` flag on each stream. If multiple streams have the `Default` flag, or none do, selection can be wrong.

**Workaround:** use the audio/subtitle dropdowns in the WatchParty UI to pick explicitly. Your selection sticks for your own stream without affecting other users (in 2.0).

### "Image-based subtitles (PGS/VobSub) don't appear"

PGS and VobSub are bitmap subtitles — HLS.js can't render them natively. WatchParty detects these and sets `SubtitleMethod=Encode` so Emby burns them into the video frames. This takes effect at stream start — if you switch from text subs to PGS mid-playback, refresh the stream (change quality or reselect the video) to get the burn-in version.

## When to file a bug report

If you've tried the above and the issue persists, file an issue on GitHub with:

1. **WatchParty version** (`src/__init__.py` → `__version__`)
2. **Emby server version** (Emby dashboard → bottom of page)
3. **Deployment platform** (Docker Compose / Unraid / SCALE / bare metal)
4. **Hardware** (CPU, GPU, iGPU)
5. **Hardware acceleration status** (which encoder is Emby using? include the ffmpeg command line from a transcode)
6. **Source file details** (codec, bitrate, resolution — `mediainfo` output if possible)
7. **Browser + version**
8. **Logs** from both WatchParty and Emby during the failure

That's enough info to diagnose most problems without back-and-forth.

## Related pages

- [Hardware Requirements](Hardware-Requirements)
- [FAQ](FAQ)
- Relevant deployment guide for your platform
