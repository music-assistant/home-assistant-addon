# [2.12.0.dev2026122203] - 22.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122112](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122112)_

### 🚀 Features and enhancements

- Turn the DSP input and output gains into Gain filters (by @maximmaxim345 in [#8349](https://github.com/music-assistant/server/pull/8349))
- Add a Safety Limiter to every DSP config by default (by @maximmaxim345 in [#8350](https://github.com/music-assistant/server/pull/8350))
- Restart playback once for DSP changes made during a restart (by @maximmaxim345 in [#8351](https://github.com/music-assistant/server/pull/8351))
- Play DSP changes without restarting the stream (by @maximmaxim345 in [#8352](https://github.com/music-assistant/server/pull/8352))
- Play DSP changes on Sendspin without restarting the group (by @maximmaxim345 in [#8353](https://github.com/music-assistant/server/pull/8353))
- Tell clients when a DSP change is heard (by @maximmaxim345 in [#8354](https://github.com/music-assistant/server/pull/8354))
- Add a DSP Loudness filter that follows the player's volume (by @maximmaxim345 in [#8355](https://github.com/music-assistant/server/pull/8355))
- Sync Hue lamps on Zigbee2MQTT without a Hue bridge (by @arno0392 in [#8555](https://github.com/music-assistant/server/pull/8555))
- Add an API command that returns the DSP configs of all players (by @fmunkes in [#9202](https://github.com/music-assistant/server/pull/9202))
- Reduce setup time for remote connections (by @MarvinSchenkel in [#9225](https://github.com/music-assistant/server/pull/9225))

### 🐛 Bugfixes

- Fix DSP Convolution filter level changing with the stream's sample rate (by @maximmaxim345 in [#8348](https://github.com/music-assistant/server/pull/8348))
- Show SiriusXM live song titles when the song actually plays (by @MarvinSchenkel in [#9073](https://github.com/music-assistant/server/pull/9073))
- Give each Pandora instance its own HTTP session (by @Rustam751 in [#9206](https://github.com/music-assistant/server/pull/9206))
- Fix YouTube Music Fast stream profile not starting tracks (by @MarvinSchenkel in [#9208](https://github.com/music-assistant/server/pull/9208))
- Show the newest Nugs.net shows first on an artist page (by @MarvinSchenkel in [#9209](https://github.com/music-assistant/server/pull/9209))
- Keep a speaker group playing when the AirPlay speaker leading it fails (by @marcelveldt in [#9216](https://github.com/music-assistant/server/pull/9216))
- Only follow stream URLs from radio playlists and keep URL inputs off local protocols (by @MarvinSchenkel in [#9218](https://github.com/music-assistant/server/pull/9218))
- Play from another source when the Plex server is offline (by @marcelveldt in [#9219](https://github.com/music-assistant/server/pull/9219))
- Open Home Assistant on a public URL for a sign-in from the External URL (by @Vivswan in [#9221](https://github.com/music-assistant/server/pull/9221))

### 🎨 Frontend Changes

- Add a loudness filter to the DSP settings (by @maximmaxim345 in [#3670](https://github.com/music-assistant/frontend/pull/3670))
- Send DSP changes while a slider moves and show when they apply (by @maximmaxim345 in [#3669](https://github.com/music-assistant/frontend/pull/3669))
- Remove the DSP input and output gain stages (by @maximmaxim345 in [#3668](https://github.com/music-assistant/frontend/pull/3668))
- Skip a redundant account lookup at sign-in (by @MarvinSchenkel in [#3706](https://github.com/music-assistant/frontend/pull/3706))
- Start remote connections while the web app loads (by @MarvinSchenkel in [#3704](https://github.com/music-assistant/frontend/pull/3704))
- Show Discover rows without waiting for listening history (by @MarvinSchenkel in [#3705](https://github.com/music-assistant/frontend/pull/3705))
- Switch to the speaker that got the queue when you take the leader out of a stopped group (by @marcelveldt in [#3696](https://github.com/music-assistant/frontend/pull/3696))
- Open Music Assistant faster from Home Assistant (by @MarvinSchenkel in [#3703](https://github.com/music-assistant/frontend/pull/3703))
- Show the player a live source belongs to in Browse (by @MarvinSchenkel in [#3700](https://github.com/music-assistant/frontend/pull/3700))
- Fix squeezed DSP sliders on phones and in narrow windows (by @maximmaxim345 in [#3683](https://github.com/music-assistant/frontend/pull/3683))
- Fix AI Radio "every N minutes" falling back to 60 after a save (by @MarvinSchenkel in [#3701](https://github.com/music-assistant/frontend/pull/3701))

### 🧰 Maintenance and dependency bumps

<details>
<summary>6 changes</summary>

- Bump aioslimproto from 3.6.14 to 3.7.0 in the music-assistant-libs group across 1 directory (by @dependabot[bot] in [#9193](https://github.com/music-assistant/server/pull/9193))
- Pace only the live sources that can run ahead of playback (by @marcelveldt in [#9217](https://github.com/music-assistant/server/pull/9217))
- Update airplay-cli to v0.5.31 (by @musicassistant-bot[bot] in [#9223](https://github.com/music-assistant/server/pull/9223))
- Fix flaky Soloist diagnostics test (by @MarvinSchenkel in [#9224](https://github.com/music-assistant/server/pull/9224))
- Credit Lokalise in the README (by @MarvinSchenkel in [#9231](https://github.com/music-assistant/server/pull/9231))
- Keep enum config defaults as enums in the streams settings (by @marcelveldt in [#9245](https://github.com/music-assistant/server/pull/9245))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @Rustam751, @Vivswan, @arno0392, @fmunkes, @marcelveldt, @maximmaxim345


# [2.12.0.dev2026122112] - 21.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122103](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122103)_

### 🚀 Features and enhancements

- Improve Smart Fades timing around vocals, beats and bass (by @maximmaxim345 in [#9126](https://github.com/music-assistant/server/pull/9126))

### 🐛 Bugfixes

- Skip untitled YouTube Music home sections in recommendations (by @Rustam751 in [#9205](https://github.com/music-assistant/server/pull/9205))
- Fix Local files sync failing after a folder is moved or renamed (by @MarvinSchenkel in [#9207](https://github.com/music-assistant/server/pull/9207))
- Let AI Radio segments play less often than once an hour (by @MarvinSchenkel in [#9211](https://github.com/music-assistant/server/pull/9211))
- Keep Smart Fades from ending a blend one bar early (by @MarvinSchenkel in [#9213](https://github.com/music-assistant/server/pull/9213))
- Apply dashboard settings to dashboards opened by URL (by @MarvinSchenkel in [#9214](https://github.com/music-assistant/server/pull/9214))

### 🧰 Maintenance and dependency bumps

<details>
<summary>7 changes</summary>

- Let live announcements register their own remote access channel (by @MarvinSchenkel in [#9154](https://github.com/music-assistant/server/pull/9154))
- Bump pyyaml from 6.0.3 to 6.0.5 (by @dependabot[bot] in [#9194](https://github.com/music-assistant/server/pull/9194))
- Bump async-upnp-client from 0.49.1 to 0.49.2 (by @dependabot[bot] in [#9196](https://github.com/music-assistant/server/pull/9196))
- Fix flaky Spotify provider proxy test on busy CI runners (by @MarvinSchenkel in [#9203](https://github.com/music-assistant/server/pull/9203))
- Keep PR labels a maintainer set by hand (by @MarvinSchenkel in [#9210](https://github.com/music-assistant/server/pull/9210))
- Install aiolibdatachannel from PyPI instead of building our fork (by @MarvinSchenkel in [#9212](https://github.com/music-assistant/server/pull/9212))
- Remove the obsolete Bose SoundTouch preset migration (by @MarvinSchenkel in [#9215](https://github.com/music-assistant/server/pull/9215))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @Rustam751, @maximmaxim345


# [2.12.0.dev2026122103] - 21.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122003](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122003)_

### 🚀 Features and enhancements

- Keep syncing Spotify playlists when the shared app is rate limited (by @OzGav in [#9182](https://github.com/music-assistant/server/pull/9182))
- Keep a group together when its leader is unchecked in the member list (by @marcelveldt in [#9186](https://github.com/music-assistant/server/pull/9186))
- Mark DRM protected SoundCloud tracks unavailable (by @robsonke in [#9192](https://github.com/music-assistant/server/pull/9192))

### 🐛 Bugfixes

- Fix the fanart.tv personal API key being ignored (by @OzGav in [#9184](https://github.com/music-assistant/server/pull/9184))
- Offer the tuner as the input a MusicCast zone switches to (by @fmunkes in [#9189](https://github.com/music-assistant/server/pull/9189))
- Free AmpliPi sources held by idle rooms when another room needs one (by @mcaulifn in [#9198](https://github.com/music-assistant/server/pull/9198))

### 🎨 Frontend Changes

- Properly categorize wma lossless codec and source quality priority (by @afeldman1 in [#3692](https://github.com/music-assistant/frontend/pull/3692))
- Migrate Remote Access settings to shadcn-vue (by @dmoo500 in [#3690](https://github.com/music-assistant/frontend/pull/3690))

### 🧰 Maintenance and dependency bumps

<details>
<summary>4 changes</summary>

- Moving music to another speaker moves the queue itself (by @marcelveldt in [#9180](https://github.com/music-assistant/server/pull/9180))
- Selecting another speaker's queue as a source moves the music over (by @marcelveldt in [#9185](https://github.com/music-assistant/server/pull/9185))
- Add tests for the MusicCast player provider (by @fmunkes in [#9190](https://github.com/music-assistant/server/pull/9190))
- ⬆️ Update base image to 1.7.5 (by @musicassistant-bot[bot] in [#9200](https://github.com/music-assistant/server/pull/9200))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @afeldman1, @dmoo500, @fmunkes, @marcelveldt, @mcaulifn, @robsonke
