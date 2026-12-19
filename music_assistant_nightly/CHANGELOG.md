# [2.12.0.dev2026121903] - 19.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026121803](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026121803)_

### 🚀 Features and enhancements

- Add the 24-bit setting to HomePod stereo pairs and home theater sets (by @marcelveldt in [#9129](https://github.com/music-assistant/server/pull/9129))
- Let MilkDrop register its relay for remote access (by @MarvinSchenkel in [#9131](https://github.com/music-assistant/server/pull/9131))
- Add a troubleshooter card for players that play nothing or only noise (by @marcelveldt in [#9151](https://github.com/music-assistant/server/pull/9151))

### 🐛 Bugfixes

- Clear the Sendspin cover when the next image can't be decoded (by @MarvinSchenkel in [#9035](https://github.com/music-assistant/server/pull/9035))
- TeddyCloud: sign in when the web login is turned on (by @meiser79 in [#9069](https://github.com/music-assistant/server/pull/9069))
- Raumfeld: absorb a room's renderer that returned under a new id (by @Simanias in [#9085](https://github.com/music-assistant/server/pull/9085))
- Fix iHeartRadio station title showing the raw now playing cart (by @MarvinSchenkel in [#9092](https://github.com/music-assistant/server/pull/9092))
- Migrate SiriusXM favorites saved before the aiosxm swap (by @MizterB in [#9096](https://github.com/music-assistant/server/pull/9096))
- Fix tracks playing twice on some DLNA renderers (by @marcelveldt in [#9113](https://github.com/music-assistant/server/pull/9113))
- Fix AI Radio clips restarting on grouped Sonos speakers (by @marcelveldt in [#9116](https://github.com/music-assistant/server/pull/9116))
- Ask which players to use when adding Spotify Connect or AirPlay Receiver (by @marcelveldt in [#9117](https://github.com/music-assistant/server/pull/9117))
- Keep the position of a repeating track after a seek or resume (by @marcelveldt in [#9118](https://github.com/music-assistant/server/pull/9118))
- Fix repeat and tracks without artwork when controlling from a Snapcast client (by @marcelveldt in [#9121](https://github.com/music-assistant/server/pull/9121))
- Fix Plex login for an owned server that plex.tv lists as a sync device (by @MarvinSchenkel in [#9128](https://github.com/music-assistant/server/pull/9128))
- Start the repeat of a resumed track from its beginning on Sonos (by @marcelveldt in [#9132](https://github.com/music-assistant/server/pull/9132))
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

- Keep your place in a list after using a row's menu (by @marcelveldt in [#3686](https://github.com/music-assistant/frontend/pull/3686))
- Show the MilkDrop visualizer over remote access (by @MarvinSchenkel in [#3682](https://github.com/music-assistant/frontend/pull/3682))
- Make the player, track and artist in the move or join offer clickable (by @MarvinSchenkel in [#3679](https://github.com/music-assistant/frontend/pull/3679))
- Show MilkDrop on cast dashboards and configure dashboards in your profile (by @jozefKruszynski in [#2617](https://github.com/music-assistant/frontend/pull/2617))
- Mark hidden players in the Players settings and hide or show them from the menu (by @marcelveldt in [#3672](https://github.com/music-assistant/frontend/pull/3672))
- Keep the music playing without asking when a playing speaker leaves its group (by @marcelveldt in [#3666](https://github.com/music-assistant/frontend/pull/3666))
- Show every editable playlist in the Add to playlist dialog (by @MarvinSchenkel in [#3684](https://github.com/music-assistant/frontend/pull/3684))
- Stop logging a remote mode timeout after the service worker answered (by @MarvinSchenkel in [#3674](https://github.com/music-assistant/frontend/pull/3674))
- Stop showing Reconnecting on a normal load from the Home Assistant sidebar (by @MarvinSchenkel in [#3673](https://github.com/music-assistant/frontend/pull/3673))
- Centre the playing icon in the audiobook chapter list (by @stvncode in [#3675](https://github.com/music-assistant/frontend/pull/3675))
- Retire the ListItem and Button wrappers (by @dmoo500 in [#3665](https://github.com/music-assistant/frontend/pull/3665))
- Update the setup wizard hints now that Spotify Connect and AirPlay Receiver ask for speakers (by @marcelveldt in [#3681](https://github.com/music-assistant/frontend/pull/3681))
- Use lucide icons in player and queue menus (by @dmoo500 in [#3667](https://github.com/music-assistant/frontend/pull/3667))
- Share the slide dots of the catalog top pick (by @stvncode in [#3676](https://github.com/music-assistant/frontend/pull/3676))
- Switch to the remaining speaker at once when you take the selected one out of its group (by @marcelveldt in [#3663](https://github.com/music-assistant/frontend/pull/3663))

### 🧰 Maintenance and dependency bumps

<details>
<summary>12 changes</summary>

- Keep a player's own queue as its active source under the queue's id (by @marcelveldt in [#9091](https://github.com/music-assistant/server/pull/9091))
- Bump peter-evans/create-pull-request from 8.1.3 to 8.1.4 (by @dependabot[bot] in [#9095](https://github.com/music-assistant/server/pull/9095))
- Name the player in the stream links of a sync group led by a Sonos speaker (by @marcelveldt in [#9099](https://github.com/music-assistant/server/pull/9099))
- AcoustID: name a local file also when the match comes back without title and artist (by @marcelveldt in [#9127](https://github.com/music-assistant/server/pull/9127))
- Speed up Smart Fades beat analysis by running Beat This in FP32 (by @MarvinSchenkel in [#9130](https://github.com/music-assistant/server/pull/9130))
- Stop streaming when the last speaker leaves a playing group (by @marcelveldt in [#9133](https://github.com/music-assistant/server/pull/9133))
- Update the Spotify Soloist engine right away when it is still on version 1 (by @marcelveldt in [#9134](https://github.com/music-assistant/server/pull/9134))
- Ignore album playlists in top-level album folders (by @marcelveldt in [#9147](https://github.com/music-assistant/server/pull/9147))
- Document how to check library query performance (by @MarvinSchenkel in [#9153](https://github.com/music-assistant/server/pull/9153))
- Make the tests ready for queues with an id of their own (by @marcelveldt in [#9155](https://github.com/music-assistant/server/pull/9155))
- Keep the same recording on two discs as two tracks during a library scan (by @marcelveldt in [#9156](https://github.com/music-assistant/server/pull/9156))
- Keep the MusicBrainz linking tests off the network (by @marcelveldt in [#9158](https://github.com/music-assistant/server/pull/9158))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@JulienDeveaux, @MarvinSchenkel, @MizterB, @Simanias, @dmoo500, @jozefKruszynski, @marcelveldt, @meiser79, @stvncode


# [2.12.0.dev2026121803] - 18.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026121703](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026121703)_

### 🚀 Features and enhancements

- Support MilkDrop on cast dashboards and add per-user dashboard preferences (by @jozefKruszynski in [#5928](https://github.com/music-assistant/server/pull/5928))
- Show the titles of a live source on a player that shows stream titles (by @mtthwsar in [#8913](https://github.com/music-assistant/server/pull/8913))
- Read Local files audiobooks split into CD or Disc folders as one book (by @marcelveldt in [#9029](https://github.com/music-assistant/server/pull/9029))
- Deezer: fetch an artist's releases 100 per request (by @jdaberkow in [#9077](https://github.com/music-assistant/server/pull/9077))
- Use one volume level for a whole album, also without album ReplayGain tags (by @marcelveldt in [#9078](https://github.com/music-assistant/server/pull/9078))
- Local files: name files without tags by their sound with AcoustID (by @marcelveldt in [#9105](https://github.com/music-assistant/server/pull/9105))

### 🐛 Bugfixes

- Update Zvuk Music provider to v1.8.17: ServicePipe HTTP 418 fix and debug logging (by @trudenboy in [#9039](https://github.com/music-assistant/server/pull/9039))
- Restore the player volume after an announcement when the Spotify Connect session has ended (by @MarvinSchenkel in [#9068](https://github.com/music-assistant/server/pull/9068))
- Let speakers that reconnect quickly rejoin a playing sync group (by @MarvinSchenkel in [#9070](https://github.com/music-assistant/server/pull/9070))
- Start AirPlay on an Edifier at its own volume instead of its last AirPlay level (by @marcelveldt in [#9072](https://github.com/music-assistant/server/pull/9072))
- Keep valid configuration choices working with stricter API validation (by @MarvinSchenkel in [#9080](https://github.com/music-assistant/server/pull/9080))
- Keep live and other versions apart when merging tracks of one recording (by @MarvinSchenkel in [#9084](https://github.com/music-assistant/server/pull/9084))
- Fix static on Squeezelite players playing uncompressed audio (by @marcelveldt in [#9089](https://github.com/music-assistant/server/pull/9089))
- Fix HomePods stuck on playing after an iPhone stops AirPlaying to them (by @marcelveldt in [#9097](https://github.com/music-assistant/server/pull/9097))
- Stop AcoustID from giving live and acoustic files the studio recording (by @marcelveldt in [#9098](https://github.com/music-assistant/server/pull/9098))
- Play 24-bit on AirPlay speakers in a Sendspin group (by @marcelveldt in [#9103](https://github.com/music-assistant/server/pull/9103))
- Fix Sonos speakers dropping out of a group with Sendspin or AirPlay speakers (by @marcelveldt in [#9106](https://github.com/music-assistant/server/pull/9106))
- Fix playing to a group with an Arylic or other older LinkPlay speaker (by @marcelveldt in [#9110](https://github.com/music-assistant/server/pull/9110))
- Fix Bluesound players not playing with the default playback quality (by @marcelveldt in [#9112](https://github.com/music-assistant/server/pull/9112))
- Fix beeps at track changes on Sonos S1 speakers (by @marcelveldt in [#9115](https://github.com/music-assistant/server/pull/9115))

### 🎨 Frontend Changes

- Show MilkDrop on cast dashboards and configure dashboards in your profile (by @jozefKruszynski in [#2617](https://github.com/music-assistant/frontend/pull/2617))
- Mark hidden players in the Players settings and hide or show them from the menu (by @marcelveldt in [#3672](https://github.com/music-assistant/frontend/pull/3672))
- Stop logging a remote mode timeout after the service worker answered (by @MarvinSchenkel in [#3674](https://github.com/music-assistant/frontend/pull/3674))
- Stop showing Reconnecting on a normal load from the Home Assistant sidebar (by @MarvinSchenkel in [#3673](https://github.com/music-assistant/frontend/pull/3673))
- Centre the playing icon in the audiobook chapter list (by @stvncode in [#3675](https://github.com/music-assistant/frontend/pull/3675))
- Use lucide icons in player and queue menus (by @dmoo500 in [#3667](https://github.com/music-assistant/frontend/pull/3667))
- Share the slide dots of the catalog top pick (by @stvncode in [#3676](https://github.com/music-assistant/frontend/pull/3676))

### 🧰 Maintenance and dependency bumps

<details>
<summary>20 changes</summary>

- Remove deleted texts from Lokalise on upload (by @marcelveldt in [#8986](https://github.com/music-assistant/server/pull/8986))
- Look up a queue's player in one place in the players and streams controllers (by @marcelveldt in [#9065](https://github.com/music-assistant/server/pull/9065))
- Look up a queue's player in one place in the providers (by @marcelveldt in [#9066](https://github.com/music-assistant/server/pull/9066))
- Open a live source the same way on every stream route (by @marcelveldt in [#9074](https://github.com/music-assistant/server/pull/9074))
- Fix dead links in the add-on release notes and link the release blog (by @marcelveldt in [#9075](https://github.com/music-assistant/server/pull/9075))
- Add a test mode that finds places where a queue's id is used as its player's (by @marcelveldt in [#9076](https://github.com/music-assistant/server/pull/9076))
- Speed up Smart Fades beat postprocessing (by @MarvinSchenkel in [#9081](https://github.com/music-assistant/server/pull/9081))
- Resolve a queue named by its player's id in every API command (by @marcelveldt in [#9083](https://github.com/music-assistant/server/pull/9083))
- Name each queue by its player in what the API sends a client (by @marcelveldt in [#9086](https://github.com/music-assistant/server/pull/9086))
- Let a queue have an id of its own, behind a switch that stays off (by @marcelveldt in [#9087](https://github.com/music-assistant/server/pull/9087))
- Update airplay-cli to v0.5.30 (by @musicassistant-bot[bot] in [#9090](https://github.com/music-assistant/server/pull/9090))
- Let Plex Connect, Snapcast and AI Radio follow a queue with an id of its own (by @marcelveldt in [#9100](https://github.com/music-assistant/server/pull/9100))
- Log why a Spotify track gave no audio (by @marcelveldt in [#9101](https://github.com/music-assistant/server/pull/9101))
- Show the Spotify Connect engines in the diagnostics report (by @marcelveldt in [#9102](https://github.com/music-assistant/server/pull/9102))
- Analyse local files without a known artist first in the nightly analysis (by @marcelveldt in [#9104](https://github.com/music-assistant/server/pull/9104))
- Ask to pair Spotify again when Spotify refused the stored login (by @marcelveldt in [#9107](https://github.com/music-assistant/server/pull/9107))
- Send the Content-Type parameters of a stream once (by @marcelveldt in [#9109](https://github.com/music-assistant/server/pull/9109))
- Complete the docs for queues with an id of their own (by @marcelveldt in [#9111](https://github.com/music-assistant/server/pull/9111))
- Keep Sonos speakers without AirPlay in a group that plays over a Sendspin bridge (by @marcelveldt in [#9114](https://github.com/music-assistant/server/pull/9114))
- Make the queue id test mode fail on a queue lookup by a player id (by @marcelveldt in [#9119](https://github.com/music-assistant/server/pull/9119))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @dmoo500, @jdaberkow, @jozefKruszynski, @marcelveldt, @mtthwsar, @stvncode, @trudenboy


# [2.12.0.dev2026121703] - 17.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121614](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121614)_

### 🚀 Features and enhancements

- Local files: look up albums in disc folders (CD1, CD2) on MusicBrainz (by @marcelveldt in [#8887](https://github.com/music-assistant/server/pull/8887))
- Keep a playlist you add to an Endless Mix more than once coming back (by @marcelveldt in [#9061](https://github.com/music-assistant/server/pull/9061))

### 🐛 Bugfixes

- Fix "(Unknown Album)" in Open Subsonic track titles (by @MarvinSchenkel in [#9051](https://github.com/music-assistant/server/pull/9051))
- Start multipart audiobooks with many chapters faster (by @marcelveldt in [#9056](https://github.com/music-assistant/server/pull/9056))
- Fix ListenBrainz scrobbler not loading when the Base URL includes the API path (by @marcelveldt in [#9057](https://github.com/music-assistant/server/pull/9057))
- Clean up community providers that are now built into Music Assistant (by @marcelveldt in [#9060](https://github.com/music-assistant/server/pull/9060))
- Resume multipart audiobooks faster (by @marcelveldt in [#9062](https://github.com/music-assistant/server/pull/9062))

### 🎨 Frontend Changes

- Keep the music playing without asking when a playing speaker leaves its group (by @marcelveldt in [#3666](https://github.com/music-assistant/frontend/pull/3666))
- Switch to the remaining speaker at once when you take the selected one out of its group (by @marcelveldt in [#3663](https://github.com/music-assistant/frontend/pull/3663))

### 🧰 Maintenance and dependency bumps

<details>
<summary>7 changes</summary>

- Read the base image version from the Dockerfile in tests and releases (by @marcelveldt in [#8910](https://github.com/music-assistant/server/pull/8910))
- Install Debian updates in the base image and never overwrite a base image version (by @marcelveldt in [#8972](https://github.com/music-assistant/server/pull/8972))
- Keep songs found by their MusicBrainz recording id, as albums already are (by @marcelveldt in [#9040](https://github.com/music-assistant/server/pull/9040))
- Keep a speaker that leaves a fixed group out until the group plays again (by @marcelveldt in [#9050](https://github.com/music-assistant/server/pull/9050))
- Bump stages for various providers (by @MarvinSchenkel in [#9052](https://github.com/music-assistant/server/pull/9052))
- Pull BuildKit from a Docker Hub mirror in image builds (by @marcelveldt in [#9055](https://github.com/music-assistant/server/pull/9055))
- Look up a queue's player in one place in the queue controller (by @marcelveldt in [#9063](https://github.com/music-assistant/server/pull/9063))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @marcelveldt
