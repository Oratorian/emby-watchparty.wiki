# Hardware Requirements

This page covers the WatchParty **3.0** architecture, verified against the `3.0-dev` source. Emby and Jellyfin are supported through the provider selected by `MEDIA_SERVER_TYPE`.

Capacity depends on three separate systems: the media server producing each viewer's stream, WatchParty proxying that traffic, and the viewer's browser decoding it. A GPU can help the media server, but it does not remove network, storage, decoding, or encoder limits.

## Where the work happens

| Component | Work to plan for |
|---|---|
| Emby or Jellyfin | Reads the source, prepares an independent playback session for each viewer, and copies, remuxes, or re-encodes media as needed. |
| WatchParty | Proxies HLS playlists and segments, serves the UI and subtitles, and manages room state, chat, authentication, and synchronization. |
| Browser | Decodes the delivered video and audio, renders subtitles, and maintains its playback buffer. |

Configure hardware acceleration and GPU device access on the **Emby or Jellyfin service**. WatchParty does not run the media encoder and does not need `/dev/dri` or an NVIDIA device passed into its container for this architecture.

WatchParty must run as **one application worker**. Its room state, administrator sessions, HLS grants, and rate limits are held in memory. Adding workers or replicas does not turn it into a supported distributed deployment. See [Configuration](Configuration) and [Developer Reference](Developer-Reference).

## A playback session is not always a video encode

Each viewer has an independent media-server playback session and HLS stream. This keeps their audio, subtitles, and quality choices separate. It does **not** mean every viewer always needs a full video re-encode.

The actual workload depends on the media server's playback plan:

- **Video copy or remux:** compatible video can be kept while the server prepares HLS output. This is usually much cheaper than video encoding, but still uses source I/O, output I/O, memory, network bandwidth, and potentially audio conversion.
- **Video re-encode:** an unsupported codec, a selected resolution or bitrate cap, subtitle burn-in, or Force Transcode can require decoding and encoding video for that viewer.
- **Mixed party:** one viewer can receive compatible HEVC while another receives H.264 from the same item. Their resource costs can differ.

The bundled frontend probes browser codec support and reports it when joining. An uncertain or missing report falls back to H.264. Browser name alone is not enough to predict HEVC support; the operating system, hardware, and browser media implementation matter too.

Selecting a lower quality may reduce delivered bandwidth while increasing encoder work because video that could previously be copied now needs conversion. Confirm what your media server actually does rather than treating the quality label as a CPU estimate.

## Force Transcode and subtitles

The runtime **Force Transcode** option requests video re-encoding instead of automatic video copy. It can help diagnose seeking problems in copied streams, but it increases the media server's work for each affected viewer.

Hardware encoding still has finite capacity. It also consumes power and may require CPU work for decoding, audio conversion, subtitle rendering, and transfer between devices. Do not size a party on the assumption that hardware acceleration makes transcoding free.

Text subtitles are delivered separately to the browser. Image subtitles that need to be burned into video can change the encoding workload substantially. Test the subtitle tracks your party will use, including switching tracks during playback.

See [Troubleshooting](Troubleshooting) for seek and subtitle diagnosis.

## Hardware acceleration

Hardware acceleration requires usable GPU access on the machine or container running **Emby or Jellyfin**. The WatchParty image needs no GPU passthrough. Select supported acceleration and codecs in the media server's transcoding settings, then verify a new encode in its logs. Check the [Emby acceleration overview](https://support.emby.media/support/articles/Hardware-Acceleration-Overview.html) or [Jellyfin acceleration guide](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/) for your server and platform.

### Intel and AMD on Linux

For Intel QSV/VA-API or AMD VA-API, verify that the host exposes the intended render device:

```bash
ls -l /dev/dri
stat -c '%g' /dev/dri/renderD128
```

Use the actual device path and its owning group ID. Add access to the **media-server** container. This fragment belongs inside that existing service; it is not a complete Compose deployment:

```yaml
devices:
  - /dev/dri/renderD128:/dev/dri/renderD128
group_add:
  - "REPLACE_WITH_DEVICE_GROUP_ID"
```

Some media-server images use their own group configuration, such as `GIDLIST`; follow that image's instructions. Check device permissions as the media-server process user, not just as root. A visible device without permission or compatible userspace drivers still cannot accelerate playback.

For the official Jellyfin image, its documented diagnostic is:

```bash
docker exec jellyfin /usr/lib/jellyfin-ffmpeg/vainfo --display drm --device /dev/dri/renderD128
```

Replace the container and device names for your installation. The equivalent Emby diagnostic depends on its image's included tools. See the primary [Jellyfin Intel guide](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/intel/) and [AMD guide](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/amd/) for driver, permission, and codec checks.

### NVIDIA on Linux

Install a compatible host NVIDIA driver and NVIDIA Container Toolkit, then grant the selected GPU to the **media-server** service through that platform's GPU selector or Docker GPU request. Passing `/dev/dri` alone is not the NVIDIA container setup.

The container runtime must expose the driver libraries required for video. If setting `NVIDIA_DRIVER_CAPABILITIES`, include `video` along with the other capabilities your media-server image needs; the variable replaces the default list. `nvidia-smi` working alone does not prove NVENC/NVDEC is available. See [NVIDIA's container GPU and driver-capability reference](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/docker-specialized.html).

Select NVENC/NVDEC in the media server, enable only supported codecs, and verify an actual encode rather than a copied stream. Follow the [Jellyfin NVIDIA guide](https://jellyfin.org/docs/general/post-install/transcoding/hardware-acceleration/nvidia/) or your Emby image's GPU instructions for compatibility and verification.

## Network and storage capacity

HLS traffic passes through WatchParty, so both the media-server-to-WatchParty connection and the WatchParty-to-viewer connection need capacity for the active streams.

As a first estimate, add the **delivered bitrates** of the viewers and leave room for audio, HLS overhead, other traffic, and bursts. For example, four viewers each receiving approximately 8 Mbit/s video need approximately 32 Mbit/s of video upload, before those additions. This is an estimate, not a supported-user guarantee.

Also consider:

- The media server's source storage and HLS temporary storage.
- The network link between separate media-server and WatchParty machines.
- Your internet upload and each viewer's download connection.
- Reverse-proxy buffering, request timeouts, and any traffic limits.
- The browser device's ability to decode the delivered resolution and codec.

A copied high-bitrate source may put little pressure on the encoder while exhausting upload bandwidth. An encoded low-bitrate stream can do the opposite.

## Choosing hardware

There is no reliable universal table mapping a CPU or GPU to a WatchParty user count. Resolution, frame rate, codec, bit depth, HDR conversion, subtitle burn-in, quality settings, driver support, and other media-server workloads all change the result.

Start with hardware that your selected media server supports for the codecs you actually use. Verify its current hardware-acceleration requirements in that server's documentation, including drivers, container permissions, and any licensing requirements. Then measure your intended workload before buying more hardware.

For an existing installation:

1. Check whether the media server is copying video or encoding it.
2. If it is encoding, inspect its playback or transcoding logs to identify the encoder and any fallback reason.
3. Check CPU, GPU video-engine utilization, storage throughput, and network throughput together.
4. Enable or correct media-server hardware acceleration if it is supported by your hardware and deployment.
5. Re-test with the same source, quality, subtitle selection, and number of viewers.

Platform setup is covered in [Docker Compose](Deployment-Docker-Compose), [Unraid](Deployment-Unraid), [TrueNAS SCALE](Deployment-TrueNAS-SCALE), and [TrueNAS CORE](Deployment-TrueNAS-CORE). Device mappings for encoding belong to the media-server deployment, even if both services run on the same host.

## Benchmark your own party

Use a representative source and a difficult source from your library. Include your expected audio, subtitles, quality settings, and Force Transcode setting.

1. Start one viewer and record the actual media-server playback plan, output bitrate, and resource use.
2. Add viewers with independent identities. Separate browser profiles or devices are useful; ordinary tabs share browser identity and cookies.
3. Exercise start, pause, seek, track changes, late join, and reconnect while the streams are active.
4. Watch for buffering, slow segment production, high upload use, storage delays, and browser dropped frames.
5. Increase the workload gradually, leaving headroom below the first sustained failure.

Record the WatchParty version, media-server version, hardware, encoder, source codec/resolution/bitrate, delivered quality, and subtitle mode. Results without those details should not be reused as a capacity promise for another deployment.

The older wiki's i9-9900K/UHD 630 measurements and fixed per-GPU user counts were historical 2.x observations. They are not a validated WatchParty 3.0 capacity specification and have been removed from this guide.

## Implementation references

- [Provider playback plans](https://github.com/Oratorian/emby-watchparty/tree/3.0-dev/backend/src/providers)
- [Emby stream parameter builder](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/backend/src/stream_builder.py)
- [Browser codec probing](https://github.com/Oratorian/emby-watchparty/blob/3.0-dev/frontend/src/utils/videoCodecs.ts)
- [Troubleshooting](Troubleshooting)
