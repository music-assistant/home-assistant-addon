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


# [2.12.0.dev2026122003] - 20.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026121903](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026121903)_

### 🚀 Features and enhancements

- BookOrbit: support optional API key authentication (by @justinwoodland in [#9082](https://github.com/music-assistant/server/pull/9082))
- Show Speaker A/B and other receiver settings for MusicCast receivers (by @fmunkes in [#9166](https://github.com/music-assistant/server/pull/9166))
- Show the audio input format and Surround AI of MusicCast receivers (by @fmunkes in [#9167](https://github.com/music-assistant/server/pull/9167))

### 🐛 Bugfixes

- Deezer: create playlists as private (by @jdaberkow in [#9168](https://github.com/music-assistant/server/pull/9168))
- Fix some Sounds episode numbering bugs (by @kieranhogg in [#9171](https://github.com/music-assistant/server/pull/9171))
- Play the playlists of a MusicMe library account (by @JulienDeveaux in [#9183](https://github.com/music-assistant/server/pull/9183))

### 🧰 Maintenance and dependency bumps

<details>
<summary>6 changes</summary>

- Rebuild the base images every week when Python or Debian has updates (by @marcelveldt in [#8973](https://github.com/music-assistant/server/pull/8973))
- Give every queue an id of its own (by @marcelveldt in [#9159](https://github.com/music-assistant/server/pull/9159))
- Start a track added to a cleared queue from its beginning (by @marcelveldt in [#9173](https://github.com/music-assistant/server/pull/9173))
- Music Quiz: restore the venue's own music on the venue's player (by @marcelveldt in [#9174](https://github.com/music-assistant/server/pull/9174))
- Snapcast: play a queue with the settings of the speaker that plays it (by @marcelveldt in [#9175](https://github.com/music-assistant/server/pull/9175))
- Play commands stay on the speaker they were sent to (by @marcelveldt in [#9176](https://github.com/music-assistant/server/pull/9176))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@JulienDeveaux, @fmunkes, @jdaberkow, @justinwoodland, @kieranhogg, @marcelveldt
