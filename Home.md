# Emby Watch Party Wiki

Emby Watch Party 3.0, **Director's Cut**, lets a group watch together while each viewer chooses their own audio, subtitles, quality, and playback version. It connects to an **Emby or Jellyfin** server and proxies the media to viewers, so the media server can remain on your internal network.

This wiki is the deployment and user handbook for the 3.0 line. Existing 2.x operators should start with [Migration to 3.0](Migration-to-3.0): the media-server variables were renamed, production settings are stricter, and an upgrade needs preparation before the new container can serve the app.

## Choose your starting point

| What you want to do | Start here |
| --- | --- |
| Upgrade an existing installation | [Migration to 3.0](Migration-to-3.0) |
| Deploy a fresh installation | [Docker Compose](Deployment-Docker-Compose), then [Configuration](Configuration) and [Reverse Proxy](Reverse-Proxy) |
| Configure a NAS or appliance | The [deployment guides](#deployment-guides) below |
| Create or join a party | [User Guide](User-Guide) |
| Plan hardware and GPU acceleration | [Hardware Requirements](Hardware-Requirements) |
| Diagnose a failed startup or playback problem | [Troubleshooting](Troubleshooting) |
| Understand a recurring behavior | [FAQ](FAQ) |
| Build a client or contribute code | [Developer Reference](Developer-Reference) and [Socket.IO API](SOCKET_API) |

## Deployment guides

- [Docker Compose](Deployment-Docker-Compose): production environment, persistent storage, GPU setup for the media server, and update/rollback steps.
- [Unraid](Deployment-Unraid): container template fields, appdata paths, proxy configuration, and hardware-acceleration placement.
- [TrueNAS SCALE](Deployment-TrueNAS-SCALE): Docker-based Apps and the supplied custom-app artifact.
- [TrueNAS CORE](Deployment-TrueNAS-CORE): run the Linux container on a separate supported host or an appropriate Linux guest; it is not a native FreeBSD application.
- [CasaOS](Deployment-CasaOS): import and edit the supplied Compose artifact.
- [Portainer](Deployment-Portainer): deploy and maintain the Compose service as a stack.

## What changes in 3.0

| Area | What to expect |
| --- | --- |
| Media servers | Explicit Emby or Jellyfin provider selection at startup. Jellyfin playback uses HLS; progressive files, Live TV, and SyncPlay are outside the supported path. |
| Library | Title details, season/episode selection, global search, filtering and sorting, plus host-owned favorites, played status, and playlists. |
| Playback | A separate media-server session for each viewer, capability-aware codec selection, synchronized controls, drift correction, and clearer preparation/recovery feedback. |
| Rooms | Parties start unlisted. The host can list the room; knowing its code still permits joining, so unlisted is not an access-control setting. |
| Configuration | Environment-only boot settings, strict production checks, enforced rate limits, read-only migration preflight, and separate liveness/readiness probes. |
| Integrations | `/api/v2` replaces the old media and host-authentication REST routes. Party, admin, avatar, quality, probe, version, and HLS route families remain. |

The [User Guide](User-Guide) explains the current controls and permissions. The [source changelog](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/CHANGELOG.md) covers the complete 3.0 development cycle.

## How streaming and hardware fit together

The media server reads your library and prepares each viewer's HLS stream. Compatible video may be copied or remuxed; codec conversion, quality limits, subtitle burn-in, or Force Transcode can require a real video encode. Separate viewer sessions therefore do not always mean separate full video encodes.

GPU passthrough, drivers, and encoding permissions belong to the **Emby or Jellyfin service that runs FFmpeg**. Keep those mappings when using hardware acceleration. Watchparty manages the room and proxies streams; plan its networking and the media server's encoding capacity together. See [Hardware acceleration](Hardware-Requirements#hardware-acceleration) for Intel, AMD, and NVIDIA guidance.

The host authenticates with the configured media server and provides the account used for the party's library access. Guests can join without media-server accounts. Login credentials are sent to Watchparty for upstream authentication; the host's resulting access token is retained server-side. See [User Guide](User-Guide#the-host-model-and-library-locking) for the room states.

## Image versions and older installations

Deployment examples pin `ghcr.io/oratorian/emby-watchparty:3.0.0`. Use that tag only after the image is published. To test 3.0 beforehand, replace it with an exact published beta tag or build the `3.0-dev` source. Check the [container package](https://github.com/Oratorian/emby-watchparty/pkgs/container/emby-watchparty) and [release notes](https://github.com/Oratorian/emby-watchparty/releases) before upgrading.

- An exact version tag or recorded digest makes an update deliberate.
- `:latest` follows stable releases and may cross a major-version boundary. It does not select the 3.0 beta line during beta testing.
- `:devel` and `:nightly` are moving prerelease tags; confirm what they contain before using them.
- `:2` stays on the stable 2.x major line; `:legacy` identifies the old 1.x deployment line.
- Stable `:3` and `:3.0` tags require a published stable 3.x release. Do not assume they exist during beta testing.

For older behavior, use the documentation shipped with your pinned release. The [2.1.5 README](https://github.com/Oratorian/emby-watchparty/blob/v2.1.5/README.md) covers the stable 2.x configuration. Consult the repository's [security policy](https://github.com/Oratorian/emby-watchparty/blob/main/SECURITY.md) for support status rather than assuming an old image remains maintained.

## Project and support

- [Main repository](https://github.com/Oratorian/emby-watchparty)
- [Issue tracker](https://github.com/Oratorian/emby-watchparty/issues)
- [Discord support](https://discord.gg/RWUpxq9xsA)
- [Security reporting](https://github.com/Oratorian/emby-watchparty/security/advisories)

For support, include the Watchparty version, selected provider, deployment platform, browser, and relevant redacted error messages. Keep API keys, session secrets, cookies, recovery codes, and token-bearing stream URLs private. Report vulnerabilities through private security reporting rather than a public issue.
