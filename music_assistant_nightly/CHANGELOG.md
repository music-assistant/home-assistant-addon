# [2.12.0.dev2026122303] - 23.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026122203](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026122203)_

### ⚠ Breaking Changes

- Alexa provider is deprecated. Switch to Alexa Devices from the Community Catalog (by @OzGav in [#9181](https://github.com/music-assistant/server/pull/9181))

### 🚀 Features and enhancements

- Avoid track fade-outs when sampling CLAP windows (by @chrisuthe in [#9120](https://github.com/music-assistant/server/pull/9120))
- Spotify: Expose browse folders as Discover rows (by @ryanmac8 in [#9124](https://github.com/music-assistant/server/pull/9124))
- Normalize CLAP input windows to −26 LUFS for consistent sonic similarity (by @chrisuthe in [#9142](https://github.com/music-assistant/server/pull/9142))
- Keep the last three log files instead of one (by @PeterPablo in [#9163](https://github.com/music-assistant/server/pull/9163))
- Keep the music playing without a gap when the leading speaker leaves a group (by @marcelveldt in [#9234](https://github.com/music-assistant/server/pull/9234))
- Add an option to keep genres exactly as tagged (by @jozefKruszynski in [#9235](https://github.com/music-assistant/server/pull/9235))
- Press play on a Sonos speaker to resume a stopped queue (by @marcelveldt in [#9237](https://github.com/music-assistant/server/pull/9237))
- Improve strict matching (by @OzGav in [#9256](https://github.com/music-assistant/server/pull/9256))
- Play a stereo Sendspin speaker in stereo when it is combined with a subwoofer (by @marcelveldt in [#9262](https://github.com/music-assistant/server/pull/9262))
- Choose per player whether radio and live sources send track info too (by @marcelveldt in [#9271](https://github.com/music-assistant/server/pull/9271))
- Keep one volume level for a whole album the first time you play it (by @marcelveldt in [#9280](https://github.com/music-assistant/server/pull/9280))

### 🐛 Bugfixes

- Update Yandex Station to v1.9.2 and bump ya-passport-auth to 2.3.0 for inline Yandex providers (by @trudenboy in [#9141](https://github.com/music-assistant/server/pull/9141))
- Fix gaps between tracks on DLNA players (by @marcelveldt in [#9177](https://github.com/music-assistant/server/pull/9177))
- Play a Home Assistant TTS message once instead of as a radio station (by @marcelveldt in [#9178](https://github.com/music-assistant/server/pull/9178))
- Don't replay a radio stream that ended on Sonos speakers (by @marcelveldt in [#9179](https://github.com/music-assistant/server/pull/9179))
- TeddyCloud: option to skip the check of the SSL certificate (by @meiser79 in [#9187](https://github.com/music-assistant/server/pull/9187))
- Fix white noise on MPD players playing 24-bit uncompressed audio (by @MarvinSchenkel in [#9222](https://github.com/music-assistant/server/pull/9222))
- Resume Spotify Connect after announcements (by @MarvinSchenkel in [#9232](https://github.com/music-assistant/server/pull/9232))

### 🎨 Frontend Changes

- Hide alias, merge and restore defaults while genres are kept exactly as tagged (by @jozefKruszynski in [#3708](https://github.com/music-assistant/frontend/pull/3708))
- Add the album artists only filter to genre pages (by @OzGav in [#3724](https://github.com/music-assistant/frontend/pull/3724))
- Keep the now playing artwork steady during AI Radio host breaks (by @OzGav in [#3727](https://github.com/music-assistant/frontend/pull/3727))
- Add test ids to the move or join offer and the player bar's player button (by @marcelveldt in [#3740](https://github.com/music-assistant/frontend/pull/3740))
- Replace provider settings warning and loading controls (by @dmoo500 in [#3698](https://github.com/music-assistant/frontend/pull/3698))
- Ask in the pull request form for the issue or request a change is for (by @chrisuthe in [#3738](https://github.com/music-assistant/frontend/pull/3738))
- Replace Vuetify components in genre management (by @dmoo500 in [#3699](https://github.com/music-assistant/frontend/pull/3699))
- Show "Speaker" instead of "Center" when combining a speaker with a subwoofer (by @marcelveldt in [#3737](https://github.com/music-assistant/frontend/pull/3737))
- Update Release Drafter to 8.0.0 (by @marcelveldt in [#3707](https://github.com/music-assistant/frontend/pull/3707))
- Fit the settings of a multi-channel player to a stereo speaker with a subwoofer (by @marcelveldt in [#3734](https://github.com/music-assistant/frontend/pull/3734))
- Follow Bot-MArley's repo to its new name (by @chrisuthe in [#3735](https://github.com/music-assistant/frontend/pull/3735))
- Bump peter-evans/create-pull-request from 8.1.3 to 8.1.4 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3729](https://github.com/music-assistant/frontend/pull/3729))
- Bump actions/create-github-app-token from 3.4.0 to 3.5.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3728](https://github.com/music-assistant/frontend/pull/3728))

### 🧰 Maintenance and dependency bumps

<details>
<summary>12 changes</summary>

- Keep radio song info updating on an AirPlay group after its leading speaker leaves (by @marcelveldt in [#9227](https://github.com/music-assistant/server/pull/9227))
- Keep a Snapcast group's stream for the speakers that stay when their leader leaves (by @marcelveldt in [#9228](https://github.com/music-assistant/server/pull/9228))
- Show the right position at once when the leading speaker of a Sendspin group changes (by @marcelveldt in [#9229](https://github.com/music-assistant/server/pull/9229))
- Restore CodSpeed benchmarks on GitHub runners (by @MarvinSchenkel in [#9233](https://github.com/music-assistant/server/pull/9233))
- Bump actions/create-github-app-token from 3.4.0 to 3.5.0 (by @dependabot[bot] in [#9236](https://github.com/music-assistant/server/pull/9236))
- Hand a group over in one place when its AirPlay leader loses its stream (by @marcelveldt in [#9243](https://github.com/music-assistant/server/pull/9243))
- Pass enums as-is to config entries (by @marcelveldt in [#9246](https://github.com/music-assistant/server/pull/9246))
- Point to the Apple Home speaker access setting when an AirPlay speaker refuses to connect (by @marcelveldt in [#9264](https://github.com/music-assistant/server/pull/9264))
- Follow Bot-MArley's repo to its new name (by @chrisuthe in [#9269](https://github.com/music-assistant/server/pull/9269))
- Ask in the pull request form for the issue or request a change is for (by @chrisuthe in [#9272](https://github.com/music-assistant/server/pull/9272))
- Test the Sendspin leader hand-over with every kind of follower (by @marcelveldt in [#9274](https://github.com/music-assistant/server/pull/9274))
- Update airplay-cli to v0.5.32 (by @musicassistant-bot[bot] in [#9282](https://github.com/music-assistant/server/pull/9282))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @PeterPablo, @chrisuthe, @dmoo500, @jozefKruszynski, @marcelveldt, @meiser79, @ryanmac8, @trudenboy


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
