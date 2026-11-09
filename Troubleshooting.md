# Troubleshooting

This page targets WatchParty **3.0**, including the `3.0-dev` beta line. Start with the exact image tag or source version you are running. Older 1.x and 2.x instructions can describe different configuration names, authentication, and playback behavior.

If you are upgrading, read [Migration to 3.0](Migration-to-3.0) before changing the deployment. Keep the previous image and a complete backup until the new version passes a real playback test.

## Startup and readiness

### The container is running, but every page returns 503

3.0 keeps the process alive when boot configuration is invalid, but refuses to serve the application. This is intentional:

| Probe | Invalid boot configuration | Configured application |
|---|---|---|
| `/api/health` | HTTP 200, `status: setup_required` | HTTP 200, `status: ok` |
| `/api/ready` | HTTP 503, `status: setup_required` | HTTP 200 when checks pass, otherwise HTTP 503 with `status: not_ready` and named checks |
| Application pages and API | HTTP 503 | Normal application responses |

Prepend `APP_PREFIX` to both probes when it is set. For `APP_PREFIX=/watchparty`, use `/watchparty/api/health` and `/watchparty/api/ready`. If the prefix itself is invalid, the startup diagnosis uses the root probe paths.

Read the container logs or stderr for the framed **invalid boot configuration** message. Fix the named fields in your container template, Compose environment, or `.env`, then restart. There is no web setup form or bootstrap token to complete.

For `APP_ENV=production`, check these values:

- `MEDIA_SERVER_TYPE` selects `emby` or `jellyfin`; set it for the server you actually use.
- `MEDIA_SERVER_URL` is a valid HTTP(S) address reachable from WatchParty.
- `MEDIA_SERVER_API_KEY` is set for that server.
- `SESSION_SECRET` is a stable secret of at least 32 characters.
- `SESSION_COOKIE_SECURE=true`; reach the app through HTTPS.
- `CORS_ALLOWED_ORIGINS` lists the public origin or origins explicitly, rather than `*`.
- `BEHIND_PROXY` is explicitly `true` or `false`.
- If `BEHIND_PROXY=true`, `TRUSTED_PROXY_CIDRS` identifies the network or address from which your proxy connects.
- `ENABLE_HLS_TOKEN_VALIDATION=true`.

Syntax checks, including valid provider, URL, port, prefix, and proxy networks, also apply outside production. See [Configuration](Configuration) for the complete settings and precedence.

### Startup names an old Emby or Jellyfin variable

The old provider-specific names are rejected in 3.0, even when the replacement is also present:

| Remove this name | Use this name |
|---|---|
| `EMBY_SERVER_URL` or `JELLYFIN_SERVER_URL` | `MEDIA_SERVER_URL` |
| `EMBY_API_KEY` or `JELLYFIN_API_KEY` | `MEDIA_SERVER_API_KEY` |

Rename the values in the effective container environment and `.env`, remove the old names, and restart. `MEDIA_SERVER_TYPE` remains the provider selector; there is no automatic provider detection.

### Health is OK, but readiness fails

Liveness deliberately does not contact the media server. A healthy process is not proof that playback can work.

Inspect the `/api/ready` response's `checks`:

- `config`: media-server URL and API key are present.
- `storage`: the avatar store can perform its storage check.
- `media_server_reachable`: the selected provider can reach its server.
- `media_server_credentials`: that server accepts the configured API key.

A reachable server with a rejected API key is still **not ready**. Check the URL from inside the WatchParty container's network, check DNS and routing, then verify or replace the media-server API key. `localhost` inside a container refers to that container, not the host or another container.

The media-server API key is configured at boot. Host login uses a member's media-server account separately; fixing one credential does not automatically fix the other.

### HLS validation fails after an upgrade and the admin toggle is missing

`ENABLE_HLS_TOKEN_VALIDATION` is now a restart-required boot setting. Production requires it enabled. A disabled value from an old `config.json` can carry forward when the environment does not override it.

Set `ENABLE_HLS_TOKEN_VALIDATION=true` in the deployment environment and restart. The runtime admin panel cannot repair this boot setting. See [Migration to 3.0](Migration-to-3.0).

## Connections, sessions, and reverse proxies

### Viewers cannot open the app

Check the published host port, firewall, DNS, and reverse-proxy route. The supplied container listens on `0.0.0.0:5000`; change the published host port rather than the container target port.

Only WatchParty needs to be reachable by viewers for the application's proxied media flow. The media-server URL must be reachable by WatchParty. Test those two connections separately.

If the app is served below a subpath, the proxy route and `APP_PREFIX` must agree. See [Reverse Proxy](Reverse-Proxy).

### Reconnecting stays on screen or controls stop reaching the room

The app uses Socket.IO for room events and HTTP for session binding and media requests. A successful page load does not establish a working socket.

Check the browser's Network panel for `${APP_PREFIX}/socket.io` requests. The proxy must support WebSocket upgrades and preserve the expected prefix, query strings, cookies, and long-lived connections. Socket.IO can also use HTTP polling, so proxy the whole Socket.IO path.

The bundled client reconnects and reissues its room join automatically. A server restart loses active rooms because room state is in memory; reconnect cannot resurrect them. Create a new room after a restart. Run one application worker and one instance for a deployment.

### Multiple viewers share a rate limit

3.0 enforces runtime rate limits. If WatchParty sees the proxy's address for every viewer, those viewers share an IP-based bucket.

Set `BEHIND_PROXY=true` and configure `TRUSTED_PROXY_CIDRS` for the **actual proxy source address or network**. Forwarded client addresses are trusted only when the connecting peer matches those networks. A broad guess can trust unrelated callers; an incorrect or missing network leaves the proxy address as the client identity.

Watch for the log warning that `X-Forwarded-For` arrived but was discarded. Viewers genuinely behind the same public IP can still share IP-based limits even with a correctly configured proxy. See [Reverse Proxy](Reverse-Proxy) and the runtime limits in [Configuration](Configuration).

### The app says to wait before joining, connecting, or sending chat

Honor the displayed retry countdown. HTTP limits return 429 with `Retry-After` and a `retry_after` field. Socket connection refusals and chat limits also carry retry information; the bundled frontend surfaces it.

Repeated reloads can consume more connection attempts. Diagnose the proxy identity configuration before increasing limits for a whole deployment.

### Chat works, but the page says video could not authenticate

The socket and HTTP session can recover separately. Use the session banner's **Retry** button and honor its countdown.

Check that the browser retains the `ewp_session` cookie, the app is reached over HTTPS when secure cookies are enabled, and the proxy preserves cookies. A missing or expired cookie can prevent HLS requests even while socket chat and the participant list work.

Keep `SESSION_SECRET` stable across updates. `SESSION_EXPIRY` now governs cookie lifetime; its default is 86400 seconds. If your policy needs a longer session, configure that deliberately. Avoid sharing cookie contents or signed HLS URLs in a report.

### Another tab took over my session

Tabs in the same browser share the session cookie and stable client identity. Joining a different room in another tab can supersede the first room. The UI offers **Resume here**, which takes the session back from the other room.

Use separate browser profiles or devices for independent viewers or simultaneous room testing. Copying a `client_id` is not a way to log in as a host; host recovery also checks a server-issued session grant.

## Host and library state

### The library is locked

A room needs a member authenticated to the selected media server to become its host. When anonymous creation is allowed, creating a room alone does not unlock its library. Use **Become Host** with an account that can access the intended media.

After a host disconnects, a five-second grace window allows a quick return. If the host does not return, a room without video becomes **LOCKED**. If video is already active, the room can enter **PLAYING-ONLY**, retaining the current stream while new selections are blocked. Another member can authenticate as host.

### Refresh did not restore host status

A reconnect needs the matching browser identity and valid host session proof. A refresh that outlasts the grace window can require host login again. Also check expired cookies, changed `SESSION_SECRET`, or another tab taking over the session.

Do not remove browser storage as the first recovery step; it can discard the identity needed to reconnect.

### A late join is waiting for a vote

When late-join voting is enabled and a video is active, a new viewer can wait while existing members vote. A passing vote restarts the video from the beginning to establish a shared timing baseline. A declined vote leaves existing viewers watching and can impose a cooldown on another join attempt.

Known participants reconnecting with their stable identity normally follow the rejoin path. If a vote or waiting room never resolves, record the exact version, connection state, and messages shown, then report it. Do not apply old beta-specific fixes without checking the running version.

## Playback

### Selecting a video fails or stays on the preparation screen

Check readiness and the media server's logs first. A successful catalog lookup does not prove that the selected source has a playable HLS plan.

The selection screen shows a failure and lets the selecting viewer **Retry** or choose another video. Other viewers may see a message that they are waiting for that person. A partial failure can leave working viewers watching; **Restart for everyone** is a room-wide action when offered.

Capture the failed request status and safe error message. Do not paste host credentials, API keys, cookies, or HLS tokens into a report.

### The stream buffers continuously

Determine whether the bottleneck is segment production, transport, or decoding:

1. Check the selected media server's active session and transcoding logs. The session may copy/remux video or re-encode it; one session per viewer does not always mean one full video encode per viewer.
2. Check media-server CPU, GPU video-engine use, source storage, and temporary HLS storage.
3. Check upload capacity and the link between the media server and WatchParty.
4. Inspect failed or slow playlist and segment requests in the browser.
5. Check the viewer device's dropped frames and ability to decode that codec/resolution.

If hardware encoding was expected but the server falls back to software, check [media-server GPU access and permissions](Hardware-Requirements#hardware-acceleration). Try a lower quality for the affected viewer and compare a simpler source. Lowering quality can save bandwidth while requiring more encoding work. See [Hardware Requirements](Hardware-Requirements) for a controlled capacity test.

### Video stays black or a seek jumps to the wrong position

Codec support differs by browser, operating system, and hardware. The frontend probes it per viewer, but a reported capability is not a guarantee for every source profile. Test another supported browser or device and compare a H.264 source before blaming room synchronization.

For seeks, record whether the media server is copying video or encoding it. Stream-copied keyframe timing can affect seeks. The admin **Force Transcode** option requests re-encoding and can help isolate this case; test it on a fresh stream. It increases media-server load and is not a universal playback fix.

The HLS.js player attempts recovery from fatal network and media errors. If it keeps failing, capture the error and failed media requests before refreshing. A refresh attempts to rejoin; it cannot repair an unavailable media server, invalid cookie, unsupported codec, or overloaded encoder.

### Playback does not start automatically

Browsers can block autoplay with audio. Use the player's Play control when prompted. On iPhone and iPad the app uses native HLS; other browsers use HLS.js when MediaSource support is available. Different playback paths can produce different behavior, so include the device and browser version in a report.

### One viewer is out of sync or audio drifts

Check that the viewer is connected to the room and not stuck reconnecting or waiting for authentication. Wait for any active ready check, then try a normal reconnect or refresh.

If only audio is affected, try a different audio track and compare the same source on another browser/device. Persistent failures can originate in the media-server playback plan, timestamps, source file, browser decoder, or client performance. Include evidence rather than assuming a particular cause.

### Subtitles are missing

Select a track explicitly and identify whether it is text or image-based. Text subtitles are fetched separately and rendered by the browser; image subtitles can require media-server burn-in. Check subtitle requests as well as the HLS requests.

Compare normal view with fullscreen, especially on iOS where native fullscreen behavior can differ between browsers. Try Safari on iOS as a diagnostic comparison. Fullscreen subtitle behavior should be validated on the actual device; a general browser support label is not proof that every subtitle format and fullscreen path works.

### Skip Intro is unavailable

Skip Intro depends on the selected media server returning intro segment metadata for that item. A missing feature, plugin, or segment result can make it unavailable while normal playback still works. Jellyfin's adapter reads media segments; it does not generate them.

## Persistent data

### Avatars or settings disappear after recreation

Check that `/app/data`, `/app/images/avatars`, and `/app/config.json` are mapped to persistent storage and writable by the container. The host-side `config.json` must be a **file**, containing valid JSON, rather than a directory accidentally created by a bind mount.

If startup fails with a Docker mount or generic bad-parameter error before Watch
Party produces application logs, inspect the exact host source for `/app/config.json`.
Docker can create a missing `-v` source path as a directory. Stop the container,
preserve any contents of that mistakenly created path, correct it to the intended
file, and recreate the container from its saved template or Compose configuration.
Do not delete the appdata directory. If the source is only a zero-byte file made
with `touch`, initialize it using the [guarded preparation command](Deployment-Docker-Compose#create-the-installation).
That command leaves every nonempty config unchanged; malformed nonempty JSON needs
inspection or restoration from a backup, not an automatic reset to `{}`.

For an existing installation, preserve its files and mounts. Do not replace the database or configuration with an empty file to diagnose persistence. Restore from your backup if data was lost. See your [deployment guide](Deployment-Docker-Compose) and [Migration to 3.0](Migration-to-3.0).

## Reporting a reproducible problem

Include:

- Exact WatchParty version or image tag, selected provider, and media-server version.
- Deployment platform, worker/instance count, proxy, and `APP_PREFIX` if set.
- Safe health/readiness responses and the named failing startup fields.
- Browser, operating system, device, and whether the problem occurs in fullscreen.
- Steps to reproduce, affected viewers, and whether reconnect or another source changes the result.
- Source codec, resolution, frame rate, bitrate, chosen quality, audio/subtitle track, and copy/encode behavior for playback issues.
- Relevant WatchParty, proxy, and media-server logs with credentials, cookies, API keys, and tokens removed.

Use the [GitHub issue tracker](https://github.com/Oratorian/emby-watchparty/issues) or the [support Discord](https://discord.gg/RWUpxq9xsA).

## Related pages

- [Configuration](Configuration)
- [Migration to 3.0](Migration-to-3.0)
- [Reverse Proxy](Reverse-Proxy)
- [Hardware Requirements](Hardware-Requirements)
- [User Guide](User-Guide)
- [FAQ](FAQ)
