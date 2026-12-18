# [2.11.1] - 18.12.2026

## 📦 Stable Release

_Changes since [2.11.0](https://github.com/music-assistant/server/releases/tag/2.11.0)_

### 🐛 Bugfixes

- Clear the Sendspin cover when the next image can't be decoded (by @MarvinSchenkel in [#9035](https://github.com/music-assistant/server/pull/9035))
- Start multipart audiobooks with many chapters faster (by @marcelveldt in [#9056](https://github.com/music-assistant/server/pull/9056))
- Fix ListenBrainz scrobbler not loading when the Base URL includes the API path (by @marcelveldt in [#9057](https://github.com/music-assistant/server/pull/9057))
- Clean up community providers that are now built into Music Assistant (by @marcelveldt in [#9060](https://github.com/music-assistant/server/pull/9060))
- Resume multipart audiobooks faster (by @marcelveldt in [#9062](https://github.com/music-assistant/server/pull/9062))
- Restore the player volume after an announcement when the Spotify Connect session has ended (by @MarvinSchenkel in [#9068](https://github.com/music-assistant/server/pull/9068))
- TeddyCloud: sign in when the web login is turned on (by @meiser79 in [#9069](https://github.com/music-assistant/server/pull/9069))
- Let speakers that reconnect quickly rejoin a playing sync group (by @MarvinSchenkel in [#9070](https://github.com/music-assistant/server/pull/9070))
- Start AirPlay on an Edifier at its own volume instead of its last AirPlay level (by @marcelveldt in [#9072](https://github.com/music-assistant/server/pull/9072))
- Keep live and other versions apart when merging tracks of one recording (by @MarvinSchenkel in [#9084](https://github.com/music-assistant/server/pull/9084))
- Raumfeld: absorb a room's renderer that returned under a new id (by @Simanias in [#9085](https://github.com/music-assistant/server/pull/9085))
- Fix static on Squeezelite players playing uncompressed audio (by @marcelveldt in [#9089](https://github.com/music-assistant/server/pull/9089))
- Fix iHeartRadio station title showing the raw now playing cart (by @MarvinSchenkel in [#9092](https://github.com/music-assistant/server/pull/9092))
- Migrate SiriusXM favorites saved before the aiosxm swap (by @MizterB in [#9096](https://github.com/music-assistant/server/pull/9096))
- Fix HomePods stuck on playing after an iPhone stops AirPlaying to them (by @marcelveldt in [#9097](https://github.com/music-assistant/server/pull/9097))
- Stop AcoustID from giving live and acoustic files the studio recording (by @marcelveldt in [#9098](https://github.com/music-assistant/server/pull/9098))
- Fix Sonos speakers dropping out of a group with Sendspin or AirPlay speakers (by @marcelveldt in [#9106](https://github.com/music-assistant/server/pull/9106))
- Fix playing to a group with an Arylic or other older LinkPlay speaker (by @marcelveldt in [#9110](https://github.com/music-assistant/server/pull/9110))
- Fix Bluesound players not playing with the default playback quality (by @marcelveldt in [#9112](https://github.com/music-assistant/server/pull/9112))
- Fix tracks playing twice on some DLNA renderers (by @marcelveldt in [#9113](https://github.com/music-assistant/server/pull/9113))
- Fix beeps at track changes on Sonos S1 speakers (by @marcelveldt in [#9115](https://github.com/music-assistant/server/pull/9115))
- Fix AI Radio clips restarting on grouped Sonos speakers (by @marcelveldt in [#9116](https://github.com/music-assistant/server/pull/9116))
- Ask which players to use when adding Spotify Connect or AirPlay Receiver (by @marcelveldt in [#9117](https://github.com/music-assistant/server/pull/9117))
- Fix repeat and tracks without artwork when controlling from a Snapcast client (by @marcelveldt in [#9121](https://github.com/music-assistant/server/pull/9121))
- Fix Plex login for an owned server that plex.tv lists as a sync device (by @MarvinSchenkel in [#9128](https://github.com/music-assistant/server/pull/9128))
- Fix DLNA players refusing to play uncompressed audio (by @marcelveldt in [#9135](https://github.com/music-assistant/server/pull/9135))
- Treat station logos Pillow can't decode as missing artwork (by @MarvinSchenkel in [#9137](https://github.com/music-assistant/server/pull/9137))
- Fix dropouts on HLS radio stations that deliver their audio slowly (by @marcelveldt in [#9138](https://github.com/music-assistant/server/pull/9138))
- Fix slow album pages for users with many favorites (by @marcelveldt in [#9139](https://github.com/music-assistant/server/pull/9139))
- Fix Music Quiz games that can't start with music not shared with guests (by @marcelveldt in [#9143](https://github.com/music-assistant/server/pull/9143))
- Play ambient sounds endlessly instead of repeating a 30 second clip (by @marcelveldt in [#9144](https://github.com/music-assistant/server/pull/9144))
- Fix MusicMe sign-in (by @JulienDeveaux in [#9145](https://github.com/music-assistant/server/pull/9145))
- Stop listing screen-only Sendspin devices as audio outputs (by @marcelveldt in [#9148](https://github.com/music-assistant/server/pull/9148))
- Let the Pocket Casts Up Next and other special folders be played from the UI (by @MarvinSchenkel in [#9149](https://github.com/music-assistant/server/pull/9149))
- Fix radio stopping after about 10 minutes on Fully Kiosk (by @marcelveldt in [#9150](https://github.com/music-assistant/server/pull/9150))
- Keep playback responsive while scanning large local music libraries (by @MarvinSchenkel in [#9152](https://github.com/music-assistant/server/pull/9152))

### 🎨 Frontend Changes

- Show every editable playlist in the Add to playlist dialog (by @MarvinSchenkel in [#3684](https://github.com/music-assistant/frontend/pull/3684))

### 🧰 Maintenance and dependency bumps

<details>
<summary>8 changes</summary>

- Read the base image version from the Dockerfile in tests and releases (by @marcelveldt in [#8910](https://github.com/music-assistant/server/pull/8910))
- Install Debian updates in the base image and never overwrite a base image version (by @marcelveldt in [#8972](https://github.com/music-assistant/server/pull/8972))
- Pull BuildKit from a Docker Hub mirror in image builds (by @marcelveldt in [#9055](https://github.com/music-assistant/server/pull/9055))
- Log why a Spotify track gave no audio (by @marcelveldt in [#9101](https://github.com/music-assistant/server/pull/9101))
- Show the Spotify Connect engines in the diagnostics report (by @marcelveldt in [#9102](https://github.com/music-assistant/server/pull/9102))
- Ask to pair Spotify again when Spotify refused the stored login (by @marcelveldt in [#9107](https://github.com/music-assistant/server/pull/9107))
- Update the Spotify Soloist engine right away when it is still on version 1 (by @marcelveldt in [#9134](https://github.com/music-assistant/server/pull/9134))
- Keep the MusicBrainz linking tests off the network (by @marcelveldt in [#9158](https://github.com/music-assistant/server/pull/9158))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@JulienDeveaux, @MarvinSchenkel, @MizterB, @Simanias, @marcelveldt, @meiser79


# [2.11.0] - 16.12.2026

### ⚠ Breaking Changes

- Update FastMCP Server provider to v2.1.22 (by @trudenboy in [#5175](https://github.com/music-assistant/server/pull/5175))
- Update MSX Bridge provider from v1.4.9 to v1.6.2 (by @trudenboy in [#5868](https://github.com/music-assistant/server/pull/5868))
- Bump `aiosendspin` to 12.0.0 and remove legacy device management (by @maximmaxim345 in [#8397](https://github.com/music-assistant/server/pull/8397))
- Guest accounts can no longer control players and queues (by @MarvinSchenkel in [#8437](https://github.com/music-assistant/server/pull/8437))

Read all about this release in our [release blog](https://www.music-assistant.io/blog/2026/12/16/music-assistant-2-11/), or see the [release notes](https://github.com/music-assistant/server/releases/tag/2.11.0) for the full list of changes.


# [2.10.16] - 10.12.2026

## ⚠️ Important Notes

This release fixes security issues in orjson, the JSON library Music Assistant uses, that were publicly disclosed today ([details](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)). Please update as soon as possible.

---

## 📦 Stable Release

_Changes since [2.10.15](https://github.com/music-assistant/server/releases/tag/2.10.15)_

### 🐛 Bugfixes

- Use the patched meteorjson fork in place of orjson (by @marcelveldt in [#8883](https://github.com/music-assistant/server/pull/8883))

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@marcelveldt
