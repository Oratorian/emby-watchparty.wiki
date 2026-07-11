# User Guide

End-user guide for Emby Watch Party 2.0. Covers the full party
flow: creating, joining, picking a video, the late-joiner vote,
per-user audio / subtitles / quality / version, chat, custom
avatars, and the admin panel.

If you're a developer looking for the Socket.IO event protocol,
see [SOCKET_API](SOCKET_API) instead. If you're trying to deploy
Watch Party, start with the
[Docker Compose](Deployment-Docker-Compose) page (or your
platform's equivalent).

## Table of contents

- [Creating and joining a party](#creating-and-joining-a-party)
- [The host model and library locking](#the-host-model-and-library-locking)
- [Selecting a video](#selecting-a-video)
- [Picking a version (multi-version files)](#picking-a-version-multi-version-files)
- [Playback controls](#playback-controls)
- [Per-user audio, subtitles, quality](#per-user-audio-subtitles-quality)
- [Joining a party that is already watching](#joining-a-party-that-is-already-watching)
- [The vote modal (for existing users)](#the-vote-modal-for-existing-users)
- [The waiting room (for late joiners)](#the-waiting-room-for-late-joiners)
- [Chat, avatars, participants](#chat-avatars-participants)
- [Admin panel](#admin-panel)
- [Troubleshooting](#troubleshooting)

## Creating and joining a party

### Creating a new party

1. Open the Watch Party URL in your browser.
2. Click **Create Party**. You will land in a new party room with
   a 6-character code (e.g. `K7N-2QF`).
3. Share the URL or the code with your friends. They can enter
   the code on the home page to join, or click your shared link.

If the admin has set `REQUIRE_LOGIN=true` (off by default), creating
a party will ask for Emby credentials up front - the creator
becomes host atomically. With the default setting, party creation
is anonymous and any member can promote themselves to host later
by clicking "Login to Become Host."

### Joining an existing party

- **From the home page:** click **Join Party**, enter the code,
  enter your name (or leave it blank for a randomly generated
  name), and click Join.
- **From a shared URL:** click the link you received. You will be
  asked for your name and then dropped into the party.

If there is no video playing yet, you will land directly in the
party room. If a video is already playing, see
[Joining a party that is already watching](#joining-a-party-that-is-already-watching)
below.

### Reload-as-rejoin

Refreshing the page while you're in an active party is treated as
a rejoin, not a new join. Your persistent browser ID (stored in
localStorage as a UUID) lets the server recognise you as the same
member coming back - so a refresh does NOT trigger the late-
joiner vote on yourself, and your stream picks up where it left
off. This works even after a full tab close + reopen.

## The host model and library locking

Every party has exactly one **host**: the Emby-authenticated
member whose access token signs every Emby call for the party.
The host's Emby credentials never leave their browser; the
backend only stores the session token they got back from Emby.

A party has three states based on whether a host is present:

| State | What it means | What works |
|---|---|---|
| **UNLOCKED** | Host is connected | Everything: library browse, video select, audio/sub/quality changes, chat |
| **PLAYING-ONLY** | Host disconnected mid-playback | The in-flight video keeps streaming until it ends naturally. No new picks. Chat still works. |
| **LOCKED** | No host | Library is gated - nobody can browse or select a video. Chat still works. |

When the host disconnects, the party briefly remembers them: a
**5-second grace window** waits for a quick refresh or reconnect
before transitioning out of UNLOCKED. If they come back in time,
nothing changes; if they don't, the party transitions to
PLAYING-ONLY (if a video is active) or LOCKED (if not).

Any party member can unlock a LOCKED party - click "Login to
Become Host" in the header and supply your own Emby credentials.
You become the new host immediately, the lock lifts, and the
library opens for everyone.

## Selecting a video

Any party member can pick a video (in an UNLOCKED party). Click
**Browse Library** to open the library panel, navigate through
your Emby libraries, and click a movie or episode to start it
for the whole party.

The person who picks a video becomes the party's **"selector"**.
This designation matters for two things:

- **Stopping the video:** only the selector can click **Stop
  Video** to end playback for everyone.
- **Tiebreaking late-joiner votes:** if a late-joiner vote ends
  in a tie or times out, the selector's vote decides the
  outcome (more on this below).

The selector designation persists across page refreshes - the
selector's identity is tied to their persistent browser UUID,
not their socket connection.

### Library features

- **A-Z jump bar.** Libraries with 30+ items get an iOS-style
  `#` + A-Z column to the right of the cards. Left-click any
  letter to scroll to the first item starting with that letter.
  Right-click any letter to **filter** the grid to just items
  starting with that letter (right-click the same letter again
  to clear; the active filter pulses cyan). Filter resets when
  you navigate to a different folder or run a search.
- **LIVE badge.** The currently-playing item gets an animated
  equalizer badge on its poster, so you can see what's playing
  at a glance even when the library is open over the player.
- **Browse position persists.** Drilling into Movies > Action
  then reloading the page lands you back in Action with the
  breadcrumb intact. Saved per-browser; falls back to the root
  if the saved item no longer exists.
- **Library auto-opens on Stop Video.** Clicking Stop Video pops
  the library open for everyone in one gesture - no extra clicks
  to find the next thing.

## Picking a version (multi-version files)

When Emby has more than one source file for an item - theatrical
vs director's cut, mp4 vs mkv, 4K HDR vs 1080p, anything that
shows up in Emby's own "Versions" dropdown - Watch Party opens a
small picker modal when the selector clicks the item.

The modal lists every version with its label, container, and
runtime. The selector picks one file and clicks **Play this
version**. **That version is locked party-wide for the whole
playback.** Audio / subtitle / quality changes after the fact
don't switch versions; late joiners and vote-pass restarts land
on the same source.

Single-version items skip the modal entirely - the click goes
straight to playback as before.

## Playback controls

When a video is playing, the standard HTML5 video controls live
on the player itself (play / pause, scrub bar, volume,
fullscreen, native CC button). Below the player sits a custom
controls strip with the dropdowns and buttons that don't fit on
the native controls bar:

- **Audio** dropdown - per-user audio track selection
- **Subtitles** dropdown - per-user subtitle selection (text
  and image subs both supported)
- **Quality** dropdown - per-user bitrate / resolution
- **Jump buttons:** `-30s` / `-10s` / `+10s` / `+30s` - relative
  seek for the whole party (server broadcasts the seek so
  everyone moves together)
- **Skip Intro** button - appears as a CSS overlay during the
  intro segment when Emby has intro markers for the content

### Party-wide vs per-user actions

| Action | Scope |
|---|---|
| Play / pause / seek | Party-wide - propagates to every member |
| Jump buttons / Skip Intro | Party-wide |
| Stop Video | Party-wide, selector only |
| Audio / Subtitles / Quality change | **Per-user** - silent for everyone else |
| Version pick (in library) | Party-wide, locked at select time |

**Drift correction** runs quietly in the background. If one user
falls behind (e.g. due to a temporary network hiccup), the server
nudges only their playback forward so they catch up with everyone
else. Other users are not disturbed.

### Mid-playback seek (everyone buffers)

When someone scrubs or hits a Jump button while playback is
active, every member's player briefly pauses with a "Waiting for
everyone to load" overlay. Each member buffers the new position,
emits a "stream_ready" signal when they're done, and once every
member has reported ready the server resumes playback for the
whole party. This prevents the "I scrubbed but Andrew is still
on the previous scene" problem.

## Per-user audio, subtitles, quality

Each user can choose their own audio track, subtitle track, and
video quality **independently** of the rest of the party. This is
useful when some users prefer the original audio, others want
dubbing, or someone is on a slow connection.

The change is **silent** for everyone else - no party-wide pause,
no buffering overlay. Internally, the backend swaps just your
own Emby transcode for a new one with the requested parameters
and hands you a new stream URL. Your player re-attaches; drift
correction takes care of the small (2-5 second) gap while your
new stream warms up.

A few specifics:

- **Text subtitles** (SRT / ASS / VTT - anything HLS.js can render
  natively) load over a side-channel API call. Switching is
  instant and doesn't restart your stream.
- **Image-based subtitles** (PGS / VobSub) have to be burned into
  the video frames by Emby's transcoder. Switching these
  triggers a stream rebuild - you'll briefly pause while your
  new burned-in stream loads.
- **Quality** is governed by the admin's
  `ENABLED_QUALITY_OPTIONS` setting. By default the dropdown
  exposes the full Emby table (1080p at 60/50/40/30/25/20/15/12/
  10/8/6/5/4 Mbps, 720p at 4/3/2/1.5/1 Mbps, 480p at 1 Mbps /
  720 / 420 kbps, plus resolution-only 360p / 240p / 144p, plus
  `Auto`). The admin can trim this per resolution.
- **`Auto`** means "no bitrate cap, let Emby decide" - and is the
  only option that allows stream-copy (instead of forced
  re-encode), which is the cheapest for your Emby server.

## Binge-watching (auto-next-episode)

Two-tier feature. The admin exposes it deployment-wide, then each
host opts in per session.

- **Admin master toggle** (`/admin` → Binge Watch section). Off
  by default. When off, no host sees the feature. When on, every
  host gets a "Binge ON/OFF" pill in the control strip while an
  Episode is playing.
- **Host per-session toggle** - the pill. Click it to arm
  binge-watching for the current room. Movies, Series roots, and
  anything else where there's nothing to advance to hide the pill.

With binge armed:

- The next episode's library card shows a magenta **NEXT** badge -
  same shape as the LIVE badge but with a play-arrow glyph. The
  room knows what's queued up.
- When the current episode ends, an **Auto-Advance countdown card**
  appears over the player showing the next episode's title,
  `Episode N of M`, and a live progress bar that ticks down. The
  countdown window is tunable via `BINGE_WATCH_COUNTDOWN_SECONDS`
  (default 4).
- **Anyone** in the room can click Cancel during the countdown to
  stop the advance. Chat gets a "X cancelled auto-advance" system
  message.
- After the deadline passes without cancel, the next episode
  auto-plays for the entire room - no one has to click play. It
  goes through the same ready-check phase as any other
  video-selected event so everyone lands on segment 0 together.

**End-of-season**: when the current episode is the last in its
season, no advance is queued. Chat drops a "Season finished -
pick another from the library" message and the library
auto-opens for the host to pick the next season or a different
show.

Manual `select_video` or `stop_video` silently cancels any pending
countdown - no need to hit Cancel first if you know you want a
different next pick.

## Joining a party that is already watching

This is the **late-joiner** scenario. It is handled specially
because of a technical constraint:

Emby creates a separate video transcode for each user. When you
join a party mid-playback, Emby starts a fresh transcode at the
current playback position, but it rounds to the nearest keyframe
- and that keyframe may be several seconds off from where the
other users are. The result is that the time displayed on your
player and on the other users' players might match numerically
but show **different scenes** by up to 15-20 seconds.

To avoid this visual desync, Watch Party asks the existing users
whether to **restart the video from the beginning** so you can
join in sync. If they accept, everyone restarts together and you
all watch from the first frame. If they decline, you are sent
back to the home page.

A few exceptions to the vote flow:

- **You are a known rejoiner** (your persistent browser UUID was
  in the party already): you skip the vote and join silently. A
  refresh or reconnect doesn't pop a vote on yourself.
- **The party is on cooldown** from a recent failed vote: you're
  rejected immediately with a message telling you how many
  seconds to wait.
- **Another vote is already in progress:** you're rejected
  immediately with a message asking you to try again shortly.

## The vote modal (for existing users)

When someone tries to join your party while a video is playing, a
**blocking modal** appears on your screen:

- The modal shows the late joiner's name.
- Two buttons: **Accept** and **Decline**.
- A countdown timer (default 20 seconds, admin-configurable).
- A live list of the other eligible voters and their votes.

After you click Accept or Decline, your vote is locked and you
watch the modal update as others cast their votes. The modal
dismisses as soon as the outcome is decided.

### How the vote resolves

- **Strict majority of yes votes:** the vote passes immediately,
  even if not everyone has voted yet. The video restarts from the
  beginning for all users plus the late joiner.
- **Strict majority of no votes:** the vote fails immediately.
  The late joiner is rejected and sent home. Your playback is
  unaffected.
- **Everyone voted but no strict majority (tie):** the vote
  resolves immediately using the **selector tiebreak rule** (see
  below).
- **Timeout (20s by default):** the selector tiebreak rule is
  applied.

### Selector tiebreak rule

If the vote is a tie or times out, the person who originally
selected the video casts the deciding vote:

- Selector voted yes → pass
- Selector voted no → fail
- Selector did not vote → fail (default)

### Cooldown after a failed vote

After a failed or cancelled vote, the party enters a **30-second
cooldown** (admin-configurable; set to 0 to disable). During this
window, new join attempts are rejected immediately. This prevents
a malicious user from repeatedly hitting your party URL to spam
vote modals on the rest of the group.

## The waiting room (for late joiners)

If you try to join a party that is already watching, you will see
a full-screen waiting room:

- A spinner and "Waiting for party approval" message.
- A countdown timer matching the server's vote timeout.
- A live progress indicator showing how many users have voted so
  far (anonymised - you don't see who voted which way).

### Possible outcomes

- **The vote passes:** the waiting room dismisses and you land in
  the party. The video has restarted from the beginning, and you
  are synchronised with the rest of the party.
- **The vote fails:** you see a short rejection message and are
  redirected back to the home page. You can try joining again
  later (after the cooldown).
- **Another vote is already in progress:** you are rejected
  immediately with a message asking you to try again shortly.
- **The party is on cooldown:** you are rejected with a message
  telling you how many seconds to wait before retrying.
- **You close the tab:** the vote is cancelled and the cooldown
  starts. Other users see a "vote cancelled" message and return
  to their video.

## Chat, avatars, participants

### Chat

- Type a message in the chat composer at the bottom and press
  Enter. Everyone in the party sees it.
- Each message shows the sender's display name and avatar.
- Playback actions (play, pause, seek, stream change) are also
  announced in chat as centred pill bubbles with a cyan
  check-mark icon, so you can scroll back and see who paused
  when.

On narrow screens, the chat panel slides in over the video as a
tap-to-dismiss drawer instead of taking permanent space.

### Avatars

Each member has a persistent avatar identity that survives
refreshes and browser closes. Click "My avatar" in the
participants panel to open the avatar modal. Three options:

- **Upload:** pick an image file from your device.
- **Gravatar:** type an email address; the avatar is fetched
  from Gravatar (no email is stored on the backend).
- **Recover:** type the three-word recovery code shown to you
  the first time you set up an avatar. This restores your
  identity on a different browser.

You can write down the recovery code somewhere safe - there's no
password, just the three words. If you lose the code AND the
browser that has the avatar stored, the avatar is unrecoverable.

Hosts who logged in with Emby and have NOT set their own avatar
fall through to their Emby profile picture automatically.

### Participants

The members panel (toggle from the chat header) lists everyone in
the party with their avatar and display name. "(you)" is added
next to your own entry. Members who joined as host get a small
"Host" badge.

## Admin panel

The admin panel is available at `/admin` (append `/admin` to your
Watch Party URL). It requires Emby administrator credentials -
the login uses Emby's authentication, and Watch Party checks the
`IsAdministrator` policy on the returned auth response.

Every runtime setting except the nine boot-only ones (in `.env`)
can be changed from the admin panel without a restart.

### Sections

- **Auth** - `REQUIRE_LOGIN` toggle (does party creation require
  Emby credentials, or is it anonymous?).
- **Playback** - `FORCE_TRANSCODE` toggle (always re-encode
  instead of letting Emby stream-copy; trades CPU/GPU load for
  reliable seek-into-keyframe behaviour).
- **Quality** - `ENABLED_QUALITY_OPTIONS`: pick which resolutions
  AND which bitrates within each resolution are exposed in the
  per-user quality dropdown. Each resolution has a master toggle
  with a collapsed bitrate disclosure that opens when the
  resolution is on.
- **Logging** - log level (DEBUG / INFO / WARNING / ERROR),
  console vs file, log file path, log format, max file size,
  separate console log level.
- **Security** - max users per party, HLS token validation, HLS
  token expiry, rate limiting, per-IP party creation limit,
  per-IP API call limit.
- **Session** - static session mode (auto-create a fixed party
  ID on startup, useful for single-party deployments where
  visitors get dropped straight into THE party).
- **Late Join Vote** - enable / disable the vote feature, vote
  timeout (seconds), post-vote cooldown (seconds). Set the
  cooldown to 0 to disable the anti-spam cooldown.
- **Binge Watch** - master toggle (`BINGE_WATCH_ENABLED`) that
  gates the feature deployment-wide, plus the countdown window
  (`BINGE_WATCH_COUNTDOWN_SECONDS`, default 4). Hosts opt in per
  session via the "Binge ON/OFF" pill in the party's control
  strip.

### Settings that require a restart

These nine values are defined in `.env` and are NOT editable via
admin panel:

- `WATCH_PARTY_BIND`, `WATCH_PARTY_PORT`
- `APP_PREFIX`
- `SESSION_EXPIRY`
- `EMBY_SERVER_URL`, `EMBY_API_KEY`
- `SESSION_SECRET`, `SESSION_COOKIE_SECURE` (session-cookie
  hardening, added in beta18)
- `CORS_ALLOWED_ORIGINS` (Socket.IO origin allowlist, added in
  beta18)

Changing any of these requires editing `.env` and restarting the
service. Everything else is hot-reloadable via the admin panel.

**Note on `SESSION_SECRET`:** generate ONCE with
`openssl rand -hex 32` and leave it stable. Empty → an ephemeral
per-process key is generated at boot with a loud warning; every
restart kicks all users out of their party (fine for local dev,
catastrophic in production).

## Troubleshooting

### "Party is locked"

The party has no host. Click "Login to Become Host" and supply
Emby credentials, or wait for someone else to do it.

### "I joined a party but the waiting room never goes away"

The vote may be stuck because an existing user is idle or
unresponsive. The watchdog will fire after the vote timeout (20s
by default) and apply the selector tiebreak rule. If that does
not resolve it, ask an existing user to vote explicitly.

### "I was the late joiner and got 'cooldown' errors"

A recent vote failed or was cancelled in that party, and the
party is in a 30-second cooldown to prevent spam. Wait the number
of seconds shown in the error message and try again.

### "Skip Intro / scrub bar restart from 0"

The source is being stream-copied (default behaviour). Toggle
**Force Transcode** in `/admin` to force re-encoding with uniform
6-second segments. See [Troubleshooting](Troubleshooting) for
details.

### "My video is out of sync with others"

- If you just joined, wait a few seconds for drift correction to
  catch you up.
- If you just changed quality or audio, the silent rebuild
  should have re-synced you - if it didn't, a refresh
  rejoins via your persistent browser UUID and re-pulls the
  current stream.
- If you are still out of sync, check your network. A slow
  connection causes buffering lag that drift correction will try
  to fix automatically.

### "The vote modal is blocking my screen and I cannot dismiss it"

That is intentional - the modal is blocking until you vote or the
timeout expires. Click **Accept** or **Decline** to dismiss it.

### "I get 'another user is currently waiting for approval'"

Another late joiner is voting right now. Only one vote can run at
a time. Wait for the current vote to finish and try again.

### "My avatar disappeared after the server restarted"

The Watch Party container is missing the `/app/data` and / or
`/app/images/avatars` volume mounts. See the
[Troubleshooting](Troubleshooting#avatars-vanish-every-time-the-container-restarts)
page and your deployment guide for how to add them. Existing
avatars are not recoverable from this state; members need to
re-upload or re-link.

## Related pages

- [Home](Home)
- [FAQ](FAQ)
- [Troubleshooting](Troubleshooting)
- [Hardware Requirements](Hardware-Requirements)
