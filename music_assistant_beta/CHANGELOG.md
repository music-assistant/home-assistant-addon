# [2.11.0b14] - 30.11.2026

## 📦 Beta Release

_Changes since [2.11.0b13](https://github.com/music-assistant/server/releases/tag/2.11.0b13)_

### 🚀 Features and enhancements

- Keep a small playlist's share in a mixed queue once its songs were played this week (by @marcelveldt in #8378)

### 🐛 Bugfixes

- Keep the position and playing state steady while an announcement plays (by @acuntex in #8142)
- Fix Home Assistant sign-in when the External URL is not reachable from the add-on (by @marcelveldt in #8379)

### 🧰 Maintenance and dependency bumps

<details>
<summary>4 changes</summary>

- Stop two queue transfer tests from failing on a slow CI runner now and then (by @marcelveldt in #8374)
- Let a universal group go of a Sonos speaker that another app took over (by @marcelveldt in #8375)
- Use cached recommendations when refilling an Endless Mix (by @marcelveldt in #8376)
- Keep the end of a Spotify track with its own track on gapless albums (by @marcelveldt in #8381)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@acuntex, @marcelveldt


# [2.11.0b13] - 30.11.2026

## 📦 Beta Release

_Changes since [2.11.0b12](https://github.com/music-assistant/server/releases/tag/2.11.0b12)_

### 🚀 Features and enhancements

- Show the progress of each track on Google Cast devices in flow mode (by @marcelveldt in #8134)
- Connect Music Assistant to your AcoustID account (by @OzGav in #8181)
- Playback quality: show the setting on Snapcast players (by @marcelveldt in #8298)
- Playback quality: separate settings for radio and live sources (by @marcelveldt in #8299)
- Offer the lower slimproto sample rates to Squeezelite players below 44.1 kHz (by @shadow38 in #8300)
- Playback quality: a universal group follows the setting of each member (by @marcelveldt in #8301)
- Playback quality: Sendspin players use the setting instead of a preferred format (by @marcelveldt in #8302)
- Play DLNA speakers track by track when they support it (by @marcelveldt in #8303)
- Stop showing the output channel mode on a Sendspin bridge (by @marcelveldt in #8310)
- Playback quality: live sources lossless on Sonos (by @marcelveldt in #8314)
- Playback quality: universal group members lossless on Sonos (by @marcelveldt in #8320)
- Serve a track as a file with its exact length (by @marcelveldt in #8321)
- Give Spotify tracks their exact length on Cast speakers (by @marcelveldt in #8333)
- Remember the exact length of a track for the next time it plays (by @marcelveldt in #8337)
- Playback quality: WiiM players default to lossless, uncompressed (by @marcelveldt in #8340)
- Rename the Sendspin server when the server name changes (by @maximmaxim345 in #8347)

### 🐛 Bugfixes

- Keep a WiiM seek from jumping ahead by the previous stream's position (by @GoatsAndMonkeys in #7271)
- Show the episodes of CBC Listen shows that are only available in Canada (by @VerbalP in #8279)
- Sync OpenSubsonic library and album tracks without per-track lyrics fetches (by @jDmacD in #8286)
- Fix tracks that stop before their end on Google Cast speakers (by @marcelveldt in #8309)
- Fix a DLNA speaker playing an old next track after an announcement (by @marcelveldt in #8315)
- Fix a speaker that won't turn off while its sync group changes leader (by @marcelveldt in #8317)
- Fix Cast speakers playing tracks again after the queue has ended (by @marcelveldt in #8322)
- Discover Sendspin speakers on every local network (by @maximmaxim345 in #8346)
- Turn Smart Fades off on systems below its recommended hardware (by @marcelveldt in #8369)

### 🧰 Maintenance and dependency bumps

<details>
<summary>23 changes</summary>

- Bring the cache README and the throttler docstrings in line with the code (by @marcelveldt in #8283)
- Stop smart fades from speeding up a track when the next one has no beat to match (by @marcelveldt in #8304)
- Bump wiim from 0.3.1 to 0.4.1 (by @dependabot[bot] in #8311)
- Bump tomli from 2.4.1 to 2.5.0 (by @dependabot[bot] in #8312)
- Bump yoto-api from 4.5.1 to 4.6.0 (by @dependabot[bot] in #8313)
- Take durations with a fraction of a second from the models (by @marcelveldt in #8316)
- Move QQ Music to the community catalog (by @marcelveldt in #8318)
- Keep the milliseconds of a track's length from Spotify, Apple Music and local files (by @marcelveldt in #8319)
- Keep a universal group together when a speaker briefly stops playing (by @marcelveldt in #8323)
- Add tests for the radio artwork lookup (by @OzGav in #8325)
- Add tests for the Spotify audio capture server (by @OzGav in #8326)
- Add tests for remote access (by @OzGav in #8327)
- Add tests for the audio helpers (by @OzGav in #8328)
- Add tests for the Sendspin proxy (by @OzGav in #8329)
- Tidy up method order in the music service providers (by @OzGav in #8331)
- Add tests for the Samsung WAM speaker state and commands (by @OzGav in #8334)
- Let go of a live source when another app takes over a Sonos speaker (by @marcelveldt in #8336)
- Keep a universal group playing when one of its speakers stops (by @marcelveldt in #8338)
- Stop the Home Assistant provider tests from timing out in CI now and then (by @marcelveldt in #8339)
- Fix flaky Sonos hand-over test that depended on wall-clock time (by @MarvinSchenkel in #8341)
- Trim the audio helper and Sendspin proxy tests (by @MarvinSchenkel in #8345)
- A universal group follows its speakers right away (by @marcelveldt in #8368)
- Keep the end of a track after seeking in an MP3 stream (by @marcelveldt in #8373)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@GoatsAndMonkeys, @MarvinSchenkel, @OzGav, @VerbalP, @jDmacD, @marcelveldt, @maximmaxim345, @shadow38


# [2.11.0b12] - 29.11.2026

## 📦 Beta Release

_Changes since [2.11.0b11](https://github.com/music-assistant/server/releases/tag/2.11.0b11)_

### 🚀 Features and enhancements

- Show the codec and bitrate on squeezelite players (by @lawrence-jeff in #8021)
- Replace a Sendspin next track that was already sent without a restart (by @maximmaxim345 in #8083)
- Allow moving the buffered next track on Sendspin players (by @maximmaxim345 in #8084)
- Keep an AirPlay speaker connected while Spotify Connect is paused (by @LewisSmallwood in #8143)
- Add iHeartRadio artist radio and live radio recommendations (by @OzGav in #8153)
- Load dev providers from several folders (by @jgruber in #8154)
- Let the owner choose when a shared account plays for others (by @marcelveldt in #8161)
- Let a Sonos speaker pause, resume and seek by itself in a WAV track (by @marcelveldt in #8167)
- Keep a sync group together while Spotify Connect is paused (by @marcelveldt in #8175)
- Let the owner of a shared account go first when someone else plays it (by @marcelveldt in #8177)
- Let a player pause, resume and seek by itself in a queue with crossfade (WAV) (by @marcelveldt in #8179)
- Let a player pause, resume and seek by itself in an MP3 track (by @marcelveldt in #8191)
- Rename the "Auto-select" volume and mute option to "Follow protocol" (by @marcelveldt in #8196)
- Let Edifier and other LinkPlay speakers use their own volume control (by @marcelveldt in #8197)
- Squeezelite: connect a player in its saved power state (by @danijel1124 in #8201)
- Show a player as paused while the AirPlay sender is paused (by @marcelveldt in #8205)
- Pause and seek on a Cast device itself when it plays track by track (by @marcelveldt in #8210)
- Remove the fixed content length setting: players get what they need by themselves (by @marcelveldt in #8211)
- Playback quality: pick a quality level per player instead of an output codec (by @marcelveldt in #8212)
- Show the right position after a seek made on a DLNA player itself (by @marcelveldt in #8213)
- Make the playback settings simpler to read (by @marcelveldt in #8217)
- Add a skip command for players (by @marcelveldt in #8218)
- Make a skip asked of Siri on a HomePod or Apple TV work (by @marcelveldt in #8219)
- Show a queue as paused on speakers that can't pause (by @marcelveldt in #8227)
- Playback quality: Sonos speakers default to lossless, uncompressed (by @marcelveldt in #8237)
- Playback quality: HEOS players default to lossless, uncompressed (by @marcelveldt in #8238)
- Playback quality: DLNA players default to lossless, uncompressed (by @marcelveldt in #8239)
- Playback quality: Squeezelite players default to lossless, uncompressed (by @marcelveldt in #8240)
- Playback quality: Cast devices play track by track in high quality, compressed by default (by @marcelveldt in #8241)
- Keep a Sonos sync group playing when its leader is removed (by @marcelveldt in #8244)
- Playback quality: Sonos S1 speakers default to lossless, uncompressed (by @marcelveldt in #8245)
- Group RSS podcasts under one Browse folder (by @balloob in #8254)
- Playback quality: a radio station at the compressed level shows its titles on a Sonos speaker (by @marcelveldt in #8259)
- Playback quality: flow mode plays lossless on a Sonos speaker (by @marcelveldt in #8262)
- Keep a Sonos sync group playing when its leader is taken out in the Sonos app (by @marcelveldt in #8263)
- Playback quality: send live sources to Sonos as MP3 instead of AAC (by @marcelveldt in #8277)
- Playback quality: keep radio playing on Sonos when the speaker ends a long lossless stream (by @marcelveldt in #8280)
- Play from another account when your Spotify account is playing on another device (by @marcelveldt in #8287)

### 🐛 Bugfixes

- Sync Audible audiobooks that have no cover image (by @MarvinSchenkel in #7993)
- Don't create dashboard displays for Chromecast Audio and Home Mini speakers (by @MarvinSchenkel in #7997)
- Credit plays and progress to the user who added the item to the queue (by @fmunkes in #8068)
- Spotify: halve the requests for opening and playing albums (by @MarvinSchenkel in #8136)
- Stop retrying a Sonos speaker that is part of another speaker's set (by @marcelveldt in #8170)
- Keep the queue on the track you jump to on a Sonos speaker (by @marcelveldt in #8174)
- Keep WiiM and Bose SoundTouch speakers at their own volume when AirPlay starts (by @marcelveldt in #8176)
- Fix ARD Sounds failing on every request (by @OzGav in #8182)
- Use the speaker's own volume control by default again (by @marcelveldt in #8183)
- Bump `aiosendspin` to 11.0.0 to fix silent line-in from idle Sendspin devices (by @maximmaxim345 in #8184)
- Keep a speaker at the volume its own control set while it plays over AirPlay (by @marcelveldt in #8187)
- Play podcast episodes from Spotify playlists instead of failing on them as tracks (by @joepadmiraal in #8188)
- Stop a Sonos in flow mode from replaying tracks at the end of a stream (by @MarvinSchenkel in #8194)
- Apply volume changes on a Sonos while it plays over AirPlay (by @marcelveldt in #8195)
- Fix the server stalling for minutes during the genre scan on large libraries (by @marcelveldt in #8199)
- Show why a WiiM stereo pair can not be added to another speaker's group (by @marcelveldt in #8203)
- Fix a sync group that keeps failing after its leader refused a member (by @marcelveldt in #8206)
- Fix missing now-playing info on Sendspin players for streams without a known length (by @marcelveldt in #8209)
- Show the right position when a DLNA player moves on to the next track (by @marcelveldt in #8214)

### 🎨 Frontend Changes

- Move what clicking or playing an item does to its own Tap & play settings page (by @marcelveldt in [#3356](https://github.com/music-assistant/frontend/pull/3356))
- Add a group player from one dialog (by @marcelveldt in [#3355](https://github.com/music-assistant/frontend/pull/3355))
- Save settings from one bar at the bottom of the page (by @marcelveldt in [#3354](https://github.com/music-assistant/frontend/pull/3354))
- Give a player's output protocols and player controls their own settings pages (by @marcelveldt in [#3352](https://github.com/music-assistant/frontend/pull/3352))
- Choose Standard or Expert in your profile, and keep Standard simpler (by @marcelveldt in [#3353](https://github.com/music-assistant/frontend/pull/3353))
- Add some setup wizard UI/UX improvements (by @pierosavi in [#3342](https://github.com/music-assistant/frontend/pull/3342))
- Unify the media detail page headers (by @pierosavi in [#3290](https://github.com/music-assistant/frontend/pull/3290))
- Show music sources in a list with columns, or as Marketplace cards (by @stvncode in [#3348](https://github.com/music-assistant/frontend/pull/3348))
- Browse the Marketplace from one toolbar, with smaller cards (by @stvncode in [#3347](https://github.com/music-assistant/frontend/pull/3347))
- Let the owner choose when a shared account plays for others (by @marcelveldt in [#3343](https://github.com/music-assistant/frontend/pull/3343))
- Open the top hit when you press Enter in search (by @pierosavi in [#3334](https://github.com/music-assistant/frontend/pull/3334))
- Keep the links in the Marketplace details together and send Get help to a community provider's issues (by @marcelveldt in [#3350](https://github.com/music-assistant/frontend/pull/3350))
- Wrap long option descriptions in settings dropdowns (by @marcelveldt in [#3351](https://github.com/music-assistant/frontend/pull/3351))
- Move the config sliders, checkboxes and action buttons to shadcn-vue (by @pierosavi in [#3336](https://github.com/music-assistant/frontend/pull/3336))
- Move the config list of text values to the shadcn-vue tags input (by @pierosavi in [#3340](https://github.com/music-assistant/frontend/pull/3340))
- Move the config text, number and password fields to shadcn-vue (by @pierosavi in [#3339](https://github.com/music-assistant/frontend/pull/3339))
- Move the config dropdowns to the shadcn-vue select (by @pierosavi in [#3338](https://github.com/music-assistant/frontend/pull/3338))
- Add config form validation and move the unsaved-changes dialog to shadcn-vue (by @pierosavi in [#3337](https://github.com/music-assistant/frontend/pull/3337))
- Keep PR automation working without `pull_request_target` (by @maximmaxim345 in [#3344](https://github.com/music-assistant/frontend/pull/3344))
- Playback quality: friendly names in the audio chain (by @marcelveldt in [#3368](https://github.com/music-assistant/frontend/pull/3368))
- Playback quality: a shorter format line in the audio chain (by @marcelveldt in [#3371](https://github.com/music-assistant/frontend/pull/3371))

### 🧰 Maintenance and dependency bumps

<details>
<summary>49 changes</summary>

- Chore(deps): Bump aiofiles from 24.1.0 to 25.1.0 (by @dependabot[bot] in #2773)
- Fetch Deezer podcast bookmarks once per library pass (by @OzGav in #8166)
- Tell the community provider template about each nightly and beta (by @marcelveldt in #8168)
- Fetch gPodder episode actions once per library pass (by @OzGav in #8169)
- Fetch Audiobookshelf listening progress once per library pass (by @OzGav in #8172)
- Show the real HomePod volume as soon as Music Assistant connects (by @marcelveldt in #8173)
- Keep playing the next track after a seek or a repeat on players that fetch files (by @marcelveldt in #8178)
- Keep PR automation working without `pull_request_target` (by @maximmaxim345 in #8185)
- Give the AI playlist cover tests more time on a slow test machine (by @marcelveldt in #8186)
- Bump alexapy to 1.37.0 (by @MarvinSchenkel in #8190)
- Give every stream a head start of 6 seconds instead of 10 (by @marcelveldt in #8198)
- Update airplay-cli to v0.5.19 (by @musicassistant-bot[bot] in #8200)
- Stop the speakers taken out of a playing group along with its leader (by @marcelveldt in #8204)
- Resume a paused queue from its pause after an announcement (by @marcelveldt in #8207)
- Make timing-dependent tests reliable (by @marcelveldt in #8208)
- Make the stream capacity tests independent of the test runner's speed (by @marcelveldt in #8215)
- Developer guide: when a provider moves to the community catalog (by @marcelveldt in #8216)
- Start quiet tracks on squeezelite players without a delay (by @marcelveldt in #8224)
- Let each player protocol tell whether its sync group can change leader without a restart (by @marcelveldt in #8228)
- Tidy the settings labels and explain greyed-out power options (by @marcelveldt in #8229)
- Let the stream of a sync group follow the group's leader (by @marcelveldt in #8230)
- Serve the queue of a Sonos-led sync group under the group's id (by @marcelveldt in #8231)
- Fix flaky play request deadline test (by @MarvinSchenkel in #8232)
- Keep a track starting fast after a player drops a request (by @marcelveldt in #8234)
- Show an AirPlay Receiver pause on Sonos speakers right away (by @marcelveldt in #8235)
- Keep a paused squeezelite player from playing again by itself (by @marcelveldt in #8236)
- Show the right position when a DLNA player starts again after a stop (by @marcelveldt in #8242)
- Start Spotify Connect streams without waiting for the volume sync (by @marcelveldt in #8243)
- Keep a track playing when a second speaker asks for the same file (by @marcelveldt in #8247)
- Update go-librespot to 0.10.7 and Snapcast to 0.35.0 (by @marcelveldt in #8249)
- Keep the position right when a Sonos speaker is paused right after a skip (by @marcelveldt in #8250)
- Let two speakers read a track with crossfade at the same time (by @marcelveldt in #8253)
- Show Jellyfin and Snapcast as stable again, and update the maintainers of three providers (by @marcelveldt in #8255)
- Remove unused status call from Spotify Connect's go-librespot client (by @marcelveldt in #8256)
- Clarify the Snapcast control script cleanup comment (by @marcelveldt in #8257)
- Handle Spotify Connect playback errors and a lost Spotify session (by @marcelveldt in #8258)
- Ask for the README next to the code to be kept up to date (by @marcelveldt in #8264)
- Play a track to its end when it is longer than its listed duration (by @marcelveldt in #8266)
- Players README: the full contract for player providers (by @marcelveldt in #8268)
- Keep a Sonos sync group in step when speakers are added or removed in the Sonos app (by @marcelveldt in #8269)
- Keep the position right after a Sonos leader change at the end of a track (by @marcelveldt in #8271)
- Keep a Sonos group playing when its leading speaker changes near the end of a track (by @marcelveldt in #8272)
- Send 16 bit audio to players for 16 bit and compressed sources (by @marcelveldt in #8275)
- Let players buffer further ahead for steadier playback (by @marcelveldt in #8276)
- Build FFmpeg without the non-free AAC library (by @marcelveldt in #8278)
- Keep crossfading on Sonos past the first ten tracks of a queue (by @marcelveldt in #8289)
- Remove a Sonos lint exception and an unused player helper (by @marcelveldt in #8291)
- Stop Sonos logging a warning for every MP3 track that plays fine (by @marcelveldt in #8292)
- Keep the queue moving past a short first track in flow mode (by @marcelveldt in #8293)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@LewisSmallwood, @MarvinSchenkel, @OzGav, @balloob, @danijel1124, @fmunkes, @jgruber, @joepadmiraal, @lawrence-jeff, @marcelveldt, @maximmaxim345, @pierosavi, @stvncode
