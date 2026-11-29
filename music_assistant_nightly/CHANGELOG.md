# [2.11.0.dev2026112903] - 29.11.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026112821](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026112821)_

### 🚀 Features and enhancements

- Play from another account when your Spotify account is playing on another device (by @marcelveldt in #8287)

### 🐛 Bugfixes

- Fix WebDAV setup failing for a share served at the server root (by @OzGav in #8295)

### 🧰 Maintenance and dependency bumps

<details>
<summary>4 changes</summary>

- Bring the cache README and the throttler docstrings in line with the code (by @marcelveldt in #8283)
- Remove a Sonos lint exception and an unused player helper (by @marcelveldt in #8291)
- Stop Sonos logging a warning for every MP3 track that plays fine (by @marcelveldt in #8292)
- Keep the queue moving past a short first track in flow mode (by @marcelveldt in #8293)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @marcelveldt


# [2.11.0.dev2026112821] - 28.11.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026112803](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026112803)_

### 🚀 Features and enhancements

- Group RSS podcasts under one Browse folder (by @balloob in #8254)
- Playback quality: send live sources to Sonos as MP3 instead of AAC (by @marcelveldt in #8277)
- Playback quality: keep radio playing on Sonos when the speaker ends a long lossless stream (by @marcelveldt in #8280)

### 🎨 Frontend Changes

- Playback quality: a shorter format line in the audio chain (by @marcelveldt in [#3371](https://github.com/music-assistant/frontend/pull/3371))

### 🧰 Maintenance and dependency bumps

<details>
<summary>10 changes</summary>

- Fix flaky play request deadline test (by @MarvinSchenkel in #8232)
- Play a track to its end when it is longer than its listed duration (by @marcelveldt in #8266)
- Players README: the full contract for player providers (by @marcelveldt in #8268)
- Keep a Sonos sync group in step when speakers are added or removed in the Sonos app (by @marcelveldt in #8269)
- Keep the position right after a Sonos leader change at the end of a track (by @marcelveldt in #8271)
- Keep a Sonos group playing when its leading speaker changes near the end of a track (by @marcelveldt in #8272)
- Send 16 bit audio to players for 16 bit and compressed sources (by @marcelveldt in #8275)
- Let players buffer further ahead for steadier playback (by @marcelveldt in #8276)
- Build FFmpeg without the non-free AAC library (by @marcelveldt in #8278)
- Keep crossfading on Sonos past the first ten tracks of a queue (by @marcelveldt in #8289)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @balloob, @marcelveldt


# [2.11.0.dev2026112803] - 28.11.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026112703](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026112703)_

### 🚀 Features and enhancements

- Replace a Sendspin next track that was already sent without a restart (by @maximmaxim345 in #8083)
- Allow moving the buffered next track on Sendspin players (by @maximmaxim345 in #8084)
- Playback quality: pick a quality level per player instead of an output codec (by @marcelveldt in #8212)
- Make the playback settings simpler to read (by @marcelveldt in #8217)
- Make a skip asked of Siri on a HomePod or Apple TV work (by @marcelveldt in #8219)
- Playback quality: Sonos speakers default to lossless, uncompressed (by @marcelveldt in #8237)
- Playback quality: HEOS players default to lossless, uncompressed (by @marcelveldt in #8238)
- Playback quality: DLNA players default to lossless, uncompressed (by @marcelveldt in #8239)
- Playback quality: Squeezelite players default to lossless, uncompressed (by @marcelveldt in #8240)
- Playback quality: Cast devices play track by track in high quality, compressed by default (by @marcelveldt in #8241)
- Keep a Sonos sync group playing when its leader is removed (by @marcelveldt in #8244)
- Playback quality: Sonos S1 speakers default to lossless, uncompressed (by @marcelveldt in #8245)
- Playback quality: a radio station at the compressed level shows its titles on a Sonos speaker (by @marcelveldt in #8259)
- Playback quality: flow mode plays lossless on a Sonos speaker (by @marcelveldt in #8262)
- Keep a Sonos sync group playing when its leader is taken out in the Sonos app (by @marcelveldt in #8263)

### 🐛 Bugfixes

- Don't create dashboard displays for Chromecast Audio and Home Mini speakers (by @MarvinSchenkel in #7997)
- Spotify: halve the requests for opening and playing albums (by @MarvinSchenkel in #8136)

### 🎨 Frontend Changes

- Playback quality: friendly names in the audio chain (by @marcelveldt in [#3368](https://github.com/music-assistant/frontend/pull/3368))
- Give the DSP page the same header as the other player settings pages (by @marcelveldt in [#3364](https://github.com/music-assistant/frontend/pull/3364))
- Keep the add button visible on phones in settings lists (by @stvncode in [#3366](https://github.com/music-assistant/frontend/pull/3366))
- Make the header of a settings page compact on a phone (by @marcelveldt in [#3367](https://github.com/music-assistant/frontend/pull/3367))
- Allow moving and removing the next track on Sendspin players (by @maximmaxim345 in [#3326](https://github.com/music-assistant/frontend/pull/3326))
- Tidy up the header of a player's settings page (by @marcelveldt in [#3357](https://github.com/music-assistant/frontend/pull/3357))
- Fix the Music Quiz dashboard on older Cast receivers (by @MarvinSchenkel in [#3345](https://github.com/music-assistant/frontend/pull/3345))
- Anchor long-press menus to the touch position (by @balloob in [#3362](https://github.com/music-assistant/frontend/pull/3362))
- Fix the Start setup button of a player overlapping the status icon on a phone (by @marcelveldt in [#3365](https://github.com/music-assistant/frontend/pull/3365))
- Fix settings pages claiming unsaved changes after jumping from another one (by @marcelveldt in [#3363](https://github.com/music-assistant/frontend/pull/3363))
- Fix settings pages being cut off after scrolling past the end (by @marcelveldt in [#3361](https://github.com/music-assistant/frontend/pull/3361))
- Add a combobox component and use it in the link alias dialog (by @pierosavi in [#3089](https://github.com/music-assistant/frontend/pull/3089))
- Ignore the release of the press that opened the item menu (by @pierosavi in [#3349](https://github.com/music-assistant/frontend/pull/3349))
- Update the Web player to sendspin-js 6.1.0 (by @maximmaxim345 in [#3346](https://github.com/music-assistant/frontend/pull/3346))
- Save the diagnostics settings and log levels from one save bar (by @marcelveldt in [#3359](https://github.com/music-assistant/frontend/pull/3359))
- Leave out the section heading when a settings form has only one section (by @marcelveldt in [#3358](https://github.com/music-assistant/frontend/pull/3358))

### 🧰 Maintenance and dependency bumps

<details>
<summary>20 changes</summary>

- Developer guide: when a provider moves to the community catalog (by @marcelveldt in #8216)
- Start quiet tracks on squeezelite players without a delay (by @marcelveldt in #8224)
- Let each player protocol tell whether its sync group can change leader without a restart (by @marcelveldt in #8228)
- Tidy the settings labels and explain greyed-out power options (by @marcelveldt in #8229)
- Let the stream of a sync group follow the group's leader (by @marcelveldt in #8230)
- Serve the queue of a Sonos-led sync group under the group's id (by @marcelveldt in #8231)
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

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @balloob, @marcelveldt, @maximmaxim345, @pierosavi, @stvncode
