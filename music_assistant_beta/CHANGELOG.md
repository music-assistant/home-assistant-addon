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


# [2.11.0rc5] - 09.12.2026

## 📦 RC Release

_Changes since [2.11.0rc4](https://github.com/music-assistant/server/releases/tag/2.11.0rc4)_

### 🚀 Features and enhancements

- Update Yandex Music Connect (Ynison) provider to v4.4.13: Ynison go-away handling and official-client alignment (by @trudenboy in #7220)
- Show Bluesound library playback as a Library source (by @Cyanogenbot in #7291)
- Update Zvuk Music provider to v1.8.12: Reorder playlist tracks (PLAYLIST_TRACKS_MOVE) (by @trudenboy in #8749)
- Local files: better titles, artists and track numbers for files without tags (by @marcelveldt in #8756)
- Local files: album and artist from the folder for files without those tags (by @marcelveldt in #8767)
- Local files: recognise an album without album tags through MusicBrainz (by @marcelveldt in #8777)
- Local files: a recognised album gets its track titles and artists from MusicBrainz (by @marcelveldt in #8785)

### 🐛 Bugfixes

- Show artist images in the statistics (by @stvncode in #8750)
- Keep syncing an Apple Music library when a rate limit follows a page that keeps timing out (by @MarvinSchenkel in #8758)
- Update Yandex Station provider to v1.8.1: skip link-local addresses when selecting Glagol host (by @trudenboy in #8760)
- Keep a Sendspin speaker that left its group out until the next play (by @maximmaxim345 in #8761)
- Show the new position on Sendspin displays after a seek in an external source (by @maximmaxim345 in #8762)
- Clear Sendspin artwork that belongs to another item (by @maximmaxim345 in #8763)
- Fix missing untrusted code warning when pairing Sendspin devices (by @maximmaxim345 in #8764)
- Report replays to the music service on speakers that fetch tracks as files (by @marcelveldt in #8766)
- Keep a Sendspin stereo pair together when one speaker switches groups (by @maximmaxim345 in #8771)
- Measure radio stations again on every play with Automatic volume normalization (by @marcelveldt in #8778)

### 🎨 Frontend Changes

- Show the log levels and Play & queue settings in columns on wide screens (by @OzGav in [#3602](https://github.com/music-assistant/frontend/pull/3602))
- Name each service in the detail page header on hover and focus (by @stvncode in [#3601](https://github.com/music-assistant/frontend/pull/3601))
- Show the services in the detail page header as icons only (by @stvncode in [#3599](https://github.com/music-assistant/frontend/pull/3599))
- Give Speaker sync a clearer, step-by-step look (by @stvncode in [#3600](https://github.com/music-assistant/frontend/pull/3600))
- Open a service's page from the provider icons in the banner (by @OzGav in [#3311](https://github.com/music-assistant/frontend/pull/3311))
- Add custom genre image upload and rendering (by @jozefKruszynski in [#2539](https://github.com/music-assistant/frontend/pull/2539))
- Show each analysis module's progress like a background task (by @stvncode in [#3595](https://github.com/music-assistant/frontend/pull/3595))
- Fit the failed tracks list on every screen (by @stvncode in [#3594](https://github.com/music-assistant/frontend/pull/3594))
- Show a music source's stage the same way everywhere (by @stvncode in [#3590](https://github.com/music-assistant/frontend/pull/3590))
- Rename Transfer queue to Move queue to (by @balloobbot in [#3584](https://github.com/music-assistant/frontend/pull/3584))
- Let a row of choice buttons fill its setting (by @OzGav in [#3603](https://github.com/music-assistant/frontend/pull/3603))
- Give the name of a setting the full width of its row (by @OzGav in [#3604](https://github.com/music-assistant/frontend/pull/3604))
- Centre the status icon and badges in background task rows (by @stvncode in [#3593](https://github.com/music-assistant/frontend/pull/3593))
- Stop Vuetify painting secondary fills teal (by @stvncode in [#3591](https://github.com/music-assistant/frontend/pull/3591))
- Make amber and blue pills readable in light mode (by @stvncode in [#3592](https://github.com/music-assistant/frontend/pull/3592))
- Use the primary blue for pills that showed up teal (by @stvncode in [#3588](https://github.com/music-assistant/frontend/pull/3588))
- Bring your browser's player back after Sendspin reloads (by @marcelveldt in [#3609](https://github.com/music-assistant/frontend/pull/3609))
- Wake Bot-MArley's gate on pushes (by @chrisuthe in [#3597](https://github.com/music-assistant/frontend/pull/3597))
- Bump actions/setup-node from 7.1.0 to 7.2.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3598](https://github.com/music-assistant/frontend/pull/3598))
- Remove unused InfoHeader and volume slider colour prop (by @stvncode in [#3589](https://github.com/music-assistant/frontend/pull/3589))

### 🧰 Maintenance and dependency bumps

<details>
<summary>27 changes</summary>

- Bump yandex-music to 3.2.3 for KION Music (v3.0.13) and Yandex Music (by @trudenboy in #8759)
- Make your own browser or app player available over remote access (by @marcelveldt in #8769)
- MusicBrainz: recognise an album by its track list (by @marcelveldt in #8770)
- Make more clock-based tests independent of machine load (by @marcelveldt in #8776)
- Explain in the streams README when a crossfade mode change takes effect (by @marcelveldt in #8779)
- Keep your own browser or app player available after a reconnect (by @marcelveldt in #8781)
- Bump aioslimproto to 3.6.13 (by @marcelveldt in #8782)
- Make the Sendspin timer tests independent of machine load (by @marcelveldt in #8783)
- Keep an AirPlay group playing when one of its speakers stops responding (by @marcelveldt in #8784)
- Make the native source skip test independent of machine load (by @marcelveldt in #8787)
- Play the original file from Jellyfin, without a server transcode (by @marcelveldt in #8788)
- Measure items without a loudness value under Measured loudness (by @marcelveldt in #8789)
- Correct the players controller README (by @marcelveldt in #8792)
- Correct the docstrings of the player models (by @marcelveldt in #8794)
- Make the player scenario texts match their tests (by @marcelveldt in #8795)
- Correct the docstrings and comments of the players controller (by @marcelveldt in #8797)
- Tidy up leftovers in the player tests (by @marcelveldt in #8804)
- Make the volume and idle power off tests independent of machine load (by @marcelveldt in #8805)
- Make the power and announcement parts of the players README easier to read (by @marcelveldt in #8807)
- Sort the player scenarios into chapters by topic (by @marcelveldt in #8810)
- Move the player model's helper functions to a file of their own (by @marcelveldt in #8811)
- Make the lock ordering part of the players README easier to follow (by @marcelveldt in #8815)
- Make the player tests check what their names say (by @marcelveldt in #8824)
- Make the player scenario tests check what their descriptions say (by @marcelveldt in #8825)
- Make the smart plug scenarios easier to read (by @marcelveldt in #8826)
- Make the group power-on scenarios easier to read (by @marcelveldt in #8827)
- Make the pause scenarios easier to read (by @marcelveldt in #8828)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Cyanogenbot, @MarvinSchenkel, @OzGav, @balloobbot, @chrisuthe, @jozefKruszynski, @marcelveldt, @maximmaxim345, @stvncode, @trudenboy
