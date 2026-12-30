# Engineering findings

Working notes for `obs-icecast`: what the wire protocol actually looks like,
what was measured against a real server, and — most importantly — **what does
not work**, so nobody spends a day re-attempting a dead end.

Everything here was observed on this machine or against the live Radio.co
endpoint. Where a number is a measurement it says so.

Last updated: 2026-07-26.

---

## 1. Wire protocol

The plugin speaks two protocols. In both cases **raw MP3 frames follow the
handshake with no container** — no ADTS, no Ogg, no framing of any kind. This
is exactly what butt does: `snd_stream_thread`
(`butt-1.46.0/src/port_audio.cpp:785-905`) encodes with LAME and hands the
buffer straight to a `xc_send` function pointer (`:799-809`) that writes it to
one TCP socket.

### 1.1 Icecast / Liquidsoap harbor — `SOURCE` (default)

```
SOURCE /<mount> HTTP/1.0\r\n
Authorization: Basic <base64(username ":" password)>\r\n
Host: <server>:<port>\r\n
User-Agent: obs-icecast/<version>\r\n
Content-Type: audio/mpeg\r\n
ice-name: <station name>\r\n
ice-genre: <genre>\r\n
ice-url: <url>\r\n            <-- omitted entirely when the URL is empty
ice-public: <0|1>\r\n
ice-bitrate: <kbps>\r\n
ice-audio-info: ice-bitrate=<kbps>;ice-channels=<n>;ice-samplerate=<hz>\r\n
\r\n
```

A `200` means connected. Anything else is mapped to a human-readable error:

| Status | Message shown |
|---|---|
| `401` | `Invalid username or password` |
| `403` | `Mount point <mount> is already in use` |
| `404` | `Mount point <mount> not found on server` |
| other | `Server rejected connection:` plus the first response line |

`SOURCE` is used rather than `PUT`. Both authenticate on this harbor; `SOURCE`
with `HTTP/1.0` avoids the `Expect: 100-continue` round trip.

Captured from the real code path (`src/icy-protocol.c`) against a local
listener:

```
SOURCE / HTTP/1.0
Authorization: Basic <redacted>
Host: 127.0.0.1:9099
User-Agent: obs-icecast/1.0.0
Content-Type: audio/mpeg
ice-name: Radyo ÖzÜ
ice-genre: Various
ice-public: 0
ice-bitrate: 128
ice-audio-info: ice-bitrate=128;ice-channels=2;ice-samplerate=48000
```

That `Authorization` value decodes to `source:<password>` and is byte-identical
to the header proven against the live server during planning.

### 1.2 SHOUTcast v1 — legacy ICY

Kept as a second protocol option. Send the bare password, wait for a response
containing `OK`, then the `icy-*` headers:

```
<password>\r\n
        -> server replies, must contain "OK"
icy-name:<name>\r\n
icy-genre:<genre>\r\n
icy-url:<url>\r\n
icy-pub:<0|1>\r\n
icy-br:<kbps>\r\n
content-type:audio/mpeg\r\n
\r\n
```

Note butt connects SHOUTcast v1 on **`port + 1`** for audio
(`butt-1.46.0/src/shoutcast.cpp:66-217`), but metadata goes to the **base
port**. This plugin's metadata call follows that and uses `params->port`.

### 1.3 Metadata

Opens a **fresh short-lived TCP connection each time** and closes it
immediately. The audio socket is never touched, so a title update cannot
interrupt or corrupt the stream. butt does the same
(`butt-1.46.0/src/icecast.cpp:502` opens, `:594` closes).

Icecast form — **one free-text `song=` parameter, nothing else**:

```
GET /admin/metadata?mode=updinfo&mount=<mount>&song=<pct-encoded> HTTP/1.0\r\n
Authorization: Basic <base64>\r\n
Host: <server>:<port>\r\n
User-Agent: obs-icecast/<version>\r\n
\r\n
```

SHOUTcast v1 form (mirrors `butt-1.46.0/src/shoutcast.cpp:264-267`):

```
GET /admin.cgi?pass=<pct-encoded>&mode=updinfo&song=<pct-encoded>&url= HTTP/1.0\r\n
User-Agent: ShoutcastDSP (Mozilla Compatible)\r\n
Host: <server>:<port>\r\n
\r\n
```

Percent-encoding is byte-wise over UTF-8: unreserved `A-Za-z0-9-_.~` pass
through, every other byte becomes `%XX` in **uppercase** hex. Verified
round-trip:

```
Güneş - Kayıp Şarkı
  -> G%C3%BCne%C5%9F%20-%20Kay%C4%B1p%20%C5%9Eark%C4%B1
  -> Güneş - Kayıp Şarkı          (exact match)
escapes: C3 BC C5 9F 20 20 C4 B1 20 C5 9E C4 B1   (all uppercase, space is %20 not +)
```

No `charset` parameter is sent — plain percent-encoded UTF-8 round-tripped
correctly against the live server. butt's optional one is
`butt-1.46.0/src/icecast.cpp:558-564` if it is ever needed.

Since 1.3.0 updates are **not** de-duplicated: every **Update** press sends,
so pressing it again is the retry after a failure. Titles go out from the
dock's `TitleSync` worker rather than the output's `update` callback, with
retries after 5, 10 and 20 s when the server gave no usable answer (§8).

---

## 2. The Radio.co endpoint

**Use `maple.radio.co:4192` with SHOUTcast v1.** This is the endpoint `~/.buttrc`
was already configured with, and it is the only one that actually carries
audio for this station.

The "DJ" endpoint `s3ab6bdcb9.dj.radio.co:80` looks correct and is not — see
§3.6. A `200 OK` on the handshake does **not** mean the station will take your
audio.

### 2.1 The working endpoint

| | |
|---|---|
| Host | `maple.radio.co` |
| Configured port | `4192` |
| **Source port** | **`4193` — the configured port + 1** |
| Protocol | SHOUTcast v1 (`type = 2` in `~/.buttrc`) |
| Password | the bare 12-char token from the dashboard (hex-looking, e.g. `a1b2c3d4e5f6`) |

Handshake response is `OK2\r\nicy-caps:11\r\n\r\n`. It authenticates properly —
a wrong password returns `Invalid password\r\n\r\n`, an empty one returns
nothing.

**The port split is mandatory and is easy to get wrong.** Port `4192` does not
answer a source handshake at all (it serves HTTP and returns `404 Not found`);
only `4193` does. butt applies the same `+1`
(`butt-1.46.0/src/shoutcast.cpp:66-217`). Metadata, however, goes to the
**base** port `4192` via `/admin.cgi`, so the offset belongs in `icy_connect`
only and must not be applied in `icy_update_metadata`.

### 2.2 Credentials

The two passwords floating around are the same secret in two encodings:

```
base64("<station-id>-<token>") = "<the long dashboard blob>"
```

For this station the station-id is `s3ab6bdcb9` and `<token>` is the same
12-char value `~/.buttrc` stores. The DJ harbor wants the whole base64 blob as
an HTTP Basic password; SHOUTcast v1 wants the bare token. The Radio.co
dashboard shows the base64 form URL-encoded with a trailing `%3D`; both that
and the decoded `=` form authenticate, so the trailing-`%3D` detail is a red
herring — both were tested and both return `200`.

Neither value is reproduced here. Read them from the Radio.co dashboard, or
from the `[Radyo ÖzÜ]` section of `~/.buttrc` on the old machine.

### 2.3 Checking state

`https://public.radio.co/stations/s3ab6bdcb9/status` → `source.type` is
`automated` or `live`, `current_track.title` is the now-playing string.

Measured through the finished plugin against the live station:
`automated` → **`live` within 7 s**, metadata visible on air ~20 s after
pressing Update, and back to `automated` within ~20 s of disconnecting.

**Metadata only lands while the source is live** — this is a reliable liveness
probe. Verified by control: titles pushed while automated (`authprobe`, `ctl`)
returned `200` and never appeared in `history`, while a title pushed during a
live session did.

## 3. Negative results

The most valuable section. Each of these looked reasonable and is wrong.

### 3.1 FFmpeg's `icecast://` protocol cannot be used

It refuses a bare `/` mount outright:

```
No mountpoint (path) specified!
```

Radio.co's harbor has *only* the bare `/` mount (§2), so the two are
fundamentally incompatible. This rules out the obvious "just point ffmpeg at
it" approach.

### 3.2 OBS's built-in Custom Output (FFmpeg) cannot carry this

Two independent blockers:

- The `mp3` muxer's **default video codec is `png`** (`ffmpeg -h muxer=mp3`).
  OBS creates a video stream whenever the container has one, so it would
  PNG-encode the entire canvas alongside the audio.
- That muxer buffers attached-picture packets for a **trailer that never runs
  on a live stream**, so those frames are never flushed.

A WAV-over-TCP → external `ffmpeg` relay was prototyped and did work, but it
means two artifacts and a babysat external process, which defeats the point of
a single installable plugin.

### 3.3 The station name cannot be changed on a live connection

- `ice-name` travels **only in the handshake** and is never re-sent.
- A `name=` metadata parameter returns `200` and **changes nothing** —
  verified live, the title was untouched.
- Radio.co's public status payload has no station-name field at all (only
  `status`, `source`, `current_track`, `history`, `collaborators`, `relays`);
  the name listeners see comes from the dashboard.

So renaming genuinely requires a reconnect. The dock exposes this honestly as
an **Apply Name** button that reconnects, rather than pretending the field is
live-editable.

### 3.4 `artist=` + `title=` work but are deliberately unused

The harbor accepts them and composes the result **server-side** as
`"<artist> - <title>"` — verified live: `artist=BBB%20artist&title=CCC%20title`
came back as `"BBB artist - CCC title"`.

That reformatting is exactly what is not wanted here. The requirement is that
the typed line reaches listeners verbatim, so the plugin sends a single
free-text `song=` and never splits. Do not "improve" this by re-adding the
split.

### 3.5 Radio.co cannot be driven from Settings → Stream

That slot holds exactly one service, and it has to be Kick. An RTMP
multistream plugin does not help either: those create `rtmp_output` targets and
have no audio-only mode, so an HTTP/Icecast audio stream is outside what they
can express.

The plugin therefore runs its own output. The built-in Stream output, the
built-in Recording output, and this `icecast_output` are three independent
outputs and run concurrently.

What *is* possible — and is implemented — is subscribing to the frontend's
stream lifecycle events (`OBS_FRONTEND_EVENT_STREAMING_STARTED` / `_STOPPED`),
which is what the optional *Connect with OBS "Start Streaming"* checkbox uses.

### 3.6 The `.dj.radio.co` Icecast harbor authenticates but silently discards audio

**The most expensive dead end here, because every signal says it is working.**

`s3ab6bdcb9.dj.radio.co:80` is a real Liquidsoap source harbor. It resolves, it
accepts `SOURCE / HTTP/1.0`, it validates credentials — a wrong password gets
`401`, the right one gets `HTTP/1.0 200 OK`. The plugin logged
`[icecast] connected` and `streaming started`, and the dock showed `● Live`.

It then **never reads a single byte of audio.**

Measured with a plain Python socket, no plugin involved:

| Sender | Bytes accepted | Then |
|---|---|---|
| 10 s send timeout | 135,168 | `EAGAIN` at t=18.5 s |
| **75 s** send timeout | **135,168** | `EAGAIN` at t=83.5 s |

`SO_SNDBUF` on that socket is 131,520. So the "accepted" bytes are just the
local kernel send buffer filling up — the far end consumed **nothing**, and
waiting four times longer changed nothing, which rules out a slow source-attach.

The same test against `maple.radio.co:4193` pushed **640,557 bytes over 40 s**
— 4.9× the send buffer — with no stall at all, and the station flipped to
`live`. That is what a server actually consuming audio looks like.

**The symptom this produced.** Because the kernel buffer holds ~8 s of 128 kbps
audio and the plugin set `SO_SNDTIMEO` to 10 s, `send()` blocked and returned
`EAGAIN` about 18-20 s after connecting, every time:

```
19:31:24.881: [icecast] connected to s3ab6bdcb9.dj.radio.co:80/ (128 kbps)
19:31:44.006: [icy] send failed: Resource temporarily unavailable
```

That looked like a plugin bug and was not one. Do not "fix" it by lengthening
the send timeout or retrying `EAGAIN`; the endpoint is simply wrong for this
station.

**Lesson.** A `200` handshake proves authentication, nothing more. The only
proof that an audio endpoint works is bytes being drained over time —
specifically, more bytes than `SO_SNDBUF`. Anything at or under the send-buffer
size proves only that the kernel accepted them.

---

## 4. Four bugs that only a real run exposed

### 4.1 No audio on the wire

**Symptom.** The handshake succeeded, the log said `[icecast] streaming
started`, the dock showed `● Live`, metadata updates landed — and the server
received **0 bytes of audio**. A station would have gone "live" and broadcast
pure silence.

**Cause.** `icecast_start()` called `obs_output_begin_data_capture()` without
first calling `obs_output_initialize_encoders()`. Without that call the audio
encoder is never started, so no packets are ever produced and
`encoded_packet` is never invoked. Every in-tree encoded output does both, e.g.
`plugins/obs-outputs/flv-output.c`:

```c
if (!obs_output_can_begin_data_capture(stream->output, 0))
        return false;
if (!obs_output_initialize_encoders(stream->output, 0))
        return false;
```

**Fix.** Both calls now guard `icecast_start()` in
`src/icecast-output.c`.

**Why it hid.** Nothing upstream fails. The socket connects, the protocol is
correct, the UI is correct. Only counting bytes at the far end reveals it —
which is why the verification harness parses MP3 frames instead of just
checking that a connection happened.

**Measured after the fix** (~16 s of streaming into a local sink):

```
bytes received : 254976
mp3 frames     : 664
first frame hdr: fffb9464     -> MPEG1 Layer III, 128 kbps, 48 kHz
bitrates seen  : [128]
samplerates    : [48000]
```

254,976 bytes over ~16 s is 128 kbps, and 664 frames × 1152 samples ÷ 48000 Hz
= 15.94 s. Both cross-check.

### 4.2 Double free of the dock widget on quit

**Symptom.** Quitting OBS gracefully, the log stopped dead at:

```
Tried to call obs_frontend_remove_event_callback with no callbacks!
Tried to call obs_frontend_remove_dock with no callbacks!
```

No `[obs-icecast] plugin unloaded`, no profiler summary, no
`Number of memory leaks:` line — OBS was dying part-way through shutdown. Easy
to miss, because the process still "exits" and nothing is obviously broken
until you compare against a healthy shutdown.

**Cause.** `radioco_dock_free()` was calling `obs_frontend_remove_dock()` and
then `delete dock` from `obs_module_unload`. Both are wrong, for the same
underlying reason: **OBS tears the frontend down before it unloads modules.**

Looking at what registration actually does
(`frontend/OBSStudioAPI.cpp:336-357`):

```cpp
OBSDock *dock = new OBSDock(main);
dock->setWidget((QWidget *)widget);
```

The `OBSDock` is parented to the main window, and `setWidget()` **reparents our
widget into it**. So when the main window is destroyed, Qt destroys the
`OBSDock` and our widget with it. By `obs_module_unload` the pointer is
dangling and `delete` double-frees. The frontend callback list is likewise
already gone, which is what the two warnings were saying.

**Fix.** Two parts:

- The static pointer is a **`QPointer<RadioCoDock>`**, which Qt nulls
  automatically when the widget is destroyed, so the stale pointer can never be
  dereferenced.
- `radioco_dock_free()` no longer calls any frontend API and never deletes the
  widget; all real teardown happens in the `OBS_FRONTEND_EVENT_EXIT` handler,
  which is the last point at which the frontend is still alive. This is exactly
  what `plugins/decklink-output-ui/decklink-ui-main.cpp` does — it stops its
  outputs on `EXIT` and from `obs_module_unload`, and never calls
  `obs_frontend_remove_dock` at all.

**After the fix**, shutdown runs to completion:

```
[obs-icecast] plugin unloaded
Number of memory leaks: 0
```

with no `remove_dock with no callbacks` warning. (Two
`remove_event_callback with no callbacks!` lines remain in the log — those come
from other bundled plugins, not this one, and were present before this plugin
was installed.)

### 4.3 SHOUTcast v1 connected to the wrong port

**Symptom.** With the protocol set to SHOUTcast v1 and the port set to the
`4192` from `~/.buttrc`, connecting failed or hung — the plugin was talking to
the admin/listener port, which never answers a source handshake.

**Cause.** `icy_connect()` passed `params->port` straight to
`icy_tcp_connect()` for both protocols. SHOUTcast v1 splits its ports: the
configured port is the admin port and **the source port is port + 1**. butt has
always done this (`butt-1.46.0/src/shoutcast.cpp:66-217`); the plugin did not.

Measured, with the correct password:

```
maple.radio.co:4192 -> <no response to the password handshake>
                       (HTTP GET returns "404 Not found" — it is a web port)
maple.radio.co:4193 -> OK2\r\nicy-caps:11\r\n\r\n
```

**Fix.** `icy_connect()` adds `+ 1` for `PROTOCOL_SHOUTCAST_V1` only. The
offset deliberately does **not** apply to `icy_update_metadata()`, because
`/admin.cgi` lives on the base port — so the user enters one port, `4192`, and
both paths land where they should.

### 4.4 The stream carried only whatever sat on Track 1

**Symptom.** On air, listeners heard the microphone and nothing else — no
desktop audio. Byte rate, frame count and every log line were healthy; the
stream was simply missing a source.

**Cause.** `startOutput()` passed a literal `0` as the `mixer_idx` argument of
`obs_audio_encoder_create()`, so the plugin always encoded OBS audio track 1,
with no UI for it and nothing in the log to say so. On the diagnosing machine
the mic was the only source assigned to track 1; desktop audio was on track 2.
Nothing was broken — the plugin was faithfully streaming an almost-empty mix.

**Fix.** An **Audio track** selector (1–6) in the settings dialog, persisted as
the 0-based key `mixer_index`, clamped to `[0, MAX_AUDIO_MIXES)` on load.
Because `mixer_idx` is taken by value at encoder creation, changing it while
live reconnects through the existing `pendingRestart` + `stopOutput()` path.

**The diagnostic matters more than the selector.** Knowing *which* track to
pick requires knowing what is on each one, and a source's `mixers` bitmask
alone does not answer that: libobs also requires the source to be active,
unmuted and not monitor-only (`obs-audio.c:596`, `:606`;
`obs-source.c:1650`). The dock therefore enumerates sources once a second and
applies all four tests, showing the contributing names in the dialog and a
standing warning when the selected track is empty. Polling rather than signal
wiring: `audio_mixers`, `mute` and `audio_monitoring` are per-source signals
with no global equivalent, while lifetime and scene membership arrive on the
core handler, so one enumeration replaces per-source handler bookkeeping
across libobs threads.

**Measured**, streaming into a local sink at 128 kbps with a 440 Hz tone
playing into the desktop-audio source:

```
track 2 (macOS Screen Capture)  439,296 B / 27.46 s   mean_volume -12.1 dB
track 4 (nothing assigned)      366,720 B / 22.92 s   mean_volume -91.0 dB
```

Both files are the full size for their duration (~16,000 B/s) and both start
`fffb9464`, so the encoder path is identical — only the mix content differs.
`-91.0 dB` is digital silence. A *small* file would have meant a broken
encoder; a full-size silent one is exactly the failure this bug produced.

The per-source breakdown written at connect time, matching the machine's real
routing:

```
[obs-icecast] streaming OBS audio track 4
[obs-icecast] track 4: 'Mic/Aux' not on this track
[obs-icecast] track 4: 'macOS Screen Capture' not on this track
[obs-icecast] track 4: 'Video Capture Device' not on this track
[obs-icecast] track 4: 'macOS Screen Capture 2' not in the active scene
[obs-icecast] track 4 has no audio sources; the stream will be silent
```

`macOS Screen Capture 2` names all six tracks in its mask and still reaches
none of them, because it lives in a scene that is not on program — the
measurement that justifies the `obs_source_active` test.

**Why it hid.** Every layer below the mix was correct, and the one number that
would have exposed it — how loud the received audio is — is not something a
byte counter reports. §4.1 taught that a handshake proves nothing; this one
adds that a *byte count* proves nothing either. Decode the audio.

**Follow-up: "same as OBS stream".** Picking a track by hand still leaves the
radio and the video platform free to drift apart, so the default became a
sentinel (`mixer_index = -1`) that resolves to whichever mix OBS's own stream
output encodes. That is knowable exactly, not guessable:

| Output mode | Stream mixer index | Source |
|---|---|---|
| Simple | `0` — always Track 1, hardcoded | `SimpleOutput.cpp:200,202` |
| Advanced | `AdvOut/TrackIndex - 1` | `AdvancedOutput.cpp:184` |
| Streaming already running | `obs_encoder_get_mixer_index()` of the output's audio encoder 0 | authoritative, so tried first |

Nothing forces source masks onto track 1 in Simple mode — the only writer of
`obs_source_set_audio_mixers` in the frontend is the Advanced Audio Properties
dialog (`OBSAdvAudioCtrl.cpp:579`) — so "Simple mode streams everything" is
false. On this machine Simple mode meant Kick was getting Track 1, and Track 1
held one muted mic: `[obs-icecast] track 1: 'Mic/Aux' muted`. The video
platform was as silent as the radio.

**Two traps found building it.** First, `obs_frontend_get_streaming_output()`
is *not* safe during `obs_module_post_load`: the frontend API null-guards the
callbacks pointer but the callback body dereferences `main->outputHandler`
unconditionally (`OBSStudioAPI.cpp:402`), which is still null then. Calling it
from the dock constructor killed OBS at startup with `EXC_BAD_ACCESS`
`KERN_INVALID_ADDRESS at 0x38` and no log line — the resolver now returns 0
until `OBS_FRONTEND_EVENT_FINISHED_LOADING`. Second, because the mixer index
is create-time, *following* a moving target means reconnecting when it moves;
the 1 Hz poll compares the resolved index against the one the live encoder was
built with and restarts through the existing path.

**Measured**, one uninterrupted "same as OBS stream" session into a local
sink, with OBS switched from Simple to Advanced/Track 2 mid-broadcast:

```
21:47:39 OBS stream track moved 1 -> 2; reconnecting
conn1 (followed track 1, muted mic)      1,517,184 B   mean_volume -91.0 dB
conn2 (followed track 2, tone playing)   1,014,144 B   mean_volume -15.6 dB
21:49:51 OBS stream track moved 2 -> 1; reconnecting
```

Merging tracks was considered and rejected: `obs_audio_encoder_create` takes
one mixer index and libobs exposes no summed-mix encoder, so it would mean
pulling raw mixes through `obs_add_raw_audio_callback` and driving LAME
directly — replacing the whole encoder contract to reimplement what a track
already is. A track *is* a mix; two sources on one track is the supported
answer, and it keeps the radio matching the video platform instead of
diverging from it.

**Lesson for all four bugs.** None is visible from the UI, the log's happy
path, or a code read. One needed byte counting at the far end of the socket,
one a diff against a known-good shutdown log, one a port-by-port handshake
probe, one a volume measurement of the decoded result. Verify the ends, not
the middle.

---

## 5. Build and ABI constraints

- **FFmpeg major must match.** The plugin compiles against Homebrew headers but
  links `@rpath/libavcodec.dylib` out of `OBS.app`. If the majors diverge,
  `AVCodecContext`/`AVFrame` offsets disagree and memory is silently corrupted.
  `CMakeLists.txt` asserts this at configure time and fails with instructions.
  Both sides are **62** today (OBS bundles libavcodec 62.28.102 / libavutil
  60.26.102 — FFmpeg 8).
- **LAME is already inside OBS.** OBS's `libavcodec.dylib` is built
  `--enable-libmp3lame` with LAME statically linked (zero external `lame_*`
  symbols), so `avcodec_find_encoder_by_name("libmp3lame")` resolves at
  runtime and the plugin ships no encoder of its own.
- **arm64 only.** `libobs` and `obs-frontend-api.dylib` in OBS.app are
  arm64-only (the bundled FFmpeg and Qt are universal). A universal build
  cannot link them.
- **Deployment target is 13.0, not 11.0.** Measured with `vtool`: OBS.app
  declares `LSMinimumSystemVersion 12.0` and `libobs` / `obs-frontend-api` are
  `minos 12.0`, but the bundled **QtCore/QtGui/QtWidgets are `minos 13.0`**.
  Targeting anything lower only produces `built for newer version 13.0` linker
  warnings and a bundle that still cannot load Qt below 13. `Info.plist.in`
  now inherits `${CMAKE_OSX_DEPLOYMENT_TARGET}` so the two can never drift.
- **`CMAKE_OSX_DEPLOYMENT_TARGET` and `CMAKE_OSX_ARCHITECTURES` must be set
  before `project()`.** `project()` initialises those cache entries and
  configures the toolchain; a later `set(... CACHE ...)` is a silent no-op. Set
  after `project()`, the build inherited the host SDK and stamped `minos 26.0`,
  which would refuse to load on any older Mac.
- **rpath must be relative.** The default baked an absolute
  `/Applications/OBS.app/Contents/Frameworks`. Now
  `@executable_path/../Frameworks`, matching OBS's own plugins.
- **Qt linkage.** Homebrew supplies headers and `moc` only; the libraries
  linked are OBS's own frameworks, which all carry `@rpath/…` install names
  (`otool -D`). Linking Homebrew Qt instead would bake `/opt/homebrew` paths
  into the bundle and break it on any machine without Homebrew. Homebrew Qt is
  6.11.1, an exact match for OBS's bundled Qt — normally the blocker for
  plugin docks, and absent here.
- **simde is required and is not in the release tarball.** On arm64
  `libobs/util/sse-intrin.h` includes `<simde/x86/sse2.h>`. simde is a git
  submodule of the OBS repo, so the GitHub *release tarball* CMake fetches does
  not contain it. `brew install simde` supplies it; CMake resolves the prefix
  and fails with that instruction if missing.
- **`libc++` is an expected new dependency.** Adding the C++ dock introduces
  `/usr/lib/libc++.1.dylib`. That is a system library, present everywhere,
  alongside `/usr/lib/libSystem.B.dylib`. The thing to watch for is
  `/opt/homebrew` — there must be zero such references.

Final binary, verified:

```
arch     : arm64
minos    : 13.0
rpath    : @executable_path/../Frameworks
homebrew : 0 references
codesign : adhoc, Info.plist bound (no "not bound")
```

---

## 6. OBS 32.2.1 API notes

Taken from the real headers at tag `32.2.1`, because several of these changed.

- **The frontend header moved.** `UI/obs-frontend-api/obs-frontend-api.h` is
  gone at 32.2.1; it is `frontend/api/obs-frontend-api.h`. CMake locates it
  with a `GLOB_RECURSE` rather than hardcoding either path, so a future move
  cannot silently break the include.
- **`obs_frontend_add_dock()` (the legacy `void *` form) is absent** from the
  32.2.1 header — removed, not deprecated.
  `obs_frontend_add_dock_by_id(id, title, widget)` is the replacement and is
  the only variant that also creates a Docks-menu entry. It takes a
  **`QWidget*`**, not a `QDockWidget*` (the header says so verbatim), and it
  does **not** take ownership.
- **Register the dock from `obs_module_post_load()`**, not `obs_module_load()`.
  The latter races the main window's construction. OBS's own
  `plugins/decklink-output-ui/decklink-ui-main.cpp` does exactly this.
- **`obs_data_save_json_safe` takes four arguments** — `(data, file, temp_ext,
  backup_ext)`.
- **`obs_module_config_path` is a macro** expanding to
  `obs_module_get_config_path(obs_current_module(), file)`, so it only compiles
  inside the module's own translation units. It does **not** create the
  directory — `os_mkdirs()` first or the save silently fails.
- **Threading.** Calling `obs_output_start`/`obs_output_stop` from a Qt slot is
  safe and is what OBS's own UI does. The hazard is the reverse: output signals
  (`"void stop(ptr output, int code)"` etc., declared in
  `libobs/obs-output.c` `output_signals[]`) fire on **libobs threads** and must
  not touch widgets. They are marshalled with
  `QMetaObject::invokeMethod(..., Qt::QueuedConnection)`.
- **Teardown must happen on `OBS_FRONTEND_EVENT_EXIT`, not in
  `obs_module_unload`.** The frontend — including the dock widget and the
  callback list — is already destroyed by the time a module is unloaded.
  Calling `obs_frontend_remove_dock()` there logs `with no callbacks!` and
  deleting the widget double-frees. See §4.2.

---

## 7. Verification log

Run on 2026-07-26 against OBS Studio 32.2.1 on macOS (Apple Silicon).

| # | Check | Result |
|---|---|---|
| 1 | Build attributes portable | **pass** — arm64, minos 13.0, relative rpath, 0 Homebrew refs, Info.plist bound |
| 2 | New code present in binary | **pass** — `SOURCE`, `Authorization`, `ice-audio-info`, `admin/metadata`, `radioco_dock` all found |
| 3 | Plugin loads, dock registers | **pass** — `[obs-icecast] plugin loaded (version 1.0.0)`, `Radio.co dock registered`, `icecast_mp3 (MP3 Encoder (LAME))`, no `incompatible` |
| 3b | Dock renders correctly | **pass** — all fields present with correct defaults (`source`, `/`, port 80, 128 kbps); **Apply Name** and **Update** correctly disabled while idle |
| 4 | Handshake + metadata bytes | **pass** — see §1.1 and §1.3; both protocol branches produce correct bytes, auth header byte-identical to the live-proven value |
| 4b | UTF-8 percent-encoding | **pass** — exact round-trip, uppercase hex, `%20` not `+` |
| 5 | Audio actually reaches the server | **initially FAILED — 0 bytes.** Root cause and fix in §4. **Pass after fix**: 254,976 bytes / 664 frames / 128 kbps / 48 kHz |
| 6 | Metadata during a live stream | **pass** — `[icy] metadata updated: Güneş - Kayıp Şarkı`, server received one `song=` parameter and no `artist=`/`title=` |
| 7 | Clean start/stop cycle | **pass** — `streaming started` → `streaming stopped`, `obs_output_active` false at release, no leaked socket |
| 8 | Clean cutover from the Lua script | **pass** — `tools/shoutcast-control.lua` deleted and its registration removed from the scene collection; no `[Lua: …]` lines remain |
| 9 | Audio still flows after the teardown fix | **pass** — 254,592 bytes / 663 frames / 128 kbps / 48 kHz, no regression |
| 10 | Graceful quit is clean | **pass** — `[obs-icecast] plugin unloaded` then `Number of memory leaks: 0`, full profiler summary printed, no `remove_dock with no callbacks`. Before the §4.2 fix the log stopped dead at that warning. |
| 11 | Redistributable round-trips | **pass** — zip extracts, `codesign --verify` reports *valid on disk* and *satisfies its Designated Requirement*, attributes unchanged |
| 12 | Endpoint comparison | **pass** — `.dj.radio.co` accepted 135,168 B (= `SO_SNDBUF`) and stalled even at a 75 s timeout; `maple.radio.co:4193` took 640,557 B over 40 s with no stall |
| 13 | **Live on air through the plugin** | **pass** — `source.type` `automated` → **`live` in 7 s**, held ~45 s, `[icy] connected to maple.radio.co:4192 (source port 4193, 128 kbps)`, **zero** `send failed`, clean return to `automated` |
| 14 | Metadata on air | **pass** — `OBS Plugin Live Test` appeared as `current_track.title` while live |
| 15 | Selected track determines the audio | **pass** — track 2 (tone into desktop capture) `mean_volume -12.1 dB`, track 4 (unassigned) `-91.0 dB`; both full size for their duration, both starting `fffb9464` |
| 16 | Track scan matches real routing | **pass** — connect-time log named every source with the reason it was in or out; `macOS Screen Capture 2`, masked for all six tracks but parked off program, logged `not in the active scene` on each |
| 17 | Diagnostic follows OBS live | **pass** — muting the source, then hiding it, each flipped the dock to `⚠ Track 2 has no audio` within ~1 s with the settings dialog closed; both reversed on undo, and `Idle` in the status label was never overwritten |
| 18 | Track switch on a live feed | **pass** — switching track 4 → 2 while live reconnected: sink logged `conn1 closed bytes=522240` then `accepted conn2`, dock timer reset and returned to `● Live` |
| 19 | Empty track does not block connect | **pass** — connecting on track 4 logged `track 4 has no audio sources; the stream will be silent` and streamed 366,720 B of silence rather than refusing |
| 20 | **Quitting OBS while live** | **pass** — `OBS → Quit` with a feed running ended with the full profiler summary and `Number of memory leaks: 0` |
| 21 | "Same as OBS stream" resolves correctly | **pass** — Simple mode → `OBS streams track 1.` in the dialog and `streaming OBS audio track 1 (same as OBS stream)` in the log, matching `SimpleOutput.cpp`'s hardcoded mixer 0 |
| 22 | **Following OBS across a live track change** | **pass** — with the radio live, switching OBS to Advanced / Audio Track 2 logged `OBS stream track moved 1 -> 2; reconnecting` and the sink saw `conn1 closed bytes=1517184` then `accepted conn2`; conn1 `-91.0 dB` (muted mic on track 1), conn2 `-15.6 dB` (tone on track 2). Reverting to Simple logged `moved 2 -> 1` |
| 23 | Frontend query is startup-safe | **pass** — before the `frontend_ready` gate, resolving at `obs_module_post_load` crashed OBS (`EXC_BAD_ACCESS ... 0x38` in `obs_stream_mixer_index`); after it, three cold starts loaded cleanly with the dock registered |

Verified live against the production station through the finished plugin:
connecting, going on air, and metadata (checks 13-14). Checks 15-23 were run
against the local sink on 2026-07-26. Still to do on the streaming Mac,
because they need that machine or a second destination: the station-name
reconnect, Kick and Radio.co at once, and the follow-OBS checkbox end to end.

### How to re-run the local end-to-end test

The harness is not shipped in the repo. To reproduce:

1. Run a listener on `127.0.0.1:9099` that accepts the `SOURCE` handshake,
   replies `HTTP/1.0 200 OK\r\n\r\n`, then counts the bytes and MPEG frame
   headers (`0xFF 0xEx`) that follow.
2. Point the dock at `127.0.0.1` / port `9099` / mount `/` and press
   **Connect**.
3. Expect roughly `bitrate_kbps × seconds / 8` KB and a first frame header of
   `fffb…` for 128 kbps 48 kHz.
4. For track-routing work, decode the result:
   `ffmpeg -i cap.mp3 -af volumedetect -f null -`. Around `-91 dB` is digital
   silence; audible content sits well above `-50 dB`.

Counting frames — not merely observing that a connection succeeded — is the
part that catches the §4.1 class of bug; measuring volume is what catches
§4.4, where the byte count is perfect and the audio is empty.

**Write `settings.json` only while OBS is closed.** Its exit handler saves the
dock's in-memory state, so an edit made while OBS is running is discarded at
quit and the next launch comes up on the previous config — pointed at
production.

---

## 8. Titles to radio.co and Kick (1.3.0)

### 8.1 Kick API, as verified on 2026-10-28

Against docs.kick.com (OAuth 2.1, Scopes, Channels pages) and the live
endpoints:

- Authorize: `GET https://id.kick.com/oauth/authorize` with `response_type=code`,
  `client_id`, `redirect_uri`, `scope`, `code_challenge`,
  `code_challenge_method=S256`, `state` (state is required "at the moment").
- Token: `POST https://id.kick.com/oauth/token`, form-encoded. The code
  exchange **and** every refresh require `client_secret` even with PKCE.
  A refresh returns a new access **and** refresh token.
- Title: `PATCH https://api.kick.com/public/v1/channels`, JSON
  `{"stream_title": "…"}` (`minLength` 1), `204 No Content`, user token with
  scope `channel:write`. `GET` on the same path with no parameters returns the
  token owner's channel (`slug`, `stream_title`) with `channel:read`.
- Redirect URI: the docs recommend `localhost`; their frontend rewrites the
  first `127.0.0.1` in the authorize URL.

Measured with an invalid token or client:

| Request | Answer |
|---|---|
| `PATCH /public/v1/channels`, bogus bearer | `401`, `{"message":"Unauthorized"}` |
| `GET /public/v1/channels`, bogus bearer | `401`, `{"message":"Unauthorized"}` |
| refresh with bogus client and token | `401`, `error_description` "The provided authorization grant … is invalid, expired, revoked …" |
| any request with the abort flag already set | no HTTP answer, `cancelled` within the first progress tick |

So a refusal of the refresh token is a `401`, not the `400` OAuth suggests;
the plugin treats any non-5xx refresh failure as "sign in again".

With the station's real app and a radyozu sign-in (Selim's Mac, channel
offline): the code exchange succeeded, two `PATCH`es returned `204`, and the
creator dashboard then showed the second title. `GET /public/v1/channels`
returned an **empty `stream_title` both before and after** — it reports the
live stream's title only. An offline `PATCH` is therefore not lost; it is the
title the next stream starts with.

**`<` in a title (December 2026, studio logs).** `<developer log/>` got `500
Internal server error` on 4 of 4 `PATCH`es (15 and 22 December);
`developer log/>` got `204` on 4 of 4. No other title in those logs failed.
Why Kick fails is not known; a tag-stripping step on their side would fit.
Since 1.5.2 the Kick lane sends U+2039 (`‹`) for `<`; radio.co gets the name
unchanged.

### 8.2 Loopback sign-in listener

A self-test linked against `OBS.app`'s libobs drove `kick_auth_*` directly:

| Case | Result |
|---|---|
| Authorize URL | `client_id`, `redirect_uri`, `scope` URL-encoded; `code_challenge` = base64url(SHA-256(verifier)), verifier 43 chars |
| `GET /favicon.ico` over IPv6 `localhost` | `404`, listener keeps waiting |
| `GET /callback?code=abc%2Bdef&state=<ours>` over IPv4 | `200` page, code returned decoded as `abc+def` |
| wrong `state` | error "did not match this request", no code |
| `error=access_denied` with our state | error "Kick did not grant access (access_denied)" |
| second listener on the same port | "Port 51934 is busy (Address already in use)" before any browser opens |
| a connection that sends nothing, then a real callback | real callback served after the 5 s receive timeout (4.7 s measured) |
| keychain set, update, get, has, delete | round-trips UTF-8, `has` false after delete |

### 8.3 Title retries against the local sink

OBS 32.2.1 on the development Mac, plugin 1.3.0, a fake Icecast server on
`127.0.0.1:9099` whose `/admin/metadata` answer was scripted per run. Connect
and Disconnect via the plugin's hotkeys over obs-websocket:

| Run | Server | Observed |
|---|---|---|
| fail twice, then OK | `500`, `500`, `200` | title sent 15.0 s after `streaming started`; retries logged `1/3 in 5 s`, `2/3 in 10 s`; third attempt `[icy] metadata updated` — sink timestamps 41, 46, 56 s |
| always `500` | four `500`s | attempts at +0, +5, +15, +35 s, then `radio.co title failed: Metadata update rejected (HTTP 500)`; audio unaffected (1,105,920 B on the previous connection) |
| close without answering | no response | `No response to metadata update` → retry; Disconnect during the 5 s wait → `radio.co title not sent: off air`, no further request |
| quit OBS during a retry wait | — | OBS gone 1.5 s after the quit, `plugin unloaded`, `Number of memory leaks: 0` |

---

## 9. Disconnect while connecting, Stream Deck filter keys (1.4.0)

### 9.1 Why a Disconnect during the handshake was lost

Studio iMac, 28.10.2026 (1.3.0): `18:07:56.605 hotkey: connect (connecting)`,
`18:07:56.921 hotkey: disconnect (disconnecting)`, `18:07:56.962 [icy]
connected … [icecast] streaming started`, and the station stayed on air until
18:10:20.

libobs 32.2.1 `obs_output_stop` (`libobs/obs-output.c:530`) returns at once
unless the output is `active` or `reconnecting`. `active` turns true only in
`obs_output_begin_data_capture`, which this plugin calls from its connect
thread after the handshake. So between Connect and the server's answer,
`obs_output_stop` was a no-op: `icecast_stop` never ran, the stop flag was
never set, and the connect went live.

`obs_output_force_stop` has no such check: it calls the output's `stop`
callback, and `obs_output_end_data_capture` on a never-active output emits
`stop` with code 0 (`obs-output.c:2875`), so the dock sees a normal stop. The
dock now uses it for an output that is not yet active.

`icecast_stop` joins the connect thread, so the connect itself had to become
interruptible, or the join would block the UI thread for the whole connect (the
OS default for a blocking `connect()` to a silent host is over a minute). The
TCP connect now runs non-blocking, and both it and the wait for the server's
handshake answer poll in 100 ms slices that check the stop flag, with a 10 s
limit each. Name resolution (`getaddrinfo`) is still blocking.

The same path had a use-after-free: `obs_output_destroy` stops only `active`
outputs (`obs-output.c:298`), so quitting OBS during a connect freed the
output's data while the connect thread still used it. `icecast_destroy` now
sets the stop flag and joins the thread.

A disconnect logs `[icecast] streaming stopped` twice, in 1.4.0 and in every
earlier log checked back to 07.09.2026: libobs calls `stop` again from
`obs_output_destroy` while the end-of-capture thread has not yet cleared
`active`. Harmless.

### 9.2 `icy_connect` harness

Linked against `OBS.app`'s libobs; the abort flag set from a second thread:

| Target | Abort | Result |
|---|---|---|
| local sink, answers | — | connected in 0.00 s |
| local sink, accepts but never answers | after 300 ms | `Connect cancelled` after 0.30 s |
| local sink, never answers | — | `No response from server …` after 10.10 s |
| `127.0.0.1:9` (closed) | — | `Connection refused` after 0.00 s |
| `192.0.2.1:8000` (no route answers) | after 300 ms | `Connect cancelled` after 0.31 s |
| `192.0.2.1:8000` | — | `Operation timed out` after 10.11 s |
| `icy_update_metadata` to the sink | — | `0` |

### 9.3 Filter keys

- `obs_source_set_enabled` (`libobs/obs-source.c:5008`) emits `enable` on
  every call, also when the state does not change, so a key fires on every
  toggle and on an "on" press of an already enabled filter.
- Loading a collection calls `obs_source_set_enabled` with the saved state
  (`libobs/obs.c:2324`) before the filter is added to its source. Keys are
  bound only after `FINISHED_LOADING` / `SCENE_COLLECTION_CHANGED` and
  released on `SCENE_COLLECTION_CHANGING` / `SCENE_COLLECTION_CLEANUP`.
  `OBSBasic::LoadData` clears the scene (and sends `CLEANUP`) before every
  load, and on quit `CLEANUP` comes before `EXIT`.
- Filters loaded from a collection are private (`obs_load_source_type(…,
  true)`), and `obs_source_set_name` emits the global `source_rename` only for
  public sources, so a renamed filter is not announced. The dock re-checks the
  binding by name every second instead.

### 9.4 Real-app results

OBS 32.2.1 on the development Mac, the local sink, keys toggled with
obs-websocket `SetSourceFilterEnabled` (the call the Elgato plugin makes):

| Run | Observed |
|---|---|
| no key source | `radio keys: no source "Stream Deck Tuşları"; hotkeys only` |
| source, then each filter created live | log follows: no filter → `bound: Radyo Başlat` → `bound: Radyo Başlat, Radyo Durdur`; creating them pressed nothing |
| Başlat off, on; Durdur off, on | connect; `already connected, ignored`; disconnect; `not connected, ignored` |
| Başlat, then Durdur 400 ms later, sink answering after 3 s | `cancelling the connect`, `[icecast] connect cancelled` 5 ms later, never live |
| hotkeys 316 ms apart (the 18:07 timing), same sink | cancelled 87 ms after the Disconnect, never live |
| sink that never answers, Disconnect after 2 s | cancelled after 18 ms |
| filter renamed away and back, filter removed and re-added, source renamed away and back | rebound within 1 s each time, logged |
| switch to an empty collection and back | `no source`, then `bound` again; the load pressed nothing |
| sink killed while live, Disconnect during the reconnect wait | reconnect attempts logged, then stopped |
| sink killed while live, restarted after 2.5 s | reconnected, streaming again |
| quit OBS during a connect that never gets an answer | `connect cancelled`, OBS gone 0.8 s after the quit, `Number of memory leaks: 0` |

