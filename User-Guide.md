# User Guide

This guide covers Watch Party 3.0, the Director's Cut line. It follows the
current `3.0-dev` interface, including the 3.0.0-beta4 configuration changes.
For upgrade steps, see [Migration to 3.0](Migration-to-3.0). For installation,
start with [Docker Compose](Deployment-Docker-Compose).

A deployment connects to one configured **Emby or Jellyfin server**. You watch
its movies and episodes together in a browser, using HLS streams through
Watch Party. One member logs in to the configured media server as the party's
host; other viewers need the party link or code, not media-server accounts.

## Table of contents

- [Creating and joining a party](#creating-and-joining-a-party)
- [The host model and library locking](#the-host-model-and-library-locking)
- [Selecting a video](#selecting-a-video)
- [Picking a version (multi-version files)](#picking-a-version-multi-version-files)
- [Playback controls](#playback-controls)
- [Per-user audio, subtitles, quality](#per-user-audio-subtitles-quality)
- [Binge-watching (auto-next-episode)](#binge-watching-auto-next-episode)
- [Joining a party that is already watching](#joining-a-party-that-is-already-watching)
- [The vote modal (for existing users)](#the-vote-modal-for-existing-users)
- [The waiting room (for late joiners)](#the-waiting-room-for-late-joiners)
- [Chat, avatars, participants](#chat-avatars-participants)
- [Admin panel](#admin-panel)
- [Troubleshooting](#troubleshooting)

## Creating and joining a party

### Creating a new party

1. Open your Watch Party URL and choose **Create Party**.
2. If **Require Login to Create Party** is enabled, the **Login to Create a
   Party** dialog asks for your Emby or Jellyfin username and password. The
   creator becomes host. Otherwise, the room normally starts without a host;
   an existing verified administrator session can also make you host.
3. Enter a display name in **Join Watch Party**, or leave it blank for a
   generated name, if prompted.
4. Share the room URL or its code. Click the **Code** pill in the header to
   copy the code; a tick confirms a successful copy.

`REQUIRE_LOGIN` controls party creation. It does not require each invited
viewer to have an Emby or Jellyfin account.

An administrator can instead enable a static session. In that setup, the
home page sends visitors to the configured room rather than the ordinary
create-and-join screen.

### Joining an existing party

Enter the code under **Join Party** on the home page and click **Join**, or
open the shared room URL. In **Join Watch Party**, enter your name and click
**Join**. A new viewer joining after a video has been selected may first
enter the [waiting room](#the-waiting-room-for-late-joiners).

### Hidden and listed parties

**New rooms start hidden from Active Parties.** The eye control in the party
header shows whether the room is hidden or listed. Everyone can see the
state; only the host can change it. The public list is also suppressed when
login is required to create parties.

Hidden means unlisted. Anyone who has the code or URL can still attempt to
join, including the normal late-join vote. Keep the link within the group you
want to invite. Hiding a room does not add a password or a separate access
policy.

### Reload-as-rejoin

The browser keeps a persistent client ID. While the room still exists,
refreshing or reconnecting with that identity is treated as a rejoin, so it
does not ask the room to vote on you again. Your player receives a stream at
the current party position.

Clearing site data or changing browser profiles creates a different identity.
Choosing **Leave** removes your membership, so joining again is a fresh join.
An empty ordinary room can be dissolved after its disconnect grace period;
do not expect closing the last tab to preserve it indefinitely.

A server restart clears live rooms and playback state; an old room URL cannot
restore that state. A configured static room can be recreated, but its old
playback is not restored. The **Party no longer exists** screen returns you to
the start page, with **Go now** available immediately.

Only one party can hold the playback session in a browser profile at a time.
If another tab joins a different room, the older tab explains that
it has stopped. Switch to the other tab, or choose **Resume here (stops
[code])**. Use separate profiles, browsers, or devices to watch different
parties independently.

## The host model and library locking

The **host** is the member whose authenticated Emby or Jellyfin account
provides the party's library access and playback credentials. The **selector**
is the member who selected the current video. These can be different people.

To unlock a room without a host, click **Login to Become Host**, enter an
account on the configured media server, and click **Become Host**. The room
then browses the libraries that account is allowed to access.

Login credentials are submitted to Watch Party for authentication against
the media server. The resulting access token is kept on the Watch Party
server. Other viewers receive their own protected playback URLs, not the
host's password or media-server access token.

| Party state | What you can do |
|---|---|
| Host present, unlocked | Browse and select titles; watch, chat, and change personal stream settings. |
| Host gone during playback, playing-only | The existing video can continue using the retained host session. New title selection is locked; chat and personal stream changes remain available while the token is usable. |
| No usable host session, locked | Chat and the room remain available, but a member must log in to host before browsing or starting a title. |

An unexpected host disconnect has a five-second grace window for a quick
reload or reconnect. Explicitly choosing **Leave** does not wait for that
window. If the host stays away during playback, the retained token is cleared
when the video ends or is stopped. A media-server token can also expire or be
revoked, so playing-only is not a guarantee that a stream will always finish.

| Action | Who can do it |
|---|---|
| Browse or select a title in an unlocked room | Any joined member |
| Play, pause, seek, jump, or Skip Intro | Any joined member |
| Stop Video | The current video's selector |
| Change room visibility or enable room binge-watching | The host |
| Change provider favorites, played state, or playlists | The host |
| Open deployment settings | A media-server administrator, through an authorized admin session |

The **Stop Video** button can appear for other members too; the server still
refuses it with **Only the selector can stop the video**. Selector identity
survives a page refresh when the browser's client ID is retained.

## Selecting a video

1. Click **Browse Library** and choose a library.
2. Open a movie or episode card to see its title details. Opening the card
   does not start playback.
3. Click **Set up playback**.
4. Choose the available **Version**, **Quality**, **Audio**, and **Subtitles**
   options. If a saved position is available, **Start** offers **Resume at
   [time]** or **Start over**.
5. Click **Start watch party**. The selection applies to the whole room;
   Watch Party prepares each viewer's stream and waits for them to load.

The preparation screen shows the title and **Preparing video...**. A slow
response says that the media server is still working. The person allowed to
manage that selection can cancel it and return to the library. A failed
selection offers **Retry** and **Back to library**; other viewers can dismiss
the failure message. If some streams fail while others succeed, **Restart for
everyone** explicitly rebuilds the room's streams. It interrupts everyone,
so coordinate before using it.

### Library features

- **Search all libraries.** Enter at least two characters in the search box
  to search movies, series, episodes, and people. Results are grouped by type.
  Selecting a person filters titles by that person; clear the person chip to
  return to the wider results. **Clear** removes the search.
- **Filters.** Use **Filters** for the available quick filters and **More
  filters** for additional provider-supported choices. Examples include
  **Playstate**, **Favorite**, genres, ratings, and **Year**. Year supports
  **Exact**, **Range**, and **Decade** modes; finish with **Apply**. Active
  filter chips remain visible, and **Reset All** clears the filter selection.
  Available controls and values depend on the provider and library.
- **Sort.** Choose Title, Date added, Release date, Year, Community rating,
  Critic rating, Runtime, or Random, with Ascending or Descending ordering.
- **A-Z navigation.** Larger title-sorted libraries show a letter rail.
  Select a letter to jump through the paginated library, including titles
  that have not loaded yet. Unavailable letters are disabled. This is a jump
  control; the old right-click-to-filter behavior is not part of 3.0.
- **Browse position.** The current folder and breadcrumb can be restored
  after a reload. Missing or inaccessible locations fall back to Libraries.
- **LIVE and NEXT.** LIVE marks the selected title. NEXT marks the next
  episode when room binge-watching is armed.
- **Watch progress.** Poster progress and played labels come from the host's
  media-server account, rather than a separate history for each guest.

### Title details, seasons, and related media

The title view shows available overview, artwork, year, runtime, ratings,
genres, cast and crew, studios, and tags. **Back** returns to the library.
For series, **Season** and **Episode** dropdowns load alongside the title;
choose an episode to open its details.

**Related titles**, **Extras**, and **Trailers** open one optional panel at a
time. Their contents depend on what the media server supplies. Escape or
moving the pointer away closes the panel. A failed request displays an error;
reopening the section retries instead of treating the error as an empty list.

### Favorites, history, and playlists

Only the host sees the personal mutation controls: **Favorite** or **Remove
favorite**, **Mark played** or **Mark unplayed**, and **Add to playlist**.
These update the host's Emby or Jellyfin account. They do not create separate
accounts or personal libraries for guests.

**Add to playlist** lets the host select an existing playlist and click
**Add**, or enter a **New playlist** name and choose **Create and add**.
This changes a provider playlist; it is not a Watch Party playback queue.
Playback reporting also uses the host's account, so a party can affect that
account's resume position and watched history.

## Picking a version (multi-version files)

The **Version** choice in **Set up playback** selects the source used to start
the room. Alternate files may represent different encodes or different cuts.
A fallback version picker can also appear for selections that have not chosen
a source yet.

During playback, a viewer's **Version** dropdown can switch only that
viewer's stream. It does not replace everyone else's source. Choose the same
cut if you want the party clock to refer to the same scenes: two edits of a
film can have different runtimes and different pictures at the same timestamp.

## Playback controls

The player has browser video controls for play, pause, seeking, volume, and
fullscreen. Play, pause, and seek synchronize across the room; volume and
fullscreen affect only your player.

The custom control strip supplies **Version**, **Audio**, **Subtitles**, and
**Quality** where available. It also offers `-30s`, `-10s`, `+10s`, and `+30s`
jumps. **Jump/Seek** opens a timestamp input; enter a time such as `1:04:07`
and click **Go**. **Skip Intro** appears during an intro segment when the
provider supplies usable intro information. These seeks affect the whole room.

| Control | Scope |
|---|---|
| Play, pause, scrub, jump, Skip Intro | Whole party |
| Stop Video | Whole party, selector only |
| Initial title, version, and start-position selection | Whole party |
| Version, Audio, Subtitles, Quality during playback | Your stream |
| Volume, fullscreen | Your player |

When seeking during playback, the room pauses at **Waiting for everyone to
load...** until the ready check completes. The overlay lists ready and waiting
members. Background drift correction helps a viewer catch up to the party
clock, but it cannot fix a connection or device that cannot sustain playback.

If the browser blocks autoplay, click the video to start it. This is a browser
permission decision, not a request to recreate the room.

## Per-user audio, subtitles, quality

Each viewer gets an independent HLS session. Changing a personal setting does
not intentionally pause the rest of the room. A stream rebuild can briefly
interrupt your own player.

- **Audio** selects your track.
- **Subtitles** selects your subtitle track, with Off or None to disable it.
  Text tracks are delivered separately to the player. Image subtitles, such
  as PGS or VobSub, need the media server to burn them into your video and can
  therefore require re-encoding and a stream rebuild.
- **Quality** selects the administrator's enabled resolution and bitrate
  options. The built-in capped tiers run from 1080p down to 144p.
- **Auto** sets no resolution or bitrate cap. A supported source codec may
  be stream-copied, but an unsupported high-resolution source may instead
  be re-encoded at its original resolution. Auto is not a promise of low
  server load or automatic downscaling for a slow connection.

Watch Party probes each browser's video support when it joins. An HEVC source
can keep its codec for a viewer who reports support; another viewer in the
same room can receive H.264. OS, GPU, browser, and hardware-acceleration
settings matter. Reload after changing codec support so the browser probes
again.

A provider can still re-encode because of a quality cap, subtitle burn-in,
audio compatibility, or its own playback rules. **Force Transcode** deliberately
requests re-encoding and removes Auto from the menu. See
[Hardware Requirements](Hardware-Requirements) for capacity planning.

## Binge-watching (auto-next-episode)

The administrator first enables **Binge-Watch**, which is off by default.
The host can then arm it with the **Binge ON/OFF** control while an episode
is selected. The title setup also has **Binge next episodes** for the host;
that choice takes effect only when the administrator has enabled the feature.

At the end of an episode, the room shows a countdown for the next episode in
the same season. The default countdown is four seconds. **Anyone** can click
**Cancel** to stop the advance. If nobody cancels, the next episode starts
through the normal preparation and ready-check flow.

There is no automatic jump to a different season. When the season is finished,
the room announces it and returns to library selection. Selecting another
title or using Stop Video also cancels an outstanding advance.

## Joining a party that is already watching

With the default late-join policy, a new viewer joining while a video is
selected asks existing members whether to restart it so the newcomer can
join in sync. **Accepting restarts the video from the beginning for everyone.**
It does not merely insert the new viewer at the current timestamp.

A known rejoiner skips the vote. A new join during another vote, during the
failed-vote cooldown, or after the room reaches its configured user limit can
be refused. The operator can change the late-join policy in Configuration;
the default timings below may therefore differ on your deployment.

## The vote modal (for existing users)

The modal names the newcomer and offers **Accept** and **Decline**. The
countdown defaults to 20 seconds. Once recorded, your vote cannot be changed,
and the modal remains until the outcome is decided.

- A strict majority of Accept votes passes immediately.
- A strict majority of Decline votes fails immediately.
- If everyone has voted without a majority, or the timer expires, the
  current video's selector breaks the tie: their Accept passes; their
  Decline or missing vote fails.

A failed or cancelled vote starts a 30-second cooldown by default. A timeout
can pass if the selector voted Accept; it is not automatically a rejection.

## The waiting room (for late joiners)

**Waiting for party approval** shows the timer and how many members have
voted. You do not see their individual choices. If accepted, you enter the
room as the video restarts. If refused, the interface explains the rejection
and returns you to the home page. Closing the joining tab cancels its pending
vote. Wait for any reported cooldown before trying again.

## Chat, avatars, participants

### Chat

Write in the chat composer and press Enter or the send control. The room also
shows system messages for playback and membership actions. On narrow screens,
**Chat** opens a drawer over the player; close it to return to the video.

Chat has a rate limit. If a message is refused, the interface shows the retry
delay and restores the text to the composer. If you have already started a
new draft, the refused text stays in a separate unsent-draft control. Wait
until the countdown finishes before sending again.

### Avatars

Open **My avatar** in the participants panel to set a **Profile avatar**:

- **Upload** an image.
- Use **Gravatar** with an email address; the address is hashed in the
  browser before it is submitted.
- Choose **I have a code** and **Restore avatar** to recover an existing
  avatar using its three-word code.

After creating an avatar, use **Save your recovery code** and **I saved it**.
The plaintext code is shown during setup; do not depend on the browser to
keep it for you. Recovery restores the avatar identity. It does **not** restore
an old room, your selector rights, or a media-server/admin login.

Browser storage retains the avatar identity for later visits. When a host
has not chosen a custom avatar, the media-server profile image can be used.

### Participants

The participant list shows who is connected and their avatars. Keep the room
code within a trusted group; the current interface does not offer kick, ban,
or mute controls.

## Admin panel

An authorized host with a media-server administrator account gets an **Admin**
button in the header. It opens settings as an in-party modal. The standalone
`/admin` page also accepts administrator credentials for the configured
provider; being a party selector alone does not grant admin rights.

The panel includes **Require Login to Create Party**, **Force Transcode**,
**Binge-Watch**, enabled quality options, user limits, rate limits, logging,
and session settings. Rate-limit controls pair a request count with a time
window. Saving reports changed settings, rejected values, and any settings
that require restart. Read that result before assuming every field applied.
See [Configuration](Configuration) for the distinction between runtime and
startup settings.

## Troubleshooting

- **Reconnecting to party...** means the socket is recovering. Give it time
  to reconnect; repeated reloads can add to connection rate limits.
- **Could not authenticate with the server, so video will not load** is a
  playback-session problem even if chat works. Use **Retry**, or wait for
  **Retry in [n]s** to finish. Keep the reported detail for the operator.
- **Party no longer exists** means there is no live room to recover at that
  URL. Create or join a current room.
- **Party is locked** means the room needs a host. Use **Login to Become Host**.
- **Preparing video...** or a failed selection concerns the media-server
  preparation step. Use the offered cancel, retry, or library controls;
  **Restart for everyone** affects all streams.
- A **rate-limit message** names the blocked action and its retry delay.
  Wait for that delay instead of repeatedly submitting the same action.
- For buffering, test a lower personal quality and check the media server's
  transcoding status before asking the whole room to restart.

See [Troubleshooting](Troubleshooting) and [FAQ](FAQ) for further diagnosis.
Administrators should also check [Reverse Proxy](Reverse-Proxy) and
[Configuration](Configuration).

## Implementation reference

This guide follows the current 3.0 code, including
[party UI](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/views/PartyView.vue),
[title details](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/components/TitleDetails.vue),
[playback controls](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/components/VideoControls.vue),
and [server playback handlers](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/src/socket_handlers/playback.py).
For integrations, use [Developer Reference](Developer-Reference) and
[SOCKET_API](SOCKET_API).
