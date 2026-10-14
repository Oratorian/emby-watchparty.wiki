# FAQ

These answers describe Watch Party 3.0, the Director's Cut line. The wiki
tracks the current `3.0-dev` implementation, including 3.0.0-beta4. For the
step-by-step interface, see [User Guide](User-Guide); for a 2.x upgrade, see
[Migration to 3.0](Migration-to-3.0).

## General

### Do all users need an Emby account?

No. One party member logs in as host using an account on the configured
**Emby or Jellyfin** server. Guests join with the room link or code and a
display name. If **Require Login to Create Party** is enabled, only creation
requires provider credentials; invited spectators still do not need accounts.

The party uses the host's library permissions and provider session. Guests
are not separately authenticated media-server users. Choose a host account
whose library access you are comfortable making available to the room.

### Does Emby need to be exposed to the internet?

No. Watch Party's server must reach the configured media server, but viewers
use Watch Party's proxied library, image, subtitle, and HLS URLs. You can keep
Emby or Jellyfin on an internal network while exposing Watch Party through
HTTPS or a private network/VPN.

Network access alone is not enough: the configured server URL and API key must
also pass readiness checks. See [Configuration](Configuration).

### Can I use Watch Party with Jellyfin?

Yes. 3.0 includes Emby and Jellyfin provider adapters. Set the deployment's
`MEDIA_SERVER_TYPE` to `emby` or `jellyfin`, with `MEDIA_SERVER_URL` and
`MEDIA_SERVER_API_KEY` for that server. It is one configured provider per
deployment, not a per-party server picker.

The library and login screens use the configured provider's name. Provider
metadata, available filter choices, intro information, and transcoding
behavior can differ. Playback remains HLS-only for both providers.

### Does Watch Party require a media-server client?

Watch Party's own model is a browser room with one authenticated media-server
host, guests identified by display name and browser identity, synchronized
controls, and personal HLS settings. It does not require each guest to log in
to a provider client.

Viewers use the Watch Party web interface. For the host and selector roles,
see the [User Guide](User-Guide#the-host-model-and-library-locking).

### Is hiding a party the same as making it private?

No. New rooms are hidden from **Active Parties** by default. The host can use
the eye control to list or hide the room. Anyone holding its code or URL can
still attempt to join. The late-join vote is a playback decision, not a
password gate. Keep invitations within your intended group.

## Performance and capacity

### How many users can I support?

There is no fixed user-count guarantee. Every viewer has an independent HLS
session, which may copy the source codecs or require its own video encode.
Capacity depends on source resolution and bitrate, chosen quality, subtitle
burn-in, provider hardware acceleration, storage, and network throughput.

Both the media server and Watch Party's HLS proxy carry per-viewer traffic.
Check their bandwidth and utilization with representative content and several
real viewers. `MAX_USERS_PER_PARTY` can cap admission; `0` means no configured
cap, not unlimited hardware capacity. See
[Hardware Requirements](Hardware-Requirements).

### Why does Watch Party use CPU when Emby stream-copies?

Stream copy avoids video encoding, but it does not remove the work of
packaging HLS, serving segments, proxying traffic, or decoding in the browser.
Watch Party still serves each viewer's stream. A lower CPU/GPU cost is possible;
near-zero resource use is not promised.

**Auto** leaves resolution and bitrate uncapped. The browser's reported codec
support and the provider's playback decision determine whether video can be
copied. Quality caps, unsupported codecs, audio handling, or image subtitles
can still cause transcoding.

### Why per-user transcodes?

Independent HLS sessions let one person use different audio, subtitles,
quality, or a source version while everyone else keeps watching. Each session
has its own provider playback identifier, so stream changes do not rewrite a
single shared stream for the whole room.

The cost is per-viewer stream and network work. Calling them separate sessions
is more accurate than assuming each one always launches a video encoder.

### Is Emby Premiere required?

Watch Party itself does not perform a Premiere license check. The media
server must be able to provide the requested HLS playback. Hardware encoding
availability depends on that server's capabilities, licensing, devices, and
configuration. Verify those in the provider's own dashboard and documentation;
Watch Party does not enable or license hardware acceleration for you.

Jellyfin is also supported in 3.0. Changing provider requires deployment
configuration and a fresh host login, rather than reusing an Emby credential
against Jellyfin.

## Deployment

### Which deployment method should I use?

Start with the guide for your platform:

- [Docker Compose](Deployment-Docker-Compose)
- [Unraid](Deployment-Unraid)
- [TrueNAS SCALE](Deployment-TrueNAS-SCALE)
- [TrueNAS CORE](Deployment-TrueNAS-CORE)

The 3.0 repository also contains
[deployment guides](https://github.com/Oratorian/emby-watchparty/tree/3.0-dev/docs/deployment)
for supported platform workflows. Read [Configuration](Configuration) and,
for an existing installation, [Migration to 3.0](Migration-to-3.0) before
changing the running image.

### Can I run Watch Party and Emby on different machines?

Yes. Watch Party needs network access to the configured Emby or Jellyfin URL.
Viewers need access to Watch Party. The machines can be separate as long as
routing, firewalls, DNS, TLS, and available bandwidth support both paths.

### Should I put Watch Party behind a reverse proxy?

For an HTTPS deployment, a reverse proxy is a common setup. It must preserve
HLS query strings, support `/socket.io/` traffic, and provide the trusted proxy
information configured in Watch Party. If all viewers are incorrectly seen as
the proxy's IP, they can share rate-limit buckets unintentionally.

For a subpath such as `/watchparty`, configure `APP_PREFIX` consistently and
do not strip that prefix before forwarding to the app. See
[Reverse Proxy](Reverse-Proxy) for the actual topology and cookie settings.

### Can I run multiple Watch Party instances?

You can run independent deployments with separate settings and storage. They
do not share rooms. A single deployment's room and provider-session state is
in memory, so adding backend workers or replicas is not a way to scale the
same party. Follow the one-worker requirement in [Configuration](Configuration).

### Why does an upgrade show a configuration error or 503?

3.0 validates startup settings and can fail closed. In beta4, retired
`EMBY_SERVER_URL`/`JELLYFIN_SERVER_URL` names must become `MEDIA_SERVER_URL`,
and retired `EMBY_API_KEY`/`JELLYFIN_API_KEY` names must become
`MEDIA_SERVER_API_KEY`. Remove old declarations, including empty ones.
`MEDIA_SERVER_TYPE` remains required.

Other causes include invalid proxy topology or a media server that rejects
the configured API key. Read the reported fields and run the documented
migration preflight; do not interpret a running container as proof of readiness.
See [Migration to 3.0](Migration-to-3.0) and [Troubleshooting](Troubleshooting).

## Features and functionality

### Can users create their own parties?

Yes, unless the deployment uses its static-session flow. Normally choose
**Create Party**, then share the code or URL. With `REQUIRE_LOGIN=false`, a
member can later unlock the room using **Login to Become Host**. With it
enabled, **Login to Create a Party** authenticates the creator first.

Only a host can change room visibility. A listed room can appear under Active
Parties when anonymous creation is allowed; a hidden room remains joinable by
code.

### Is there a chat feature?

Yes. Every room has chat, system messages, participants, and profile avatars.
On narrow screens, **Chat** opens a drawer. Rate-limited messages are restored
to the composer or kept as a separate unsent draft if you are already typing
something else. Wait for the shown retry delay before sending again.

The current interface has no kick, ban, or mute controls. Share the room code
with people you trust.

### Can we watch anything my Emby server has?

The title interface supports movies, episodes, and video items from the
configured Emby or Jellyfin library. It browses series, seasons, and
collections, but it is not a replacement for every kind of media-server
client. Music playback, live TV, and direct file playback are not covered by
this room flow.

The provider must produce a usable HLS stream for each viewer. Compatible
source codecs can be copied into HLS; otherwise the provider transcodes.
H.264 is the fallback video codec. HEVC support is probed per browser instead
of assuming that all guests can play it.

### Does it support 4K HDR content?

A 4K source can be selected. **Auto** imposes no resolution or bitrate cap,
so it can preserve source resolution when the provider and browser support
that playback. The capped quality menu currently tops out at 1080p.

This does not guarantee native 4K HDR display, correct tone mapping on every
provider, or affordable software transcoding. Codec, container, browser,
display, and provider settings all matter. Test the actual source with the
intended viewers and use a capped quality when full-resolution transcoding is
too expensive.

### How does multi-version playback work?

**Set up playback** offers **Version** when the title has alternate sources.
The chosen source starts the room. During playback, each viewer can change
**Version** for their own stream, alongside personal audio, subtitles, and
quality.

Different encodes of the same edit can be useful. Different cuts may show
different scenes at the same party timestamp, so use the same edit when
scene synchronization matters. Changing one viewer's source does not switch
everyone else's file.

### How do library search, filters, and title details work?

Search starts with two or more characters and groups movies, series,
episodes, and people. Selecting a person narrows titles to that person.
**Filters** and **More filters** expose the provider's available choices;
**Reset All** clears them. Year supports exact, range, and decade choices.
Use **Sort** or the A-Z rail to navigate larger libraries.

Opening a title shows details. **Set up playback** opens the playback choices;
**Start watch party** starts preparation. Series offer Season and Episode
dropdowns. Related titles, Extras, and Trailers depend on provider metadata.
Opening a card by itself no longer starts the movie.

### Whose favorites, watch history, and playlists are changed?

The host's provider account. Only the host sees **Favorite**, **Mark played**,
and **Add to playlist** mutation controls. Provider playback reports and resume
positions also use that account. Guests do not gain independent provider
histories just by setting a display name.

Adding an item to a provider playlist is not the same as queueing the next
video for the Watch Party room.

### Can I skip intro/credits?

**Skip Intro** appears when the configured provider supplies usable intro
information and the player is within that segment. It sends a shared seek to
the intro end. If no information is available, there is no button.

There is no separate Skip Credits control in the current player. Use the
ordinary shared seek controls when needed.

### Are there jump-back / jump-forward buttons?

Yes: `-30s`, `-10s`, `+10s`, and `+30s`. **Jump/Seek** also accepts a timestamp
such as `1:04:07`; choose **Go** to apply it. These move the whole party,
not just your local player.

### Does it work on mobile?

The interface includes mobile layouts, safe-area handling, a library header,
and a chat drawer. Safari/iOS uses the browser's native HLS path where needed;
other supported browsers can use hls.js. Autoplay may require tapping the
video. Codec and subtitle behavior still depend on the device and browser,
so test the devices your group uses.

## Watch-party flow

### What happens when someone joins late?

By default, a new viewer joining after a video is selected enters **Waiting
for party approval**. Current members vote to **Accept** or **Decline**.
Passing restarts the video from the beginning for everyone, including the new
viewer. It does not join them seamlessly at the current position.

A strict majority decides early. At a tie or timeout, the current video's
selector decides: an Accept vote passes; a Decline or absent vote fails.
Defaults are a 20-second timeout and a 30-second cooldown after failure or
cancellation. An operator can change the late-join policy and timings.

An existing member rejoining with their saved browser client ID skips the
vote while the room still exists.

### What happens when someone pauses?

Any joined member can play, pause, or seek, and the action is synchronized to
the room. The server holds the party clock. Background drift correction helps
clients stay aligned. Personal volume, fullscreen, audio, subtitles, quality,
and playback-version choices do not intentionally pause everyone.

Only the video's selector can use **Stop Video**, even when the button is
visible to other viewers.

### What happens when I seek mid-playback?

The party pauses while viewers load the new position. **Waiting for everyone
to load...** lists ready and waiting members. Playback resumes when the ready
check completes. If it remains stuck, inspect the named waiting viewer's
connection, quality, and media-server stream rather than issuing more seeks.

### What happens when the host leaves?

An unexpected disconnect has a five-second reconnect grace period. If the
host stays away while a video is active, the room becomes playing-only:
existing playback can continue using the retained host token, but new title
selection is locked. Personal stream changes can still work while that token
is valid.

When playback ends or is stopped, the orphaned token is cleared. A room with
no usable host session needs **Login to Become Host**. Choosing **Leave** is
explicit and does not use the disconnect grace period.

### Can we watch TV shows with auto-next-episode?

Yes. The administrator must first enable **Binge-Watch**, which defaults to
off. The host then uses **Binge ON/OFF** for the room, or **Binge next episodes**
in an episode's playback setup. The latter still requires the
administrator's master setting.

At episode end, a countdown offers the next episode in the same season.
Anyone can **Cancel**. If it completes, the next episode goes through the
normal stream preparation and ready check. The default countdown is four
seconds. It does not automatically continue into another season.

## Bugs and edge cases

### "Seeking restarts from 0 / Skip Intro restarts from 0"

Record the exact version and whether the player stalled before the restart.
The earlier buffering-recovery bug, where reloading the manifest lost the
playhead, is fixed in the 3.0 code. Do not assume every restart is caused by
source keyframe spacing.

Some stream-copy sources can still be awkward to seek. An administrator can
test **Force Transcode** at a capped quality, at the cost of extra encoding
work. Compare the result and provider logs before making it the permanent
setting. See [Troubleshooting](Troubleshooting).

### "My drift correction keeps kicking in for one user"

Try a lower personal quality and check that viewer's network, browser decode
support, and device load. Check the media-server stream for slow encoding or
repeated segment errors. Auto can be expensive when an unsupported source
codec must be re-encoded at full resolution. Also ensure alternate versions
are the same edit of the title.

### "The library shows 'Party is locked'"

The room has no present, usable host session. A member must choose **Login to
Become Host** with credentials for the configured provider. A brief disconnect
can recover within the host grace period; a server restart cannot restore the
old in-memory room.

### "I see errors about tokens / HLS segments returning 403"

HLS requests need the appropriate party session, and stream-token validation
is enabled by default. Preserve query strings, cookies, the app prefix, and
proxy routing. A leaked HLS URL is not a substitute for joining its room.

Check the status and reported error in [Troubleshooting](Troubleshooting) and
[Reverse Proxy](Reverse-Proxy). Fix the failed session or routing rather than
using disabled security checks as the ordinary remedy.

### "Chat works, but video says it could not authenticate"

The socket can be connected while the party-bound HTTP playback session
failed. Use the banner's **Retry**, or wait for **Retry in [n]s**. This repeats
the session setup without requiring a new room. If it persists, give the
operator the error detail and check proxy/cookie configuration.

### "The vote modal is blocking my screen"

It remains until the result is decided. **Accept** or **Decline** records your
vote; it does not immediately dismiss the modal if others are still deciding.
The countdown limits the wait. A timeout uses the selector's vote, so it does
not always mean Decline.

### "Another tab stopped my party"

Different rooms in one browser profile share a playback-session cookie. The
older tab shows which room took over. Switch to that tab, or use **Resume here
(stops [code])**. Use separate profiles, browsers, or devices for independent
parties.

### "I restored my avatar, but I am not the host or selector"

The recovery code restores the avatar identity only. Room membership uses a
separate browser client ID; host/admin rights use authenticated sessions.
Avatar recovery does not recreate those sessions or an old party.

### "The app says I am rate limited"

3.0 enforces rate limits and names the blocked action with a retry delay.
Creation, API requests, admin login, avatar recovery, chat, and socket
connections have distinct limits. Wait for the displayed delay. Repeated
clicks or refreshes can prolong the problem.

If several viewers hit a limit together, the operator should check trusted
proxy/IP configuration before loosening limits. See
[Configuration](Configuration) and [Reverse Proxy](Reverse-Proxy).

## Contributing

### How do I report a bug?

Use the [issue tracker](https://github.com/Oratorian/emby-watchparty/issues).
Include Watch Party version, provider type and version, browser/device,
quality and source-codec information, reproduction steps, and relevant logs.
Remove credentials, cookies, stream tokens, and private URLs from evidence.
See [Troubleshooting](Troubleshooting) for the diagnostic checklist.

### How do I contribute code?

Use [Developer Reference](Developer-Reference) and the
[3.0 contribution guide](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/CONTRIBUTING.md).
The 3.0 work currently lives on `3.0-dev`; check the repository's current
branch policy before opening a PR. Protocol consumers should use
[SOCKET_API](SOCKET_API) and the current generated REST contract rather than
removed 2.x library routes.

### How do I edit this wiki?

Use the repository's wiki editing or git workflow if you have access. Keep
instructions aligned with the actual 3.0 UI and link related wiki pages by
slug. Source references for unreleased 3.0 behavior should point to `3.0-dev`
until the release branch changes.

## Related pages

- [Home](Home)
- [User Guide](User-Guide)
- [Configuration](Configuration)
- [Migration to 3.0](Migration-to-3.0)
- [Hardware Requirements](Hardware-Requirements)
- [Troubleshooting](Troubleshooting)
- [Reverse Proxy](Reverse-Proxy)
- [Developer Reference](Developer-Reference)
