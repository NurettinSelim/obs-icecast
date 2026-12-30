# obs-icecast

An OBS Studio plugin that streams **audio-only MP3** to Icecast / Liquidsoap
and SHOUTcast v1 servers, with a native **Radio.co** dock for connecting,
updating the now-playing line, and setting the station name. The same
now-playing line can also set the **Kick** stream title.

OBS cannot do this on its own: its Custom Output (FFmpeg) creates a video
stream whenever the container has a default video codec — and the `mp3`
muxer's is `png`, so it would PNG-encode the whole canvas — while FFmpeg's
`icecast://` protocol refuses the bare `/` mount that Liquidsoap harbors such
as Radio.co use. See [`docs/FINDINGS.md`](docs/FINDINGS.md) for the evidence.

This replaces [butt](https://danielnoethen.de/butt/) for a station that also
streams video, letting one OBS instance drive both an audio broadcast and a
video platform at the same time.

---

## Requirements

| | |
|---|---|
| macOS | 13.0 or newer |
| Hardware | Apple Silicon (arm64) |
| OBS Studio | 32.2.x or 33.0.x — must bundle libavcodec major **62** |

macOS 13 is the floor because OBS's own bundled Qt frameworks are built for it,
not an arbitrary choice. The plugin ships no FFmpeg or LAME of its own; it uses
the copies already inside `OBS.app`, which is why the OBS major matters.

---

## Install

```bash
mkdir -p ~/Library/Application\ Support/obs-studio/plugins

unzip -o ~/Downloads/obs-icecast-1.5.2-arm64.zip \
      -d ~/Library/Application\ Support/obs-studio/plugins/

xattr -dr com.apple.quarantine \
      ~/Library/Application\ Support/obs-studio/plugins/obs-icecast.plugin
```

Then relaunch OBS.

**The `xattr` step is not optional.** Anything that arrives by browser,
AirDrop, or email is quarantined, and Gatekeeper silently blocks an
ad-hoc-signed plugin until the flag is cleared. A plugin that "doesn't show up"
is almost always this.

---

## Usage

Open **View → Docks → Radio.co**.

The dock is two rows: the **Stream name** field with **Update**, then
**Connect**, the status line, the short title line (`radio.co ✓ · Kick ✓`) and
the **gear button**. Everything that is set once per station sits behind the
gear, which opens **Radio.co Settings** — since 1.5.0 that includes the
**Connect with OBS "Start Streaming"** checkbox and, once Kick is connected,
**Also set the Kick title** in the Kick group. A warning row appears under
the dock only when nothing is on air on the selected track:

| Field | Notes |
|---|---|
| Protocol | `SHOUTcast v1 (legacy ICY)` for Radio.co; `Icecast (HTTP SOURCE)` for a normal Icecast server |
| Server | Ingest hostname, e.g. `maple.radio.co` |
| Port | The port your host lists, e.g. `4192`. **SHOUTcast v1 streams on port + 1** — the plugin adds it, so enter the number as given |
| Username | `source` (Icecast only; ignored by SHOUTcast v1) |
| Mount | `/` (Icecast only; ignored by SHOUTcast v1) |
| Password | The broadcast password from your dashboard. SHOUTcast v1 wants the short token; Icecast wants the long base64 blob |
| Station name | Sent as `ice-name` when connecting |
| Bitrate | 64 – 320 kbps |
| Reconnect attempts | Failed reconnects before stopping; **20** by default, or **Off** to disable |
| Reconnect delay | Initial delay between attempts, **1 s** by default; changes take effect on the next connect |
| Audio track | Which OBS audio track feeds the stream: **Same as OBS stream** (the default) or a fixed Track 1–6. See the **Audio track** notes below |
| Connect with OBS "Start Streaming" | See **Running alongside a video stream** below |
| Kick title | Client ID, Client secret, the Redirect URL to register, and **Connect Kick**. See **Kick title** below |

That dialog has no OK: every field is saved the moment you change it, and
**Close** only puts the window away.

Press **Connect**. The color-coded status line shows `Idle`, `Connecting…`,
`Reconnecting…`, `● Live hh:mm:ss`, or the server's error text. Settings
persist across restarts; auto-reconnect defaults to 20 attempts at 1 s.

**Stream name** is the now-playing line, a single free-text field. Type the
whole line, press **Update**, and it reaches listeners in roughly 15–20 seconds
without interrupting audio, appearing exactly as typed. There is deliberately
no artist/title split: the server would rejoin the pair as `"artist - title"`
and reformat what you wrote.

The field is also sent on its own **15 seconds after every connect and
reconnect**, so typing the show name before going live is enough. Sooner
would be lost: Radio.co accepts a title only once it has switched to the live
source, and answers `200` to one sent before that without applying it. Every
press of **Update** sends again, even an unchanged title.

The **title line** next to the status shows what happened to the last title on
each destination — `radio.co ✓ · Kick ✓`, the times in its tooltip — with the server's
reason in its tooltip and in the OBS log. A title that gets no answer
(network down, server error) is retried after 5, 10 and 20 seconds, then shown
in red as `✗ not set`; one the server refuses outright is shown at once. A
newer title replaces one still waiting to be retried. Audio is never affected:
titles travel on their own short-lived connections and threads.

**Station name** (in the settings dialog) is editable at any time, but it
travels in the connection handshake and cannot be changed on a live
connection. Editing it while connected enables **Apply Name**, which reconnects
to apply it — a brief dropout. When not connected it is simply picked up on the
next Connect. If a dropout is unacceptable, change the name in the Radio.co
dashboard instead; that is what listeners actually see.

**Audio track** decides what listeners actually hear. OBS mixes each source
into up to six numbered tracks, assigned per source under *Edit → Advanced
Audio Properties*, and this plugin encodes exactly one of them. If your mic
sits on Track 1 and your desktop audio on Track 2, then Track 1 streams the
mic alone — the usual cause of "the stream is missing the computer sound".

**Same as OBS stream** is the default and the setting to leave alone. It
encodes whatever mix OBS's own streaming output uses, so the radio always
carries exactly what the video platform carries. Nothing to keep in sync, and
it stays right on a second machine whose routing differs. In Simple output
mode that is always Track 1; in Advanced it is *Settings → Output →
Streaming → Audio Track*. Change it there and the radio follows within a
second, reconnecting to pick up the new mix:

```
[obs-icecast] OBS stream track moved 1 -> 2; reconnecting
[obs-icecast] streaming OBS audio track 2 (same as OBS stream)
```

Pick a fixed **Track N** instead only when the radio should carry something
*different* from the video stream — a separate music bed, or the mic without
game audio.

**To merge sources, put them on the same track — there is no track-summing
here, and none is needed.** A track already *is* a mix: libobs sums every
source assigned to it. Tick both Track 1 for the mic and Track 1 for desktop
audio in Advanced Audio Properties and Track 1 carries both, for the radio and
the video platform alike. (libobs offers no way to encode a sum of two
*tracks*: `obs_audio_encoder_create` takes a single mixer index. Summing them
in the plugin would also defeat the point, since the result would no longer
match what the video platform hears.)

"Sums" is literal. Each audio tick (1024 frames, ~21 ms at 48 kHz) libobs
copies a source's samples into the buffer of every track its mask names, then
adds them together with `*(mix++) += *(aud++);` (`obs-audio.c:90`) — plain
float addition, no bus, no auto-gain — and clamps the result to −1.0…+1.0
**after** summing (`audio-io.c:132`). So two sources on one track can clip a
track that neither would clip alone: pull the mic and desktop faders down a
few dB when you merge them, and watch the mixer meter rather than trusting
that "it was fine before".

**The multi-select checkboxes in OBS's Output settings are Recording, not
Streaming.** *Settings → Output* shows `Audio Track ☑1 ☑2 ☑3 ☐4 ☐5 ☐6` under
**Recording** — that is `SimpleOutput/RecTracks`, a bitmask. Streaming has no
such control in Simple mode (it is hardcoded to Track 1) and offers single-
choice radio buttons in Advanced.

Even the recording checkboxes do **not** merge anything: each ticked track is
written to the file as a *separate* audio stream
(`obs_output_set_audio_encoder(fileOutput, audioTrack[i], idx++)`), which is
what an MKV can hold and a live stream cannot. A broadcast — Kick's RTMP or
this plugin's MP3 — carries exactly one audio stream, so it gets exactly one
mix. That is the whole reason merging has to happen at the track level.

The settings dialog lists what is on the resolved track right under the combo
(`OBS streams track 2. On air: Mic/Aux, macOS Screen Capture`), and the dock
shows a standing warning whenever that track carries nothing:

```
⚠ Track 1 has no audio — this stream is silent.
```

Both refresh about once a second, so they follow changes you make in OBS —
re-assigning a track, muting a source, hiding it, or switching scenes — with
no need to reopen anything. A source is counted only when it is assigned to
the track, in the active scene, unmuted, and not set to *Monitor Only*; those
are the same four conditions libobs applies when it builds the mix. The list
reports routing, not signal, so a source that is connected but silent still
shows as on air.

Changing the track while live reconnects — the mixer index is fixed when the
encoder is created — so it costs the same brief dropout as **Apply Name**.

Connecting on an empty track is allowed, not blocked: sources can be added
after you go live. The OBS log records the full breakdown at connect time:

```
[obs-icecast] streaming OBS audio track 2 (same as OBS stream)
[obs-icecast] track 2: 'Mic/Aux' not on this track
[obs-icecast] track 2: 'macOS Screen Capture' -> on air
[obs-icecast] track 2: 'macOS Screen Capture 2' not in the active scene
```

**Connect with OBS "Start Streaming"** (off by default) ties the audio feed to
OBS's own stream button, so one click goes live on both the video platform and
the radio. A feed you connected manually is never torn down by stopping the
video stream.

---

## Running alongside a video stream

Radio.co runs as its own output on the dock. The video platform (Kick,
Twitch, YouTube…) goes in **Settings → Stream** and is driven by OBS's
**Start Streaming** button.

The built-in Stream output, the built-in Recording output, and this plugin's
output are three independent outputs and run concurrently. Radio.co cannot be
put in the Settings → Stream slot — that slot holds exactly one service, and
it is not an audio-only one.

---

## Setting the Stream name from another plugin

Other OBS plugins can set the Stream name through a global procedure (since
1.5.0). It does what typing the name and pressing **Update** does: the name is
saved, sent to Radio.co when connected (and 15 s after the next connect
otherwise), and to Kick when **Also set the Kick title** is on. An unchanged
name is ignored.

```c
calldata_t cd;
calldata_init(&cd);
calldata_set_string(&cd, "name", "Show name");
calldata_set_string(&cd, "from", "my-plugin"); /* only for the log */
proc_handler_call(obs_get_proc_handler(), "radioco_set_stream_name", &cd);
bool ok = calldata_bool(&cd, "ok"); /* false: the dock does not exist */
calldata_free(&cd);
```

`proc_handler_call` returns false when obs-icecast is older than 1.5.0 or not
loaded. The log shows `[obs-icecast] stream name set by my-plugin: …`.

## Hotkeys

**Settings → Hotkeys** lists **Radio.co: Connect** and **Radio.co: Disconnect**
(since 1.2.0), so a Stream Deck "Hotkey" button or a keyboard shortcut can
start and stop the broadcast without the dock.

- They are two keys, not a toggle. Pressing Connect while connected, or
  Disconnect while idle, does nothing, so a second press from someone unsure
  whether the first one landed cannot take the station off air.
- A hotkey connect counts as manual, exactly like the Connect button: with
  "Connect with OBS Start Streaming" ticked, stopping the video stream still
  leaves it on air.
- OBS persists only its own frontend hotkeys (in the profile's `basic.ini`),
  so these bindings live in this plugin's `settings.json` as
  `hotkey_connect` / `hotkey_disconnect`, in libobs's binding format, for
  example `[{"key": "OBS_KEY_1", "control": true, "alt": true, "command": true,
  "shift": true}]`. They are written on OBS exit and on every dock change, so a
  binding set in Settings → Hotkeys is lost if OBS crashes before either.
- Disconnect also cancels a connect still in progress (since 1.4.0); before,
  libobs ignored it and the station went live anyway.
- Every press is logged: `[obs-icecast] hotkey: connect (connecting)`, and at
  startup `[obs-icecast] hotkeys loaded: connect 1, disconnect 1 binding(s)`.
- A hotkey is a keystroke, so a text field with keyboard focus (a chat dock,
  the Stream name field) takes it and OBS never sees it. Filter keys (below)
  do not have that problem.

---

## Stream Deck filter keys

Since 1.4.0 the plugin also listens to two filters on a source named
**Stream Deck Tuşları**:

| Filter | Does |
|---|---|
| **Radyo Başlat** | the same as Radio.co: Connect |
| **Radyo Durdur** | the same as Radio.co: Disconnect |

A Stream Deck button with the Elgato OBS plugin's **Filter** action toggles the
filter. Every toggle is a press, on or off, so the filter's current state does
not matter. Unlike a hotkey this works whatever has keyboard focus.

Setup: add any source (a 2×2 color source works), name it exactly
`Stream Deck Tuşları`, hide it in a scene, and give it two filters of any kind
(Color Correction is fine) named exactly `Radyo Başlat` and `Radyo Durdur`.
Point each button's Filter action at that source and filter.

- Names are matched exactly and checked every second, so filters added,
  renamed or removed while OBS runs are picked up without a restart.
- The log says what is bound whenever it changes:
  `[obs-icecast] radio keys bound: Radyo Başlat, Radyo Durdur`, or
  `radio keys: no source "Stream Deck Tuşları"; hotkeys only`.
- Each press is logged like a hotkey, e.g.
  `[obs-icecast] key Radyo Durdur: disconnect (cancelling the connect)`.
- Clicking a key filter's eye icon in OBS is a press too.
- Loading a scene collection restores the filters' saved states without
  pressing anything.

---

## Kick title

With a Kick account connected, **Update** sends the stream name to Kick as
the stream title as well, and it is sent once more whenever OBS **Start
Streaming** begins (Kick accepts a title live or offline). Untick **Also set
the Kick title** to send a line to the radio only.

Kick only lets a channel's own OAuth app change its title, so the setup is a
one-time job per station:

1. On kick.com, signed in as the channel, turn on two-factor authentication,
   then open **Settings → Developer** and create an app. Set its Redirect URL
   to exactly `http://localhost:51934/callback` and, if asked for scopes, allow
   `channel:read` and `channel:write`.
2. In OBS, open the dock's gear → **Kick title**. Paste the **Client ID**, then
   the **Client secret**. The secret is saved to the macOS keychain the moment
   you leave the field and the field is cleared; it never touches
   `settings.json`.
3. Press **Connect Kick**. The browser opens Kick's consent page; sign in as
   the channel and allow access. The browser tab says it can be closed and the
   dialog shows `Connected: <channel>` — check that it names the station's
   channel and not a personal account the browser was signed in to.

The sign-in has to happen on the machine that runs OBS: Kick sends the
browser back to `localhost:51934`, where the plugin is waiting for five
minutes.

After that it maintains itself. The access token is refreshed when it
expires, and the new refresh token Kick issues each time is written back to
the keychain. If Kick stops accepting the refresh token (revoked, or unused
for too long) the title line shows `Kick ✗ sign in again (gear)`: press
**Connect Kick** again. **Disconnect** removes the stored tokens; the client
secret stays.

Each title is read back from Kick after it is set, so the log shows what
viewers see:

```
[obs-icecast] kick: title set: Kahve & Sohbet
[obs-icecast] kick: radyozu now shows: Kahve & Sohbet
```

Kick answers `HTTP 500` to a title that starts like an HTML tag, such as
`<developer log/>`. The plugin sends `‹` instead of `<` to Kick; the radio line
keeps the name as typed.

Offline, Kick's API reports no title at all, but it keeps the one that was
set and uses it for the next stream (the creator dashboard shows it). The log
then says `radyozu is offline; the title is kept for the next stream`.

---

## Build from source

```bash
brew install qt simde

cd obs-icecast
cmake -S . -B build
cmake --build build

codesign --force --sign - --identifier io.github.nurettinselim.obs-icecast \
         --timestamp=none build/obs-icecast.plugin

ditto -c -k --keepParent build/obs-icecast.plugin \
      obs-icecast-1.5.2-arm64.zip
```

`simde` is needed because `libobs`'s SSE-intrinsics header pulls in
`<simde/x86/sse2.h>` on arm64, and simde is a git submodule that the OBS
release tarball does not contain.

Homebrew provides headers and `moc` only — Qt, FFmpeg, libobs and the frontend
API are all linked out of `OBS.app` through `@rpath`, so nothing is vendored
and no Homebrew paths end up in the bundle. `otool -L` on the result should
show only `@rpath/…`, macOS's own `/usr/lib/libcurl.4.dylib` (the same one
`OBS.app` links), the `Security` and `CoreFoundation` frameworks,
`/usr/lib/libc++.1.dylib` and `/usr/lib/libSystem.B.dylib`.

**Delete `build/` whenever the target OBS version changes.** The OBS headers
are fetched once and cached under `build/_deps`, so an incremental reconfigure
keeps using the old ones.

---

## Troubleshooting

| Symptom | Cause |
|---|---|
| Plugin never appears in OBS | Quarantine flag not cleared — re-run the `xattr` command. Failing that, the bundle's minimum macOS is above the host's; check `vtool -show-build` against `sw_vers`. |
| `Invalid username or password` | HTTP 401. Username is `source`; re-copy the broadcast password from the dashboard. |
| `Mount point … not found on server` | HTTP 404 — wrong mount. Radio.co uses the bare `/`; anything else 404s. |
| `Mount point … is already in use` | HTTP 403 — another source (butt, a phone app, another OBS) is still connected. Disconnect it first. |
| Connects, shows `● Live`, then `send failed: Resource temporarily unavailable` after ~20 s | **Wrong endpoint.** The server authenticated you but is not consuming audio, so the socket buffer fills and `send()` times out. Radio.co's `.dj.radio.co` Icecast harbor does exactly this. Switch to SHOUTcast v1 against the host in your dashboard (`maple.radio.co`-style). Details in [`docs/FINDINGS.md`](docs/FINDINGS.md) §3.6. |
| SHOUTcast v1 never completes the handshake | You are on the admin port. SHOUTcast v1 sources connect on **port + 1**; the plugin applies this automatically, so enter the base port (e.g. `4192`), not `4193`. |
| Connects and shows `● Live`, but the station stays `automated` | The stream is arriving but the station is not accepting it: "Live Anytime" is disabled, or no event is scheduled in the dashboard. butt reports the same condition at `src/shoutcast.cpp:189-191`. |
| A Stream Deck Hotkey button does nothing while typing in a dock | The focused text field took the keystroke. Use [filter keys](#stream-deck-filter-keys) instead. |
| A filter key does nothing | Check the log for `radio keys bound: …`. Names must match exactly, including `ş` and `ı`. |
| `[icecast] connect cancelled` in the log | Disconnect was pressed while connecting; nothing went on air. |
| `Failed to connect to …: Operation timed out` | The server did not answer within 10 s (since 1.4.0; before, the OS waited over a minute). Check the server address and the network. |
| Metadata returns `200` but the title never changes | Titles only land while the source is actually live — which makes this a handy liveness check. Confirm `source.type` is `live` first. |
| `radio.co ✗ not set` on the title line | Four attempts got no answer or a server error. The tooltip and the log (`[obs-icecast] radio.co title failed: …`) give the reason; press **Update** once the network is back. |
| `Kick ✗ sign in again (gear)` | Kick no longer accepts the stored sign-in. Gear → **Connect Kick**, sign in as the channel. |
| **Connect Kick** says `Port 51934 is busy` | Another program holds the redirect port. Quit it and retry; the port is fixed because the Kick app's Redirect URL names it. |
| `Kick refused the sign-in (HTTP 401: …)` | Wrong client secret, or the Kick app's Redirect URL is not exactly `http://localhost:51934/callback`. Re-enter the secret and press **Connect Kick** again. |
| `Kick ✗ not set` with `HTTP 400` | Kick rejected the title itself; the log has Kick's message. |
| Build fails with `FFmpeg major mismatch` | Homebrew's FFmpeg major differs from the one in `OBS.app`. Install the matching keg-only formula (OBS 32.2.x needs libavcodec 62 = `ffmpeg@8`), then reconfigure with `PKG_CONFIG_PATH=$(brew --prefix ffmpeg@8)/lib/pkgconfig cmake -S . -B build -U 'LIBAV*' -U 'pkgcfg_lib_*'`. If `brew install` dies on a lock it holds itself, unpack the bottle from `brew fetch ffmpeg@8` instead and point `PKG_CONFIG_PATH` at it after replacing the `@@HOMEBREW_…@@` placeholders in its `.pc` files — only headers are used. |
| Build fails with `simde headers not found` | `brew install simde`. |

Live station status, useful for all of the above:

```bash
curl -s https://public.radio.co/stations/<station-id>/status \
  | python3 -c 'import sys,json; d=json.load(sys.stdin); print(d["source"]["type"], "|", d["current_track"]["title"])'
```

---

## Configuration file

```
~/Library/Application Support/obs-studio/plugin_config/obs-icecast/settings.json
```

Dock settings are written here on every change. **The Radio.co password is
stored in plaintext** — the same exposure butt had in `~/.buttrc`. The Kick
client ID and the connected channel's name are stored here too; neither is
secret.

The Kick client secret and OAuth tokens are **not** in that file. They are
generic passwords in the login keychain under the service
`io.github.nurettinselim.obs-icecast.kick` (accounts `client_secret` and
`tokens`), readable by OBS without a prompt and by any other app only with
permission. To remove them by hand:

```bash
security delete-generic-password -s io.github.nurettinselim.obs-icecast.kick -a tokens
security delete-generic-password -s io.github.nurettinselim.obs-icecast.kick -a client_secret
```

---

## Documentation

[`docs/FINDINGS.md`](docs/FINDINGS.md) — the wire protocol byte for byte, what
was measured against the live endpoint, the approaches that do **not** work and
why, the build/ABI constraints, and the verification log.

[`docs/RELEASING.md`](docs/RELEASING.md) — the maintainer release procedure
for building, verifying, packaging, signing, and publishing a release.

---

## License

GPL-2.0-or-later — see [`LICENSE`](LICENSE).

This plugin links `libobs`, which is GPLv2, so it is licensed to match. The
protocol behaviour was reimplemented from scratch in C after studying
[butt](https://danielnoethen.de/butt/) (also GPLv2) as a reference for what
these servers actually accept; no butt code is included here.
