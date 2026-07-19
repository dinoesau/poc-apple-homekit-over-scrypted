# AGENTS.md

## Project goal

Emulate a HomeKit camera on macOS by looping `video_h264.mp4` so it shows up in the Apple Home app.
Current architecture: `ffmpeg` (loop) + `mediamtx` (RTSP server) run in Docker; the HomeKit bridge runs natively on the Mac.

## Environment Notes (learned from real sessions)

### HomeKit / Bonjour on macOS with Docker

- Docker Desktop on Mac does not bridge mDNS/multicast to the LAN, even with "Enable host networking" turned on.
- Containers advertise their internal VM IP (192.168.65.x), which iOS devices cannot reach, so HomeKit pairing hangs forever.
- TCP port forwarding does work, so snapshots and pairing succeed if you register the mDNS record manually from the Mac with `dns-sd -R "Name" _hap._tcp local <port> "id=XX:XX:XX:XX:XX:XX" "sf=1" "ci=2" "pv=1.1"`.
- But SRTP video (UDP) from a container still does not reliably reach the iPhone.
- Rule: run HomeKit bridges (Homebridge, Scrypted) NATIVELY on macOS, never in Docker.
- Supporting services like mediamtx and ffmpeg RTSP loops are fine in Docker, since the native bridge reads them via `localhost:<port>`.
- Verify mDNS from the Mac with `dns-sd -B _hap._tcp local.` and TCP reachability with `nc -z <ip> <port>`.
- `tcpdump` on macOS requires sudo; filter out mDNS noise with `and not port 5353` and write to a file with `-w` for later analysis with `tcpdump -nr`.

### Scrypted specifics (current bridge)

- Run Scrypted NATIVELY on the Mac, never in Docker. Install with `npm i @scrypted/server` in the project dir and launch with `nohup npx scrypted-serve > scrypted.log 2>&1 &`.
- Scrypted server UI: `https://localhost:10443` (self-signed cert). Insecure HTTP on 11080. Volume lives at `~/.scrypted/volume` (server data, not an install).
- First-run admin account is created by `POST /login` with `{username,password}` when no users exist; the response body's `token` field is the long-lived user token used as password for the CLI and `@scrypted/client`.
- The `scrypted` CLI (run via `npx -y scrypted@latest ...`) needs a TTY for `login`, so in headless sessions write `~/.scrypted/login.json` manually as `{ "127.0.0.1:10443": { "username": "...", "token": "..." } }` (the body of `GET /login` with Basic auth).
- Install published plugins with `npx scrypted install <pkg> 127.0.0.1:10443`, e.g. `@scrypted/rtsp` (RTSP Camera) and `@scrypted/homekit`. Snapshot (`@scrypted/snapshot`) and Rebroadcast (`@scrypted/prebuffer-mixin`) come in as deps of the RTSP plugin.
- The RTSP camera's stream URL setting key is `urls` (multiple). When setting it via RPC (`device.putSetting('urls', value)`), pass an ARRAY of strings, not a JSON string. `RtspCamera.putSettingBase` calls `putRtspUrls(t)` which does `t.filter(...)`, so a string value is silently dropped and `getVideoStreamOptions()` returns empty, producing `video streams not set up or no longer exists` on every live view.
- The bare `@scrypted/rtsp` camera has no native snapshot support. Add the Snapshot Plugin mixin (device id of `@scrypted/snapshot`) to the camera, otherwise HomeKit logs `Camera does not provide native snapshots. Please install the Snapshot Plugin.` and the Home app shows no preview.
- Enable HomeKit on a camera by adding the HomeKit plugin device id to the camera's mixins: `camera.setMixins(['<homekitId>', '<snapshotId>'])`. The HomeKit bridge publishes all mixin-enabled devices as one accessory; the pincode and QR live in the HomeKit plugin device's settings (`pincode`, `qrCode`, `portOverride`).
- Scrypted + Homebrew ffmpeg works for live video. HomeKit negotiates OPUS audio here (not AAC-ELD), and Homebrew ffmpeg has `libopus`, so audio works without `libfdk_aac`. `libfdk_aac` is only needed when HomeKit requests AAC-ELD.
- Log warnings `packet loss N` and `No video codec reported. This stream may fail. Enable the Rebroadcast Plugin.` are non-fatal; live video still plays. The `Media Stream reconfiguration was requested. Upgrade to Scrypted NVR for adaptive bitrate support.` message just means Scrypted does not do adaptive bitrate in the free build.
- `Scrypted Server Addresses are not set in Scrypted settings.` warning appears when the server's external addresses are unset; it did not block streaming on LAN. Setting them to the Mac's wired IP in Scrypted Settings is recommended if streaming issues appear.

### Homebridge specifics

- Run it with `npx hb-service run -U <storage-path>` so the web UI on port 8581 actually starts; the `config` platform plugin alone does not open the port.
- `ffmpeg-for-homebridge@0.0.9` (pinned by homebridge-camera-ffmpeg 3.1.4) has no darwin-arm64 binary; install `ffmpeg-for-homebridge@latest` (2.x) and run its `install.js` manually if the postinstall script was blocked.
- The Homebrew ffmpeg build lacks `libfdk_aac`, which HomeKit needs for AAC-ELD audio; the ffmpeg-for-homebridge 2.x binary includes it.
- In homebridge-camera-ffmpeg, `videoProcessor` belongs at the PLATFORM level of config.json, not inside the camera object or `videoConfig`.
- For HomeKit live view with libx264, add `encoderOptions: "-preset ultrafast -tune zerolatency -x264-params repeat-headers=1:keyint=30"` so SPS/PPS repeat with every keyframe; otherwise iOS receives RTP packets but never decodes.
- homebridge-camera-ffmpeg 3.1.4 is effectively unmaintained; for camera-to-HomeKit work prefer Scrypted, which handles SPS/PPS, SRTP, and timing correctly out of the box.

## Current state

The HomeKit camera emulation works end to end: the iPhone Home app shows the looping video as a live camera.

```mermaid
flowchart LR
    subgraph Docker[Docker Desktop]
        F["ffmpeg loop<br/>video_h264.mp4"] -->|"H264 720p30 + AAC"| M["mediamtx<br/>RTSP server"]
    end
    subgraph MacNative[macOS native]
        S["Scrypted server<br/>https://localhost:10443"] -->|"rtsp://localhost:8554/fakecam"| M
        S -->|"@scrypted/rtsp camera 'FakeCam'"| HKP["@scrypted/homekit<br/>bridge plugin"]
    end
    HKP -->|"mDNS _hap._tcp 'Scrypted E967'<br/>SRTP video + OPUS audio over UDP"| IP["iPhone Home app"]
    S -.->|"admin token"| CLI["scrypted CLI /<br/>@scrypted/client RPC"]
```

Components:

- `mediamtx` + `ffmpeg` run via `docker compose up -d` and serve the loop at `rtsp://localhost:8554/fakecam` (do not touch).
- Scrypted runs NATIVELY (`nohup npx scrypted-serve > scrypted.log 2>&1 &`, PID varies). Admin: `admin` / `scrypted-admin-26`. Volume at `~/.scrypted/volume`.
- Plugins installed: `@scrypted/rtsp` (id 19), `@scrypted/homekit` (id 26), `@scrypted/snapshot` (id 20).
- Camera device `FakeCam` (id 28) with mixins `[26, 20]` (HomeKit + Snapshot). Setting `urls = ["rtsp://localhost:8554/fakecam"]`.
- HomeKit bridge advertises as `Scrypted E967` via `_hap._tcp.local`. Pairing pincode `016-12-711`, bridge port `41145` (open on `192.168.101.105`).
- Homebrew ffmpeg at `/opt/homebrew/bin/ffmpeg` (has `libopus`, no `libfdk_aac`); fine because HomeKit negotiates OPUS audio on this LAN.
- Homebridge native is stopped (port 51826 free). Its config and pairing keys live in `homebridge-volume/` as a fallback.

Automation scripts in the project dir:

- `setup-camera.js` - idempotent: creates the FakeCam RTSP camera, sets `urls` (as array), and sets mixins to `[homekitId, snapshotId]`.
- `check-status.js` - prints camera mixins and the HomeKit pincode/port.
- `check-camera.js` - dumps camera settings and `getVideoStreamOptions()`.
- `test-stream.js` - takes a snapshot to `snapshot-test.jpg` and prints the ffmpeg input args for the stream.
- `explore.js` - lists all Scrypted devices.

To restart Scrypted after a reboot: `nohup npx scrypted-serve > scrypted.log 2>&1 &` from the project dir (Node v22 via nvm). Docker containers come back via `docker compose up -d`.
