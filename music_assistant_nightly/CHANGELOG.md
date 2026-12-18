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


# [2.11.0.dev2026121614] - 16.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121603](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121603)_

### 🐛 Bugfixes

- Keep 44.1 kHz Qobuz songs playable in migrated playlists (by @MarvinSchenkel in [#8905](https://github.com/music-assistant/server/pull/8905))
- Don't log binary AirPlay metadata as text (by @mariusdkm in [#9021](https://github.com/music-assistant/server/pull/9021))
- Show an error instead of playing an empty announcement when its file can't be loaded (by @marcelveldt in [#9031](https://github.com/music-assistant/server/pull/9031))
- Keep combined Sendspin speakers muted after a volume change (by @maximmaxim345 in [#9041](https://github.com/music-assistant/server/pull/9041))
- Fix the last lines of a process log getting lost after it exits (by @MarvinSchenkel in [#9042](https://github.com/music-assistant/server/pull/9042))
- Stop a Sendspin track change from replacing another group's music (by @maximmaxim345 in [#9043](https://github.com/music-assistant/server/pull/9043))
- Fix the end of playback being cut off on some Sendspin speakers (by @maximmaxim345 in [#9044](https://github.com/music-assistant/server/pull/9044))
- Keep a Sendspin speaker's own output delay when it connects (by @maximmaxim345 in [#9048](https://github.com/music-assistant/server/pull/9048))

### 🎨 Frontend Changes

- Redesign the Music Quiz TV dashboard (by @stvncode in [#3654](https://github.com/music-assistant/frontend/pull/3654))
- Hide the statistics row on Discover until there is a play (by @MarvinSchenkel in [#3660](https://github.com/music-assistant/frontend/pull/3660))

### 🧰 Maintenance and dependency bumps

<details>
<summary>5 changes</summary>

- Stop a group from taking back a speaker that left it by itself (by @marcelveldt in [#9026](https://github.com/music-assistant/server/pull/9026))
- Move the AirPlay write buffer setting into the ffmpeg helper (by @marcelveldt in [#9027](https://github.com/music-assistant/server/pull/9027))
- Read the provider proxy's token refusals by their reason code (by @marcelveldt in [#9030](https://github.com/music-assistant/server/pull/9030))
- Move KION Music to the community catalog (by @MarvinSchenkel in [#9038](https://github.com/music-assistant/server/pull/9038))
- Keep the provider proxy's aggregates on when it refuses one item (by @marcelveldt in [#9045](https://github.com/music-assistant/server/pull/9045))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @marcelveldt, @mariusdkm, @maximmaxim345, @stvncode
