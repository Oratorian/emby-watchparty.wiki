# Socket.IO API

This is the WatchParty **3.0** protocol overview, verified against the `3.0-dev` handlers and contract at `3.0.0-beta4`. It is an entry point for client developers, rather than a second copy of every payload definition.

## Current references

Use references from the same tag or commit as the server you are targeting:

- [Socket event JSON schema](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/socket-events.schema.json): generated inbound and outbound payload definitions.
- [Python protocol models](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/src/socket_protocol.py): validation models and event registry.
- [Socket handlers](https://github.com/Oratorian/emby-watchparty/tree/3.0-dev/backend/src/socket_handlers): authorization, state transitions, and event behavior.
- [Generated TypeScript payloads](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/types/socket.generated.ts) and [typed client events](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/types/socket.ts).
- [Repository Socket.IO guide](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/docs/SOCKET_API.md): longer flow explanations, including historical material. Prefer the current contract and handlers if its prose disagrees with them.

On a configured running instance, REST is documented at **`/docs`**, **`/redoc`**, and **`/openapi.json`**. These documentation endpoints remain at the hostname root even when application/API routes use `APP_PREFIX`. A proxy forwarding only that subpath will not expose them; use a trusted backend connection or deliberate root routing. They are unavailable while invalid boot configuration leaves the app in `setup_required` mode.

See [Developer Reference](Developer-Reference) for the broader REST and provider architecture.

## Connection and identity

The Socket.IO transport path is **`${APP_PREFIX}/socket.io`**. An empty prefix gives `/socket.io`. This is a Socket.IO endpoint, so use a compatible Socket.IO client rather than sending raw WebSocket JSON.

| Identifier | Meaning |
|---|---|
| `sid` | Transient Socket.IO connection identifier. It changes on reconnect. |
| `client_id` | Stable browser identity, persisted by the bundled frontend. It is public protocol data, not a credential. |
| `party_id` | Room code. Generated room codes have five characters; inbound handlers normalize them to uppercase. |
| `username` | Display name in the socket join payload. HTTP join uses `display_name` instead. |
| `selection_id` | Identifies a pending video selection for retry/cancel operations. |

HTTP join at `POST ${APP_PREFIX}/api/party/{party_id}/join` establishes the party-bound signed **`ewp_session`** cookie. The socket `connect` lifecycle then emits `connected { sid }`; the client must emit **`join_party`** to enter its room and receive state.

A socket can connect without a usable party cookie, subject to connection limits. That does not grant host status or access to protected HTTP media. Joining, identity replacement, host recovery, and HTTP gates have their own checks. Host recovery requires the server-issued session grant, not just a copied `client_id`.

Keep cookies with HTTP requests and the socket handshake. The backend reads the cookie captured at the handshake, so do not assume that an HTTP join performed later updates an already connected socket's cookie view. The bundled frontend handles its session-binding and reconnect flows; an external client must handle both.

Tabs in the same browser share cookies and identity. Separate profiles or devices are needed for independent viewers. Joining another party can supersede the previous tab's HTTP media session.

## Minimal join pattern

The following illustrates the normal same-origin flow. `clientId` must be a stable identity created and retained by your client; `videoCodecs` must come from actual capability detection, or conservatively contain only `h264`.

```js
import { io } from 'socket.io-client'

const prefix = '' // Match the deployed APP_PREFIX.
const partyId = 'K7N2F'
const username = 'andrew'

const response = await fetch(`${prefix}/api/party/${partyId}/join`, {
  method: 'POST',
  credentials: 'same-origin',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ client_id: clientId, display_name: username }),
})
const result = await response.json()
if (!response.ok || !result.success) throw new Error(result.message || 'Join failed')

const socket = io(location.origin, {
  path: `${prefix}/socket.io`,
  autoConnect: false,
})
socket.on('connect', () => {
  // Runs again after reconnect, with a new sid.
  socket.emit('join_party', {
    party_id: partyId,
    username,
    client_id: clientId,
    video_codecs: videoCodecs,
  })
})
socket.on('sync_state', applyServerState)
socket.on('error', showServerError)
socket.on('join_rejected', showJoinRejection)
socket.connect()
```

`applyServerState`, `showServerError`, and `showJoinRejection` stand for your client's handlers. Register listeners before connecting. Implement session failures, vote state, disconnects, and retry limits as well; a transport connection alone is not a completed join.

## Event families

All application requests below include `party_id`. Consult the contract for required fields, types, defaults, and nullable fields.

| Client events | Purpose | Main server responses |
|---|---|---|
| `join_party`, `leave_party`, `update_avatar` | Enter/leave a room and update identity presentation. | `sync_state`, `user_joined`, `user_left`, `members_update`, `join_rejected`, `party_dissolved` |
| `join_vote` | Vote on a new viewer joining during playback. | `join_vote_started`, `join_vote_pending`, `join_vote_update`, `join_vote_resolved` |
| `select_video`, `retry_video_selection`, `cancel_video_selection`, `stop_video` | Prepare, recover, cancel, or stop room playback. | `video_selection_started`, `video_selection_failed`, `video_selection_cancelled`, `video_selected`, `video_stopped` |
| `change_streams` | Change the caller's audio, subtitles, quality, or allowed media-source selection. | `streams_changed` |
| `play`, `pause`, `seek` | Shared playback controls using absolute media time. | `play`, `pause`, `seek`, `force_pause_before_seek`, `ready_check_update` |
| `stream_ready`, `report_progress`, `heartbeat` | Report readiness and position, and support clock/drift correction. | `ready_check_update`, `all_ready`, `drift_correction` |
| `video_ended`, `auto_advance_cancel`, `set_binge_watch_active` | End-of-video and binge/next-episode flow. | `video_ended`, `binge_watch_state_changed`, `auto_advance_pending`, `auto_advance_cancelled`, `auto_advance_fired`, `binge_finished` |
| `chat_message` | Send room chat, optionally with a `request_id`. | `chat_message`, `rate_limited` |
| `toggle_library`, `set_party_hidden` | Host controls for shared library visibility and public room listing. | `toggle_library`, `party_visibility_changed` |

Host transitions arrive as **`host_changed`**, **`host_left`**, and **`host_reclaimed`**. The general **`error`** event carries a `message`; do not rely on a universal acknowledgement callback or assume every refused operation produces the same event.

## Authentication and room state

The configured provider is selected at boot by `MEDIA_SERVER_TYPE`. Host login uses **`POST ${APP_PREFIX}/api/v2/auth/login`** with the selected media server's account credentials. Media-server access tokens remain server-side.

The host and the person who selected a video are separate roles:

- The host supplies media-server authorization and owns host controls such as room visibility, binge mode, and the shared library toggle.
- The selector identity is stored as `current_video.selected_by`, a stable `client_id`, rather than a `sid`.
- Joined members can send shared play/pause/seek controls. The selector's progress reports advance the party clock; other viewers receive drift correction against that clock.
- Retry/cancel/stop actions have handler-specific ownership checks. Respect current server state and the returned selection identifier.

| Room state | Behavior |
|---|---|
| `UNLOCKED` | Host is available; library access and new selections can proceed. |
| `PLAYING-ONLY` | Host departed during playback; the retained authorization supports the current stream, but new selections are blocked. |
| `LOCKED` | No usable host authorization; library and media operations requiring it are refused. |

A host socket drop starts a five-second recovery grace window. Explicit leave is a deliberate departure. An empty room has a separate 30-second cleanup grace period. A process restart loses room state; clients cannot restore a room just by reconnecting.

HLS requests use the signed session cookie and, with validation enabled, the server-issued token in the returned playlist/segment URLs. Production requires token validation. Preserve returned URLs and query strings through the proxy; never put the media-server API key into a browser client.

## Recovery and synchronization details

- **Reconnect:** every new connection has a new `sid`. Reissue `join_party` with the stable identity and codec report, then apply fresh `sync_state`. Do not continue using stale room membership or stream URLs.
- **Late join:** an unknown viewer may enter a waiting/vote flow. A passing vote restarts playback from the beginning; rejection can include a retry delay. Existing participants normally use the rejoin path.
- **Selection failure:** process `video_selection_failed` and the pending selection state. A partial failure can affect only some viewers. On `video_selection_cancelled`, inspect `cleared_video`; cancellation does not always mean working viewers should discard playback.
- **Ready checks:** seeking while playing pauses clients for buffering. Respond with `stream_ready` once for that readiness cycle and wait for coordinated resume. Avoid event feedback loops from programmatic seeks.
- **Time offsets:** protocol time is absolute media position. An HLS stream rebuilt from a later position can have local `currentTime=0` at that offset. Do not apply the offset twice.
- **Codec reporting:** current allowlisted codec names are `h264`, `hevc`, `av1`, and `vp9`, with H.264 implied. The bundled browser probe currently advertises HEVC only after a positive capability check. Do not claim unsupported codecs to avoid transcoding.

## Validation and rate limits

Inbound payloads are validated against strict protocol models. Send actual numbers and booleans, rather than string forms such as `"12"` or `"false"`. Audio indices cannot be negative; subtitle index `-1` means off. Use the schema rather than copying fields from old examples.

A rate-limited Socket.IO connection can fail with `connect_error` whose `data` contains `code: "rate_limited"` and `retry_after`. Chat uses the application `rate_limited` event with `action: "chat"`, `message`, `retry_after`, and optional `request_id`. Wait before retrying and retain an unsent draft.

HTTP rate limits use 429, `Retry-After`, and a `retry_after` response field. IP-based limits depend on correctly configured trusted proxy networks. See [Configuration](Configuration), [Reverse Proxy](Reverse-Proxy), and [Troubleshooting](Troubleshooting).

## Client implementation references

- [Socket transport and connection recovery](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/stores/socket.ts)
- [Room rejoin on reconnect](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/composables/usePartyReconnect.ts)
- [Room store and session recovery](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/stores/party.ts)
- [Browser codec probing](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/utils/videoCodecs.ts)
