# [2.11.2] - 24.12.2026

## 📦 Stable Release

_Changes since [2.11.1](https://github.com/music-assistant/server/releases/tag/2.11.1) · [See all commits](https://github.com/music-assistant/server/compare/2.11.1...2.11.2)_

### ⚠ Breaking Changes

- Alexa provider is deprecated. Switch to Alexa Devices from the Community Catalog (by @OzGav in [#9181](https://github.com/music-assistant/server/pull/9181))

### 🚀 Features and enhancements

- Keep syncing Spotify playlists when the shared app is rate limited (by @OzGav in [#9182](https://github.com/music-assistant/server/pull/9182))
- Improve strict matching (by @OzGav in [#9256](https://github.com/music-assistant/server/pull/9256))
- Use fewer requests when finding a song on another service (by @OzGav in [#9258](https://github.com/music-assistant/server/pull/9258))

### 🐛 Bugfixes

- Fix squeezelite players with a large audio buffer dropping out of their group (by @howels in [#9172](https://github.com/music-assistant/server/pull/9172))
- Show SiriusXM live song titles when the song actually plays (by @MarvinSchenkel in [#9073](https://github.com/music-assistant/server/pull/9073))
- Deezer: create playlists as private (by @jdaberkow in [#9168](https://github.com/music-assistant/server/pull/9168))
- Fix some Sounds episode numbering bugs (by @kieranhogg in [#9171](https://github.com/music-assistant/server/pull/9171))
- Fix gaps between tracks on DLNA players (by @marcelveldt in [#9177](https://github.com/music-assistant/server/pull/9177))
- Play a Home Assistant TTS message once instead of as a radio station (by @marcelveldt in [#9178](https://github.com/music-assistant/server/pull/9178))
- Play the playlists of a MusicMe library account (by @JulienDeveaux in [#9183](https://github.com/music-assistant/server/pull/9183))
- Fix the fanart.tv personal API key being ignored (by @OzGav in [#9184](https://github.com/music-assistant/server/pull/9184))
- TeddyCloud: option to skip the check of the SSL certificate (by @meiser79 in [#9187](https://github.com/music-assistant/server/pull/9187))
- Offer the tuner as the input a MusicCast zone switches to (by @fmunkes in [#9189](https://github.com/music-assistant/server/pull/9189))
- Free AmpliPi sources held by idle rooms when another room needs one (by @mcaulifn in [#9198](https://github.com/music-assistant/server/pull/9198))
- Skip untitled YouTube Music home sections in recommendations (by @Rustam751 in [#9205](https://github.com/music-assistant/server/pull/9205))
- Give each Pandora instance its own HTTP session (by @Rustam751 in [#9206](https://github.com/music-assistant/server/pull/9206))
- Fix Local files sync failing after a folder is moved or renamed (by @MarvinSchenkel in [#9207](https://github.com/music-assistant/server/pull/9207))
- Fix YouTube Music Fast stream profile not starting tracks (by @MarvinSchenkel in [#9208](https://github.com/music-assistant/server/pull/9208))
- Show the newest Nugs.net shows first on an artist page (by @MarvinSchenkel in [#9209](https://github.com/music-assistant/server/pull/9209))
- Keep a speaker group playing when the AirPlay speaker leading it fails (by @marcelveldt in [#9216](https://github.com/music-assistant/server/pull/9216))
- Only follow stream URLs from radio playlists and keep URL inputs off local protocols (by @MarvinSchenkel in [#9218](https://github.com/music-assistant/server/pull/9218))
- Play from another source when the Plex server is offline (by @marcelveldt in [#9219](https://github.com/music-assistant/server/pull/9219))
- Open Home Assistant on a public URL for a sign-in from the External URL (by @Vivswan in [#9221](https://github.com/music-assistant/server/pull/9221))
- Fix white noise on MPD players playing 24-bit uncompressed audio (by @MarvinSchenkel in [#9222](https://github.com/music-assistant/server/pull/9222))
- Keep HEOS on Spotify after a stream disconnect (by @realholgi in [#9226](https://github.com/music-assistant/server/pull/9226))
- Resume Spotify Connect after announcements (by @MarvinSchenkel in [#9232](https://github.com/music-assistant/server/pull/9232))
- Fix server hanging on shutdown when Plex Connect started a player twice (by @MarvinSchenkel in [#9250](https://github.com/music-assistant/server/pull/9250))
- Fix a short audio gap after a Spotify Mix transition on Spotify Connect (by @MarvinSchenkel in [#9251](https://github.com/music-assistant/server/pull/9251))
- Keep both copies of an album in Local files when a file changes (by @MarvinSchenkel in [#9252](https://github.com/music-assistant/server/pull/9252))
- Stop counting local files with ReplayGain tags as pending loudness analysis (by @MarvinSchenkel in [#9253](https://github.com/music-assistant/server/pull/9253))
- Mount a network share again when a Local files track can't be found (by @MarvinSchenkel in [#9254](https://github.com/music-assistant/server/pull/9254))
- Fix playlists on SMB shares disappearing when adding a track (by @MarvinSchenkel in [#9255](https://github.com/music-assistant/server/pull/9255))
- Keep playing past a run of unplayable tracks (by @OzGav in [#9259](https://github.com/music-assistant/server/pull/9259))
- Find iHeartRadio songs that have a version in their title (by @OzGav in [#9265](https://github.com/music-assistant/server/pull/9265))
- Fix players and queues getting stuck after a speaker loses its connection (by @sacredserengeti in [#9275](https://github.com/music-assistant/server/pull/9275))
- Fix Linn players showing as idle and stopping after one track over DLNA (by @MarvinSchenkel in [#9286](https://github.com/music-assistant/server/pull/9286))
- Return a sync group to its speaker's input after an announcement (by @MarvinSchenkel in [#9287](https://github.com/music-assistant/server/pull/9287))
- Fix stuttering on lossless radio stations with a high bitrate (by @marcelveldt in [#9291](https://github.com/music-assistant/server/pull/9291))
- Fix a WiiM going silent or pausing its group after a short network loss (by @marcelveldt in [#9293](https://github.com/music-assistant/server/pull/9293))
- Select an input like Line In on a sync group that isn't playing (by @marcelveldt in [#9294](https://github.com/music-assistant/server/pull/9294))
- Bring back greyed-out Local files tracks once their file is found again (by @marcelveldt in [#9298](https://github.com/music-assistant/server/pull/9298))
- Fix WLED Audio Sync setup asking for the port with a slider (by @marcelveldt in [#9299](https://github.com/music-assistant/server/pull/9299))
- Keep the next track playing when the speaker leading a group leaves (by @marcelveldt in [#9303](https://github.com/music-assistant/server/pull/9303))
- Fix songs that could not be removed from a Spotify playlist (by @marcelveldt in [#9305](https://github.com/music-assistant/server/pull/9305))
- Fix the favorite button for a radio song found by song recognition (by @marcelveldt in [#9306](https://github.com/music-assistant/server/pull/9306))
- Fix recommended music that would not play when each user has their own streaming account (by @marcelveldt in [#9307](https://github.com/music-assistant/server/pull/9307))
- Keep HEOS speakers playing over HEOS after a short connection loss (by @marcelveldt in [#9319](https://github.com/music-assistant/server/pull/9319))

### 🎨 Frontend Changes

- Stop the Autoplay and Crossfade icon animations while playback is paused (by @MarvinSchenkel in [#3732](https://github.com/music-assistant/frontend/pull/3732))
- Show the player a live source belongs to in Browse (by @MarvinSchenkel in [#3700](https://github.com/music-assistant/frontend/pull/3700))
- Stop logging a remote mode timeout after the service worker answered (by @MarvinSchenkel in [#3674](https://github.com/music-assistant/frontend/pull/3674))
- Stop showing Reconnecting on a normal load from the Home Assistant sidebar (by @MarvinSchenkel in [#3673](https://github.com/music-assistant/frontend/pull/3673))
- Update the setup wizard hints now that Spotify Connect and AirPlay Receiver ask for speakers (by @marcelveldt in [#3681](https://github.com/music-assistant/frontend/pull/3681))

### 🧰 Maintenance and dependency bumps

<details>
<summary>5 changes</summary>

- Rebuild the base images every week when Python or Debian has updates (by @marcelveldt in [#8973](https://github.com/music-assistant/server/pull/8973))
- Start a track added to a cleared queue from its beginning (by @marcelveldt in [#9173](https://github.com/music-assistant/server/pull/9173))
- ⬆️ Update base image to 1.7.5 (by @musicassistant-bot[bot] in [#9200](https://github.com/music-assistant/server/pull/9200))
- Update airplay-cli to v0.5.31 (by @musicassistant-bot[bot] in [#9223](https://github.com/music-assistant/server/pull/9223))
- Use fewer Spotify requests for podcast episodes (by @OzGav in [#9289](https://github.com/music-assistant/server/pull/9289))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@JulienDeveaux, @MarvinSchenkel, @OzGav, @Rustam751, @Vivswan, @fmunkes, @howels, @jdaberkow, @kieranhogg, @marcelveldt, @mcaulifn, @meiser79, @realholgi, @sacredserengeti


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
