# Changelog

## 4.2.0

### Ask your DJ to stop the music at bedtime

Try “Stop the bedroom music in 30 minutes” or “Crossfade tracks in the kitchen by five seconds.” HiPhi DJ for Linux and other compatible assistants (MCP) can now check and change these settings in Roon and Lyrion Music Server (LMS) rooms. The player runs the sleep timer, so you can close the DJ app. You can also ask to cancel the timer or turn crossfade off.

- **Roon:** Use the direct connection. Crossfade goes up to 30 seconds and requires write permission to change.
- **Lyrion:** Crossfade goes up to 10 seconds on supported players and applies to the whole sync group. A sleep timer stops and powers off the selected player, which can affect synced rooms.

### Find music you haven’t heard lately

Ask for “jazz albums from the 1970s I haven’t played in 90 days” on direct Roon, or “FLAC tracks I’ve played at most twice” on LMS. Your assistant can see which filters and sorting options each room supports, then play or queue a match. Roon uses your profile’s listening history. LMS shares play statistics across the server and needs them enabled for play counts. If an LMS search is too broad, UHC asks you to narrow it rather than quietly skipping a filter.

### Browse and edit your Roon queue more safely

With a direct Roon connection, browsing large libraries keeps less unused data in memory. You can still queue a result from an earlier page. If Roon stops responding during a queue change, UHC tells your assistant when the change might already have happened. **Check the queue before trying again** so you don’t add a track twice or remove the wrong one.

### Reconnect HiPhi Cloud without starting over

If you removed your bridge, open **Settings → Connect HiPhi Cloud → Reset Cloud pairing…**. Pair again with a fresh enrollment file, then reconnect your Garmin watch. Your local players and settings stay intact. A new pairing tries to connect right away instead of waiting out the old connection’s retry delay. Repeated resets and traffic limits can still delay another attempt.

Settings now distinguishes revoked access from an ordinary outage. If you see **Paired · offline** during an outage, let UHC reconnect. If Cloud rejects the pairing, check the clock on the machine running UHC first.

### Upgrading from 4.1.2

- **Home Assistant:** Update the Unified Hi-Fi Control add-on to 4.2.0. The separate HACS integration hasn’t changed. You don’t need to recreate your entities.
- **QNAP:** Update in place through App Center. If UHC said the service managed a pairing you created in Settings, reload Settings after updating. You can now reset that pairing even after a restart. Don’t uninstall UHC or delete its configuration.
- **Security and reliability:** We updated libraries used by UHC and the optional Node.js bridge, including fixes for cookie handling and Windows command execution.

[All changes since 4.1.2](https://github.com/open-horizon-labs/unified-hifi-control/compare/v4.1.2...v4.2.0)

- Pin both amd64 and aarch64 to the published UHC 4.2.0 image.

## 4.1.2

- Fix HiPhi DJ and MCP clients failing to queue Roon music with the native connection on. An ordinary search result now plays or queues even when catalog fields are sent with it, and refused requests say which field to correct (open-horizon-labs/unified-hifi-control#998).
- HiPhi DJ for Linux uses the right kind of Roon search result when filling a queue, and knows the Roon profiles on a remote bridge (open-horizon-labs/unified-hifi-control#998).

- Pin both amd64 and aarch64 to the published UHC 4.1.2 image.

## 4.1.1

Covers UHC 4.0.1, 4.0.2, 4.1.0 and 4.1.1; the add-on was last pinned to 4.0.0.

- **Direct Roon connection (optional).** Connect to a Roon Server without
  approving the extension first. Read-only unless you also enable edits in
  Settings → Capabilities.
- **Listening history.** Recall the last 28 days of plays across providers,
  and import Roon history for one profile from Settings → Capabilities.
- **Favorites, Listen Later, library, albums, artists, playlists and queue**
  are available over MCP and HTTP, with exact playback references for Roon and
  LMS.
- **Queue handoffs** between Roon zones, and move, copy or swap between LMS
  rooms.
- **MCP settings administration (alpha, off by default).**
- Roon play and queue requests no longer report a failure after Roon has
  already acted (4.1.1).
- HiPhi Frame artwork uses a measured six-color palette with dithering, and
  supported firmware can crop circular artwork around faces (4.0.1, 4.0.2).
- Pin both amd64 and aarch64 to the published UHC 4.1.1 image.

## 4.0.0

- Update both amd64 and aarch64 installations to the published stable UHC
  4.0.0 image. Home Assistant now offers the stable update.
- Saved Shortcuts appear above Library and play directly in the selected zone;
  exact duplicate Roon matches report when the first match is sent to play.
- Includes controller settings and explicit firmware updates on each device's
  published channel, paired with stable HiPhi firmware 2.8.0.

## 4.0.0-beta.7

- Linked amplifier volume and mute use the same device routing across HiPhi,
  Garmin, Home Assistant, the web UI and MCP. Commands retain device limits,
  confirmed readback and bounded dispatch lifetimes.
- Restore Gemini-compatible MCP discovery and reduce tool catalog size.
- Update runtime dependencies and pin both amd64 and aarch64 to the published
  UHC 4.0.0-beta.7 image.

## 4.0.0-beta.4

Covers UHC 4.0.0-beta.2, beta.3 and beta.4; the add-on was last pinned to beta.1.

- **Receivers and amplifiers (alpha).** UHC can now control the hardware your
  zones play through: power, volume, mute and input on Denon/Marantz, WiiM,
  Sonos, Yamaha MusicCast, BluOS, Cambridge, Onkyo/Integra/Pioneer, Arcam,
  Hegel, Lyngdorf, Anthem, Trinnov and Eversolo, plus any Home Assistant
  `media_player` as a fallback (via this add-on's existing Home Assistant API
  access; UHC's own exported zones are never offered). Off by default: turn on
  **Settings → Receivers & amplifiers**, then link a zone on the Devices page and
  that zone's volume (knob, Watch, Home Assistant, MCP) drives the amplifier.
  Discovery works inside the add-on because it runs on the host network.
- Optional, local-only mismatch recording helps report devices that behave
  differently from their published specs.
- Frame artwork keeps faces and subjects in view when filling a landscape screen.
- HiPhi Cloud shows a clear notice during a permission outage and reconnects
  from Zones or Settings; local playback is unaffected.
- From beta.3: connected assistants can retrieve sourced music context for the
  playing track (`hifi_music_details`), with a paired HiPhi Cloud connection.
- From beta.2: HQPlayer output routing with Roon track information on HiPhi
  displays, steadier track display, and firmware selection per controller type
  and release channel.
- Pin both architectures to UHC 4.0.0-beta.4.

## 4.0.0-beta.1

- First v4 beta, following alpha.9.
- HiPhi Cloud now recovers automatically from ordinary outages with persisted,
  bounded retries that slow to about every 15 minutes. Existing quarantine markers
  still require deliberate Resume; local playback remains available.
- Settings explains automatic retries, and logs include connection failures and
  retry timing. Pairing identity, replay protection and traffic limits are preserved.
- Pin both architectures to UHC 4.0.0-beta.1.


## Unreleased

## 4.0.0-alpha.9

- Updates both amd64 and aarch64 installations to the published UHC
  `4.0.0-alpha.9` image, pinned to this version rather than `latest`.
- Prevents a stalled Cloud snapshot timer from replaying missed ticks as a
  burst and tripping cost protection after UHC resumes.
- Includes the Library pagination repair and the persistent List / Cards view
  preference added after alpha.6.

## 4.0.0-alpha.6

- Updates both amd64 and aarch64 installations to the published UHC
  `4.0.0-alpha.6` image, pinned to this version rather than `latest`.
- Moves the add-on to the v4 generation with Spotify, Apple Music companion,
  Music Assistant, and the Home Assistant integration installed by the add-on.
- Includes the HiPhi heartbeat-loop fix, a 15-minute steady heartbeat interval,
  and persistent protection against runaway remote traffic. Local playback
  remains independent of Cloud availability.

- **Your zones are Home Assistant media players now — no broker, no HACS,
  no copying files.** The add-on installs the Unified Hi-Fi Control
  integration into Home Assistant itself. Restart Home Assistant once after
  installing the add-on and UHC is waiting under **Settings → Devices &
  services → Discovered**; click Configure and you are done. The add-on log
  says exactly what it did and reminds you about the restart.
- It keeps the integration up to date on every start, and never overwrites a
  newer copy, a copy you installed yourself through HACS, or one you have
  edited. `install_integration: false` turns the whole thing off.
- **MQTT is no longer switched on for you.** It was never needed for
  entities, and publishing every zone to a broker nobody asked for is not a
  sensible default. When the Mosquitto add-on is installed the broker
  details are still filled in for you, so switching MQTT on stays one click
  with nothing to type — it just does not happen by itself any more.
- If you already had MQTT running, it keeps running. Nothing is torn down.
- The "publishing, but Home Assistant isn't receiving it" warning now only
  appears if you turned MQTT on yourself. It was never fair to warn people
  about a setting they did not choose.

- **Says when Home Assistant isn't listening.** Installing this add-on with
  the Mosquitto broker builds only half the bridge: Home Assistant's own
  **MQTT integration** still has to be added by hand, and until it is, you
  get no entities at all — even though Unified Hi-Fi Control is connected to
  the broker and publishing every zone. Nothing said so; the MQTT status read
  as a clean success. UHC now checks with Home Assistant directly and, when
  the integration is missing, says so in **Settings → MQTT / Home Assistant**
  with the click path: **Settings → Devices & services → Add integration →
  MQTT**. With the Mosquitto add-on installed it normally fills the broker in
  for you.
- When it genuinely cannot check — running outside Home Assistant, for
  instance — it says that too, rather than guessing either way.
- Nothing to restart after adding the integration: UHC notices Home Assistant
  arriving on the broker and re-sends every zone within a few seconds.
- DOCS: the MQTT integration is now step 2 of the setup rather than a footnote.

## 3.7.0-alpha.10

- **Spotify setup works again.** Connecting Spotify needs a secure address
  for its sign-in to return to, and the tool that creates one was missing
  from the app's container — so setup stopped with "ssh was not found on this
  system", which you had no way to fix. It ships in the image now.

## 3.7.0-alpha.9

- **Playing something you browsed to a while ago now just works.** Roon
  invalidates the handles it gives us for items, and playback would fail with
  "the item key is no longer valid — search or browse again". It now quietly
  retraces your path, gets a fresh handle and plays, instead of asking you to
  start over.

## 3.7.0-alpha.8

- **Home Assistant now tells you to restart.** Installing the integration
  needs one Home Assistant restart to take effect, and that was only
  mentioned in the add-on log. You now get a notification in Home Assistant
  itself, and it clears on its own once the restart is done.
- Corrected the README, which still claimed the add-on had no dashboard
  embedding and did not install the integration.

## 3.7.0-alpha.7

- **Your zones become Home Assistant devices, by themselves.** The app now
  installs its own Home Assistant integration for you. Restart Home Assistant
  once after updating, and Unified Hi-Fi Control appears under Discovered —
  add it and every zone shows up as a media player you can control, group and
  browse. No MQTT broker, no HACS, nothing to copy.
- MQTT no longer switches itself on. It stays available for setups that want
  it (broker details are still filled in for you), and anything already
  publishing keeps working exactly as before.

## 3.7.0-alpha.6

- **Tells you when Home Assistant isn't listening.** Publishing to a broker
  that nothing consumes used to look like success. The MQTT section now says
  plainly whether Home Assistant's own MQTT integration is set up, and how to
  add it — and when you do, your zones appear within seconds without a
  restart.
- Fixed album art showing as a broken image in the embedded panel on the
  Zones, HQPlayer and Spotify pages and in the zone picker.

## 3.7.0-alpha.5

- **The embedded panel actually loads now.** alpha.4's attempt to fix it made
  things worse: the panel's program file was corrupted in transit and Home
  Assistant returned "502: Bad Gateway" instead of the app. Fixed, and covered
  by a test so it cannot regress silently again.

## 3.7.0-alpha.4

- **Honest broker status.** The MQTT section now shows whether Unified Hi-Fi
  Control is actually connected to your broker, not just that it is trying. A
  broker that never answers reads as a problem, with the address and the
  reason (wrong name, nothing listening, or bad username/password) instead of
  a green "Publishing".

## 3.7.0-alpha.3

- **Zones and controllers now appear as Home Assistant entities on their
  own.** With the Mosquitto broker add-on installed, the Supervisor hands
  this add-on the broker's address and credentials, and Unified Hi-Fi
  Control starts publishing over MQTT discovery — no broker details to
  type in, no YAML. Previously the add-on gave you the UI panel and no
  entities, with nothing explaining why.
- Broker settings you enter yourself in UHC's Settings always win, and are
  never overwritten by the add-on.
- New `publish_to_home_assistant` option (default `true`) to opt out.
- The add-on log now says which broker was used, or why none was.

## 3.7.0-alpha.2

- **Fixes the embedded panel.** In alpha.1 the panel loaded its shell but never
  came alive — no zones, no music sources, and no error explaining why. The web
  app's WebAssembly bundle was requested from the wrong address behind the
  Ingress proxy and quietly failed to load. It now loads correctly.

## 3.7.0-alpha.1

- **Embedded dashboard panel (Ingress).** Open Unified Hi-Fi Control directly
  inside the Home Assistant sidebar — no separate port, no extra login. Direct
  access on the configured port keeps working exactly as before.
- Updated to Unified Hi-Fi Control 3.7.0-alpha.1: Library-first web UI with
  zones strip, streaming adapters (Spotify, Apple Music, Music Assistant —
  Alpha), guided Spotify setup with a built-in secure tunnel, MQTT discovery,
  and Roon/LMS zone grouping.
- Alpha build for testing; expect rough edges and report issues at
  https://github.com/open-horizon-labs/unified-hifi-control/issues

## 3.6.0

- Initial add-on release (host networking, persistent /data config).
