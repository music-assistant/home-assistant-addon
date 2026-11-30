# [2.11.0.dev2026113003] - 30.11.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026112903](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026112903)_

### 🚀 Features and enhancements

- Playback quality: show the setting on Snapcast players (by @marcelveldt in #8298)
- Playback quality: separate settings for radio and live sources (by @marcelveldt in #8299)
- Playback quality: a universal group follows the setting of each member (by @marcelveldt in #8301)
- Playback quality: Sendspin players use the setting instead of a preferred format (by @marcelveldt in #8302)
- Play DLNA speakers track by track when they support it (by @marcelveldt in #8303)
- Stop showing the output channel mode on a Sendspin bridge (by @marcelveldt in #8310)
- Playback quality: live sources lossless on Sonos (by @marcelveldt in #8314)

### 🐛 Bugfixes

- Sync OpenSubsonic library and album tracks without per-track lyrics fetches (by @jDmacD in #8286)
- Fix tracks that stop before their end on Google Cast speakers (by @marcelveldt in #8309)
- Fix a DLNA speaker playing an old next track after an announcement (by @marcelveldt in #8315)
- Fix Cast speakers playing tracks again after the queue has ended (by @marcelveldt in #8322)

### 🧰 Maintenance and dependency bumps

- Stop smart fades from speeding up a track when the next one has no beat to match (by @marcelveldt in #8304)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@jDmacD, @marcelveldt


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
