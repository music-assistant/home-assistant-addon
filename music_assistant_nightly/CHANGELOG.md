# [2.11.0.dev2026120103] - 01.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026113003](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026113003)_

### 🚀 Features and enhancements

- Show the progress of each track on Google Cast devices in flow mode (by @marcelveldt in #8134)
- Connect Music Assistant to your AcoustID account (by @OzGav in #8181)
- Bug fixes for BBC Sounds (by @kieranhogg in #8192)
- Minor improvements to BBC Sounds (by @kieranhogg in #8193)
- Add recommended albums and playlists to Apple Music recommendations (by @slukedev in #8270)
- Offer the lower slimproto sample rates to Squeezelite players below 44.1 kHz (by @shadow38 in #8300)
- Playback quality: universal group members lossless on Sonos (by @marcelveldt in #8320)
- Serve a track as a file with its exact length (by @marcelveldt in #8321)
- Give Spotify tracks their exact length on Cast speakers (by @marcelveldt in #8333)
- Remember the exact length of a track for the next time it plays (by @marcelveldt in #8337)
- Playback quality: WiiM players default to lossless, uncompressed (by @marcelveldt in #8340)
- ARD Sounds: browse the shows by category (by @jordiboehme in #8342)
- Rename the Sendspin server when the server name changes (by @maximmaxim345 in #8347)
- Keep a small playlist's share in a mixed queue once its songs were played this week (by @marcelveldt in #8378)
- Make the Endless Mix more varied and less obscure (by @marcelveldt in #8380)

### 🐛 Bugfixes

- Keep a WiiM seek from jumping ahead by the previous stream's position (by @GoatsAndMonkeys in #7271)
- Keep the position and playing state steady while an announcement plays (by @acuntex in #8142)
- Show the episodes of CBC Listen shows that are only available in Canada (by @VerbalP in #8279)
- Fix a speaker that won't turn off while its sync group changes leader (by @marcelveldt in #8317)
- Discover Sendspin speakers on every local network (by @maximmaxim345 in #8346)
- Turn Smart Fades off on systems below its recommended hardware (by @marcelveldt in #8369)
- Fix Home Assistant sign-in when the External URL is not reachable from the add-on (by @marcelveldt in #8379)

### 🧰 Maintenance and dependency bumps

<details>
<summary>27 changes</summary>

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
- Stop two queue transfer tests from failing on a slow CI runner now and then (by @marcelveldt in #8374)
- Let a universal group go of a Sonos speaker that another app took over (by @marcelveldt in #8375)
- Use cached recommendations when refilling an Endless Mix (by @marcelveldt in #8376)
- Keep the end of a Spotify track with its own track on gapless albums (by @marcelveldt in #8381)
- Play announcements to several speakers of one group at the same time (by @marcelveldt in #8384)
- Wake the PR bot when someone writes to it (by @chrisuthe in #8387)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@GoatsAndMonkeys, @MarvinSchenkel, @OzGav, @VerbalP, @acuntex, @chrisuthe, @jordiboehme, @kieranhogg, @marcelveldt, @maximmaxim345, @shadow38, @slukedev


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
