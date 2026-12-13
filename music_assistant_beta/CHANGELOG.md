# [2.11.0rc8] - 13.12.2026

## 📦 RC Release

_Changes since [2.11.0rc7](https://github.com/music-assistant/server/releases/tag/2.11.0rc7)_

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


# [2.11.0rc7] - 12.12.2026

## 📦 RC Release

_Changes since [2.11.0rc6](https://github.com/music-assistant/server/releases/tag/2.11.0rc6)_

### 🐛 Bugfixes

- Link album tracks added after the album was matched on MusicBrainz (by @OzGav in #8768)
- Keep live radio now-playing info up to date on Sonos S1 (by @MarvinSchenkel in #8878)
- Alexa: ask the skill to start in French instead of only naming it (by @arno0392 in #8881)
- Update Yandex Music provider to v3.8.31: UGC similar artists and ID3v2 seek fixes (by @trudenboy in #8897)

### 🎨 Frontend Changes

- Keep menus above the player bar (by @marcelveldt in [#3618](https://github.com/music-assistant/frontend/pull/3618))
- Show the sources of playlist tracks as an optional column (by @marcelveldt in [#3619](https://github.com/music-assistant/frontend/pull/3619))

### 🧰 Maintenance and dependency bumps

<details>
<summary>7 changes</summary>

- Keep an AirPlay group playing when a stereo pair in it loses a speaker (by @marcelveldt in #8816)
- Show Sonos home theater options only on soundbars and the Amp (by @marcelveldt in #8892)
- Bring an AirPlay stereo pair back into its group after a short dropout (by @marcelveldt in #8898)
- Faster seek and skip on AirPlay speakers in a Sendspin group (by @marcelveldt in #8906)
- Update airplay-cli to v0.5.25 (by @musicassistant-bot[bot] in #8914)
- Hide the Spotify recently played rows on the home screen by default (by @marcelveldt in #8915)
- Update the Hue Entertainment library to 0.6.2 (by @marcelveldt in #8916)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @arno0392, @marcelveldt, @trudenboy


# [2.11.0rc6] - 11.12.2026

## ⚠️ Important Notes

This release fixes security issues in orjson, the JSON library Music Assistant uses, that were publicly disclosed today ([details](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)). Please update as soon as possible.

---

## 📦 RC Release

_Changes since [2.11.0rc5](https://github.com/music-assistant/server/releases/tag/2.11.0rc5)_

### 🚀 Features and enhancements

- Share smart playlists with your household, like built-in playlists (by @MarvinSchenkel in #8774)
- Apply a Discover row's filters when browsing it in full (by @pierosavi in #8780)
- Local files: complete an album with missing tags through MusicBrainz (by @marcelveldt in #8812)
- Hide the playback quality setting of Sendspin over Squeezelite (by @MarvinSchenkel in #8833)
- Update Sendspin over Cast to Sendspin 1.0.0-rc2 (by @maximmaxim345 in #8846)
- Refresh the Plex Discover rows after a library change is synced (by @RyanAtTanagra in #8848)
- Yandex Music Connect (Ynison): add volume sync and harden WebSocket client (by @trudenboy in #8855)
- Playing a track keeps the queue only while it is in use (by @marcelveldt in #8884)

### 🐛 Bugfixes

- Keep a WiiM that plays over Squeezelite in its sync group (by @MarvinSchenkel in #8772)
- Play the opening intro and first transition of an AI Radio show (by @MarvinSchenkel in #8773)
- Drop playlist artwork the built-in provider refuses to serve (by @ryanmac8 in #8775)
- Skip tracks in a Spotify Connect session on WiiM speakers (by @mjcumming in #8831)
- Identify more albums on MusicBrainz by their barcode (by @OzGav in #8832)
- Correct a WiiM start that steps after it was measured, instead of restarting its stream (by @MarvinSchenkel in #8835)
- Keep Sendspin line-in pitch steady after network stalls (by @maximmaxim345 in #8836)
- Keep the Sendspin stream running on seeks and skips (by @maximmaxim345 in #8842)
- Fix builtin playlist tracks playing from the wrong Local files source while a share is down (by @MarvinSchenkel in #8845)
- Keep Cast speakers in sync on the new Sendspin Cast receiver (by @maximmaxim345 in #8849)
- Keep an enabled admin when admins disable or delete each other (by @ashtonian in #8864)
- Find songs on your other local sources when migrating a playlist (by @marcelveldt in #8865)
- Keep the next track playing when a speaker group gets a new leader (by @marcelveldt in #8868)
- Point Sendspin pairing texts at setting the player up again (by @maximmaxim345 in #8876)
- Keep track names whole when a dash sits inside brackets (by @OzGav in #8877)
- Ask password-protected Macs for their AirPlay password instead of a pairing code (by @MarvinSchenkel in #8879)
- Fix pause being ignored on WiiM while a track loads (by @MarvinSchenkel in #8880)
- Use the patched meteorjson fork in place of orjson (by @marcelveldt in #8883)

### 🎨 Frontend Changes

- Remove sidebar shortcuts to deleted items (by @MarvinSchenkel in [#3611](https://github.com/music-assistant/frontend/pull/3611))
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
<summary>53 changes</summary>

- Use fewer MusicBrainz requests when an album is opened by its MusicBrainz id (by @marcelveldt in #8705)
- Check the chime address and the player access of two player commands (by @marcelveldt in #8790)
- Keep playlists in your Endless Mix when their service is briefly unavailable (by @marcelveldt in #8791)
- Bring the player queues README in line with the code (by @marcelveldt in #8793)
- Bring the demo player provider template up to date (by @marcelveldt in #8796)
- Keep saved queues longer than 30 days (by @marcelveldt in #8798)
- Resume a switched-off player only once when auto play is on (by @marcelveldt in #8799)
- Play each track of a genre only once (by @marcelveldt in #8800)
- Fix "Play next", "Move to end" and "Remove" on a stopped queue (by @marcelveldt in #8801)
- Switching shuffle off puts the queue back in its original order (by @marcelveldt in #8802)
- Show a newly formed speaker group right away instead of after two seconds (by @marcelveldt in #8803)
- Fix the position of a repeating track on players that play one continuous stream (by @marcelveldt in #8806)
- Tidy up the player queue tests (by @marcelveldt in #8808)
- Test that saved queues keep restoring after an upgrade (by @marcelveldt in #8809)
- Remember "play next" picks and the Smart Fades order after a restart (by @marcelveldt in #8813)
- Add tests that keep the queue's usage policy guards in place (by @marcelveldt in #8814)
- Show a clear message when a queue item can no longer be moved or removed (by @marcelveldt in #8817)
- Split two long player state methods into smaller parts (by @marcelveldt in #8818)
- Remove unused code from the player models and controller (by @marcelveldt in #8819)
- Tidy up small parts of the players controller (by @marcelveldt in #8820)
- Log the full error when a clean-up step of a player fails (by @marcelveldt in #8821)
- Make the code that starts a queue easier to follow (by @marcelveldt in #8822)
- Tidy up the player grouping code (by @marcelveldt in #8823)
- Clearer descriptions of the player queue commands in the API docs (by @marcelveldt in #8837)
- Tidy up the player queues code (by @marcelveldt in #8838)
- Write the shared rules of the player queue once (by @marcelveldt in #8839)
- Tidy up how announcements remember and restore what a player was doing (by @marcelveldt in #8840)
- Move the queue's handling of ended and lost streams into a file of its own (by @marcelveldt in #8841)
- Move the sleep timer of the player queue into a file of its own (by @marcelveldt in #8843)
- Keep the player queue's stream slot rules in one place (by @marcelveldt in #8844)
- Fix flaky Snapcast play-out test (by @MarvinSchenkel in #8847)
- Keep the "play next" picks when the Music Quiz gives a queue back (by @marcelveldt in #8850)
- Open an issue when a provider is ready to move to the community catalog (by @marcelveldt in #8851)
- Move MSX Bridge, FastMCP Server and Yandex Smart Home to the community catalog (by @marcelveldt in #8852)
- Let providers declare protocol and bridge capabilities (by @marcelveldt in #8853)
- Move and restore a queue's content through one shared step (by @marcelveldt in #8854)
- Tell three doubled player scenarios once (by @marcelveldt in #8856)
- Remove an unused playback hook from the player model (by @marcelveldt in #8857)
- Keep live audio source sessions in a part of their own in the players controller (by @marcelveldt in #8858)
- Use one name in the code for a player's own output (by @marcelveldt in #8859)
- Make the player lock tests wait for the command instead of a fixed time (by @marcelveldt in #8860)
- Make the player queue tracker easier to read (by @marcelveldt in #8861)
- Work out the playing position of the player queue in one place (by @marcelveldt in #8862)
- No false 'running out of audio' warning for a Sonos speaker that plays on (by @marcelveldt in #8866)
- Less stutter risk during Local files metadata updates of big artists (by @marcelveldt in #8867)
- Log where an HLS segment gets stuck on its way to the speaker (by @marcelveldt in #8869)
- Local files: look up albums in folders named like "Hits Vol. 2" on MusicBrainz (by @marcelveldt in #8870)
- Reach MusicBrainz the same way from every part of the server (by @marcelveldt in #8871)
- Test that a Sendspin bridged speaker follows a new group leader (by @maximmaxim345 in #8875)
- Let a manual release choose its base image (by @marcelveldt in #8885)
- Release candidates from their own rc branch, so stable stays the stable line (by @marcelveldt in #8886)
- Make 3 seconds the shortest crossfade duration (by @marcelveldt in #8888)
- Keep audio inputs out of Home Assistant and the player list (by @marcelveldt in #8889)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @RyanAtTanagra, @VerbalP, @ashtonian, @marcelveldt, @maximmaxim345, @mjcumming, @pierosavi, @ryanmac8, @trudenboy
