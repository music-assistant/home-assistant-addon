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


# [2.11.0.dev2026121101] - 11.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121003](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121003)_

### 🚀 Features and enhancements

- Share smart playlists with your household, like built-in playlists (by @MarvinSchenkel in #8774)
- Refresh the Plex Discover rows after a library change is synced (by @RyanAtTanagra in #8848)
- Yandex Music Connect (Ynison): add volume sync and harden WebSocket client (by @trudenboy in #8855)
- Playing a track keeps the queue only while it is in use (by @marcelveldt in #8884)

### 🐛 Bugfixes

- Drop playlist artwork the built-in provider refuses to serve (by @ryanmac8 in #8775)
- Fix builtin playlist tracks playing from the wrong Local files source while a share is down (by @MarvinSchenkel in #8845)
- Keep an enabled admin when admins disable or delete each other (by @ashtonian in #8864)
- Keep the next track playing when a speaker group gets a new leader (by @marcelveldt in #8868)
- Point Sendspin pairing texts at setting the player up again (by @maximmaxim345 in #8876)
- Keep track names whole when a dash sits inside brackets (by @OzGav in #8877)
- Ask password-protected Macs for their AirPlay password instead of a pairing code (by @MarvinSchenkel in #8879)
- Fix pause being ignored on WiiM while a track loads (by @MarvinSchenkel in #8880)
- Alexa: ask the skill to start in French instead of only naming it (by @arno0392 in #8881)
- Use the patched meteorjson fork in place of orjson (by @marcelveldt in #8883)

### 🎨 Frontend Changes

- Use Discover's scroll rows for the marketplace suggestions (by @pierosavi in [#3606](https://github.com/music-assistant/frontend/pull/3606))
- Share smart playlists with your household, like built-in playlists (by @MarvinSchenkel in [#3607](https://github.com/music-assistant/frontend/pull/3607))
- Let members add to playlists they can edit (by @VerbalP in [#3615](https://github.com/music-assistant/frontend/pull/3615))
- Keep a smart playlist's track limit when you edit its rules (by @MarvinSchenkel in [#3612](https://github.com/music-assistant/frontend/pull/3612))
- Keep a Discover row's filters on its View all page (by @pierosavi in [#3608](https://github.com/music-assistant/frontend/pull/3608))
- Let the server decide how Play now plays from an item's menu (by @marcelveldt in [#3617](https://github.com/music-assistant/frontend/pull/3617))
- Keep Play now in a track's menu with the automatic play default (by @marcelveldt in [#3616](https://github.com/music-assistant/frontend/pull/3616))
- Show info in the menu of a radio station (by @marcelveldt in [#3614](https://github.com/music-assistant/frontend/pull/3614))

### 🧰 Maintenance and dependency bumps

<details>
<summary>13 changes</summary>

- Use fewer MusicBrainz requests when an album is opened by its MusicBrainz id (by @marcelveldt in #8705)
- Remove an unused playback hook from the player model (by @marcelveldt in #8857)
- Keep live audio source sessions in a part of their own in the players controller (by @marcelveldt in #8858)
- Use one name in the code for a player's own output (by @marcelveldt in #8859)
- No false 'running out of audio' warning for a Sonos speaker that plays on (by @marcelveldt in #8866)
- Log where an HLS segment gets stuck on its way to the speaker (by @marcelveldt in #8869)
- Reach MusicBrainz the same way from every part of the server (by @marcelveldt in #8871)
- Test that a Sendspin bridged speaker follows a new group leader (by @maximmaxim345 in #8875)
- Let a manual release choose its base image (by @marcelveldt in #8885)
- Release candidates from their own rc branch, so stable stays the stable line (by @marcelveldt in #8886)
- Make 3 seconds the shortest crossfade duration (by @marcelveldt in #8888)
- Keep audio inputs out of Home Assistant and the player list (by @marcelveldt in #8889)
- Show Sonos home theater options only on soundbars and the Amp (by @marcelveldt in #8892)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @RyanAtTanagra, @VerbalP, @arno0392, @ashtonian, @marcelveldt, @maximmaxim345, @pierosavi, @ryanmac8, @trudenboy
