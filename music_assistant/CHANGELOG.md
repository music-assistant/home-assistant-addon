# [2.10.16] - 10.12.2026

## ⚠️ Important Notes

This release fixes security issues in orjson, the JSON library Music Assistant uses, that were publicly disclosed today ([details](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)). Please update as soon as possible.

---

## 📦 Stable Release

_Changes since [2.10.15](https://github.com/music-assistant/server/releases/tag/2.10.15)_

### 🐛 Bugfixes

- Use the patched meteorjson fork in place of orjson (by @marcelveldt in #8883)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@marcelveldt


# [2.10.15] - 02.12.2026

## ⚠️ Important Notes

This is the last patch release of 2.10! Version 2.11 lands on December 16th, and we're throwing a release party at 21:00 CET. Keep an eye on the socials to join.

---

## 📦 Stable Release

_Changes since [2.10.14](https://github.com/music-assistant/server/releases/tag/2.10.14)_

### 🐛 Bugfixes

- Keep a WiiM seek from jumping ahead by the previous stream's position (by @GoatsAndMonkeys in #7271)
- Give each self-titled album its own folder in Local files (by @OzGav in #8294)
- Fix WebDAV setup failing for a share served at the server root (by @OzGav in #8295)
- Turn Smart Fades off on systems below its recommended hardware (by @marcelveldt in #8369)
- Back off when refreshing the SoundCloud access token fails (by @MarvinSchenkel in #8434)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@GoatsAndMonkeys, @MarvinSchenkel, @OzGav, @marcelveldt


# [2.10.14] - 27.11.2026

## 📦 Stable Release

_Changes since [2.10.13](https://github.com/music-assistant/server/releases/tag/2.10.13)_

### 🚀 Features and enhancements

- Sync uploaded YouTube Music music into the library (by @MarvinSchenkel in #8114)

### 🐛 Bugfixes

- Decode HTML entities in radio stream titles (by @zackwag in #7868)
- Stop an announcement to an AirPlay group from resuming the old queue (by @MarvinSchenkel in #7959)
- Sync Audible audiobooks that have no cover image (by @MarvinSchenkel in #7993)
- Keep HEOS groups in sync after the controller reconnects (by @MarvinSchenkel in #7994)
- Add a Bluesound player that doesn't answer at startup as unavailable (by @MarvinSchenkel in #7995)
- Keep adding Bluesound players when a stereo pair speaker has no presets (by @MarvinSchenkel in #7996)
- Don't create dashboard displays for Chromecast Audio and Home Mini speakers (by @MarvinSchenkel in #7997)
- Stop the queue when another device takes over Spotify playback (by @MarvinSchenkel in #8007)
- Keep a group playing when a play request on one of its speakers cannot start (by @marcelveldt in #8019)
- Keep Spotify Connect paused when a speaker reopens its stream (by @marcelveldt in #8049)
- Deezer: fix audiobooks stopping after the first chapter (by @jdaberkow in #8054)
- Fix missing last track when a CUE sheet lists one file per track (by @OzGav in #8057)
- Fix the AirPlay Receiver sometimes not starting or stopping playback (by @marcelveldt in #8065)
- MusicCast: don't show the previous track's info while on an input like TV (by @fmunkes in #8067)
- Fix Sendspin player takeover for legacy clients with a lowercase MAC id (by @MarvinSchenkel in #8073)
- Fix Apple Music start delay that grows with track length (by @MarvinSchenkel in #8099)
- Check a radio station again after its address could not be reached (by @OzGav in #8100)
- Fix playback stopping when the next track changes right after a track starts (by @maximmaxim345 in #8101)
- Stop an AirPlay play echo during group setup from resuming the old queue (by @MarvinSchenkel in #8103)
- Let Cast speakers in a Sendspin group play short sounds from the start (by @marcelveldt in #8119)
- Fix Spotify Connect hanging after a stop with go-librespot (by @marcelveldt in #8127)
- Fix Spotify Connect staying silent when playback starts outside the Spotify app (by @marcelveldt in #8129)
- Keep syncing YouTube Music tracks when an upload can't be resolved (by @chrisuthe in #8130)
- Keep yt-dlp up to date for YouTube Music (by @MarvinSchenkel in #8137)
- Fix short audio gaps in live inputs when the server briefly stalls (by @MarvinSchenkel in #8138)
- Keep WiiM and Bose SoundTouch speakers at their own volume when AirPlay starts (by @marcelveldt in #8176)
- Bump `aiosendspin` to 11.0.0 to fix silent line-in from idle Sendspin devices (by @maximmaxim345 in #8184)
- Play podcast episodes from Spotify playlists instead of failing on them as tracks (by @joepadmiraal in #8188)

### 🧰 Maintenance and dependency bumps

- Keep the control connection to HomePods and Apple TVs open (by @marcelveldt in #8145)
- Remove CodSpeed benchmarks (by @MarvinSchenkel in #8146)
- Update airplay-cli to v0.5.19 (by @musicassistant-bot[bot] in #8200)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @chrisuthe, @fmunkes, @jdaberkow, @joepadmiraal, @marcelveldt, @maximmaxim345, @zackwag
