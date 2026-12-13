# [2.11.0.dev2026121303] - 13.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121203](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121203)_

### 🚀 Features and enhancements

- Add missing player information to ListenBrainz scrobble reports (by @Tommatheussen in #8899)
- Turn Autoplay on by default (by @marcelveldt in #8917)
- Show fewer recommendation rows on the home screen by default (by @marcelveldt in #8918)
- Play the tracks you add before the Autoplay tracks (by @marcelveldt in #8929)

### 🐛 Bugfixes

- Guard the Home Assistant username auto-link (by @apophisnow in #7871)
- Alexa: let alexapy restore the saved Amazon session (by @arno0392 in #8890)
- Keep an album's details when one of its tracks is refreshed (by @OzGav in #8893)
- Match a combined artist credit to a track's separate artists (by @ryanmac8 in #8909)
- Avoid unnecessary Audible license requests when saving progress (by @ProjectProcrastinator in #8923)
- Prefer a library copy when resuming an audiobook (by @ProjectProcrastinator in #8927)
- Fix short gaps in Sendspin groups at the start of Spotify playback (by @marcelveldt in #8930)
- Keep audio flowing at crossfades into Spotify tracks (by @marcelveldt in #8931)
- Show album and track versions even when one music service fails (by @marcelveldt in #8935)
- Don't drop AirPlay speakers that are still on the network (by @marcelveldt in #8936)
- Fix slow artists list with the Album Artist filter (by @marcelveldt in #8937)
- Start an Endless Mix right away while a music service is rate limited (by @marcelveldt in #8938)
- Keep library views fast after a big sync or an unclean shutdown (by @marcelveldt in #8939)
- Fill in the release year for tracks already in your playlists (by @marcelveldt in #8947)

### 🎨 Frontend Changes

- Show Autoplay tracks in their own section below the queue (by @marcelveldt in [#3621](https://github.com/music-assistant/frontend/pull/3621))
- Show the release year column on narrower screens (by @marcelveldt in [#3623](https://github.com/music-assistant/frontend/pull/3623))

### 🧰 Maintenance and dependency bumps

<details>
<summary>13 changes</summary>

- Update NetEase Cloud Music provider maintainers (by @duanyudan86 in #8920)
- Share new Music Assistant playlists with all users by default (by @marcelveldt in #8928)
- Recognise more doorbell and notification clips as sound effects (by @marcelveldt in #8933)
- Clearer description for the artist play order setting (by @marcelveldt in #8940)
- Don't run AirPlay remote control commands as the user who started playback (by @marcelveldt in #8941)
- Open the Music Assistant app from an iPhone's AirPlay widget (by @marcelveldt in #8943)
- Fix WiiM showing as paused after stopping Chromecast playback (by @marcelveldt in #8944)
- Update airplay-cli to v0.5.27 (by @musicassistant-bot[bot] in #8945)
- Let AirPlay speakers join a playing group sooner (by @marcelveldt in #8949)
- Don't run background work as the user who triggered it (by @marcelveldt in #8951)
- Don't run commands from Snapcast, Sonos, Samsung WAM and MPD players as the user who connected them (by @marcelveldt in #8952)
- Clearer help texts for the power control and play media override settings (by @marcelveldt in #8954)
- Keep cached artwork for unchanged local files during a full re-read (by @OzGav in #8956)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@OzGav, @ProjectProcrastinator, @Tommatheussen, @apophisnow, @arno0392, @duanyudan86, @marcelveldt, @ryanmac8


# [2.11.0.dev2026121203] - 12.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121103](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121103)_

### 🐛 Bugfixes

- Link album tracks added after the album was matched on MusicBrainz (by @OzGav in #8768)
- Keep live radio now-playing info up to date on Sonos S1 (by @MarvinSchenkel in #8878)
- Update Yandex Music provider to v3.8.31: UGC similar artists and ID3v2 seek fixes (by @trudenboy in #8897)

### 🎨 Frontend Changes

- Show the sources of playlist tracks as an optional column (by @marcelveldt in [#3619](https://github.com/music-assistant/frontend/pull/3619))

### 🧰 Maintenance and dependency bumps

<details>
<summary>5 changes</summary>

- Bring an AirPlay stereo pair back into its group after a short dropout (by @marcelveldt in #8898)
- Faster seek and skip on AirPlay speakers in a Sendspin group (by @marcelveldt in #8906)
- Update airplay-cli to v0.5.25 (by @musicassistant-bot[bot] in #8914)
- Hide the Spotify recently played rows on the home screen by default (by @marcelveldt in #8915)
- Update the Hue Entertainment library to 0.6.2 (by @marcelveldt in #8916)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @marcelveldt, @trudenboy


# [2.11.0.dev2026121103] - 11.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121101](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121101)_

### 🎨 Frontend Changes

- Keep menus above the player bar (by @marcelveldt in [#3618](https://github.com/music-assistant/frontend/pull/3618))

### 🧰 Maintenance and dependency bumps

- Keep an AirPlay group playing when a stereo pair in it loses a speaker (by @marcelveldt in #8816)

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@marcelveldt
