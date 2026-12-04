# [2.11.0rc1] - 04.12.2026

## 📦 RC Release

_Changes since [2.11.0b14](https://github.com/music-assistant/server/releases/tag/2.11.0b14)_

### ⚠ Breaking Changes

- Bump `aiosendspin` to 12.0.0 and remove legacy device management (by @maximmaxim345 in #8397)
- Guest accounts can no longer control players and queues (by @MarvinSchenkel in #8437)

### 🚀 Features and enhancements

- Add speaker calibration to the Sendspin provider (by @chrisuthe in #7976)
- Bug fixes for BBC Sounds (by @kieranhogg in #8192)
- Minor improvements to BBC Sounds (by @kieranhogg in #8193)
- Add recommended albums and playlists to Apple Music recommendations (by @slukedev in #8270)
- Add Spotify recently played albums and playlists row (by @bdunn44 in #8308)
- Show the song and program that play on ARD Sounds radio stations (by @jordiboehme in #8335)
- ARD Sounds: browse the shows by category (by @jordiboehme in #8342)
- Give Emby albums and artists their MusicBrainz ids (by @EspenOst in #8377)
- Preserve album disc subtitles from local file tags (by @tgorochowik in #8382)
- Take elapsed times with a fraction of a second from the models (by @MarvinSchenkel in #8399)
- Log when an artist found through a streaming link has another name on MusicBrainz (by @OzGav in #8400)
- Keep the fraction of a second in the playback position of queues and live sources (by @MarvinSchenkel in #8401)
- Add on-demand playback and catalogue search to Pandora (by @chrisuthe in #8406)
- Disable Pandora's high quality option for accounts without it (by @chrisuthe in #8407)
- Add a troubleshooter for playback problems to a player's settings (by @marcelveldt in #8410)
- Let WiiM and Sonos S1 speakers pause, resume and seek by themselves in a track (by @marcelveldt in #8412)
- Raumfeld: give a track its real length and let the speaker fetch it in parts when flow mode is off (by @marcelveldt in #8415)
- Replace the flow mode switch with a playback method setting (by @marcelveldt in #8416)
- Troubleshooter for music sources, plugins and more player problems (by @marcelveldt in #8420)
- Read all local files again after changing the album artist setting (by @marcelveldt in #8427)
- Troubleshoot with the help of AI (by @marcelveldt in #8428)
- Plex: add, remove and reorder playlist tracks (by @chrisuthe in #8430)
- Reorder tracks in Jellyfin playlists (by @MarvinSchenkel in #8440)
- Crossfade and the audio overlay follow the playback method (by @marcelveldt in #8441)
- Offer Sendspin Sync from the troubleshooter's out of sync step (by @chrisuthe in #8443)
- Play each track as a file of its own on Bluesound players by default (by @marcelveldt in #8445)
- AI radio follows the playback method (by @marcelveldt in #8446)
- Bump `aiosendspin` to 12.1.0 so a speaker can return to its stereo pair by itself (by @marcelveldt in #8447)
- Play announcements on Sendspin speakers without stopping the music (by @marcelveldt in #8450)
- A continuous stream keeps the sample rate of its first track (by @marcelveldt in #8453)
- Pause, resume and seek in podcast episodes and audiobooks on the speaker itself (by @marcelveldt in #8454)
- Start players on lossless WAV by default (by @marcelveldt in #8459)
- Let MPD players play track by track (by @marcelveldt in #8462)
- Remember the loudness of radio stations, podcasts and audiobooks after the first listen (by @marcelveldt in #8463)
- Play playlist songs from your other music services when their own service cannot play them (by @marcelveldt in #8475)
- Play an album from your other music services when its own service cannot play it (by @marcelveldt in #8476)
- Seeking on Sonos, DLNA and WiiM speakers no longer restarts the track (by @marcelveldt in #8483)
- Play track by track on every player that can (by @marcelveldt in #8490)
- Start playback sooner and keep the volume steady with Automatic volume normalization (by @marcelveldt in #8496)
- Set expectations when reporting a problem from the troubleshooter (by @marcelveldt in #8502)
- Sonos: lossless FLAC that can pause, seek and play gapless (by @marcelveldt in #8504)
- Seeking on Bluesound players no longer restarts the track (by @marcelveldt in #8505)
- Let Samsung WAM speakers play track by track (by @marcelveldt in #8506)
- Announcements play over the music in Sendspin groups with AirPlay speakers (by @marcelveldt in #8507)
- Seeking on Google Cast speakers no longer restarts the track (by @marcelveldt in #8511)
- Bluesound: lossless FLAC, also track by track (by @marcelveldt in #8514)
- Google Cast: lossless FLAC that can pause and seek (by @marcelveldt in #8519)

### 🐛 Bugfixes

- Keep Spotify Connect playback positions to the millisecond (by @ivbeck in #7541)
- Let Refresh item fix an artist that got another artist's MusicBrainz details (by @OzGav in #8267)
- Give each self-titled album its own folder in Local files (by @OzGav in #8294)
- Show the radio station's error message when it refuses to play (by @OzGav in #8344)
- Fix AirPlay speakers stuck on "password required" after a busy pairing attempt (by @MarvinSchenkel in #8371)
- Show the announcement volume setting a speaker really uses (by @marcelveldt in #8386)
- Fix the Sendspin position of sped up audiobooks and podcasts (by @maximmaxim345 in #8390)
- Keep a Sonos track playing when the speaker reports a hiccup it recovers from (by @marcelveldt in #8391)
- Keep the queue's progress when a second flow stream request drops (by @MarvinSchenkel in #8395)
- Clear a leftover AirPlay password when reconfiguring a player (by @MarvinSchenkel in #8396)
- Name a Sendspin group after the group player that holds it (by @chrisuthe in #8402)
- Keep the milliseconds of a Spotify Connect track's length (by @MarvinSchenkel in #8403)
- Keep queued tracks on an Endless Mix, and play a "Play next" album as a whole (by @marcelveldt in #8404)
- Retry connection if Jellyfin is initially unavailable (by @dmitryikh in #8408)
- Take the Pandora stream over when a station is looked up by id (by @chrisuthe in #8409)
- Fix a sync group staying 'playing' after another sync group takes its speakers (by @MarvinSchenkel in #8417)
- Keep guest accounts from changing their own username or password (by @MarvinSchenkel in #8418)
- Only serve SVG data for the SVG image format (by @MarvinSchenkel in #8419)
- WebDAV: only load artwork from inside the configured share (by @MarvinSchenkel in #8422)
- Fix Sendspin controls while Spotify Connect or a line-in plays (by @maximmaxim345 in #8423)
- Only add provider credentials to the provider's own artwork paths (by @MarvinSchenkel in #8425)
- Back off when refreshing the SoundCloud access token fails (by @MarvinSchenkel in #8434)
- Fix a new sync group losing a speaker that leads a playing group (by @JavanPoirier in #8456)
- Fix empty Spotify playlists when using your own Client ID (by @marcelveldt in #8461)
- Fix YouTube Music artist albums not loading (by @MarvinSchenkel in #8467)
- Spotify plays the next track gaplessly instead of briefly starting another song (by @marcelveldt in #8473)
- Keep only an explicit label from iHeartRadio (by @OzGav in #8477)
- Fix audio analysis waiting forever for providers that don't analyze tracks (by @MarvinSchenkel in #8480)
- Pressing play on a Sonos speaker after a pause continues the track instead of skipping it (by @marcelveldt in #8488)
- Fix pause on a Voice PE jumping back to the first track of a flow stream (by @MarvinSchenkel in #8494)
- Fix AirPlay audio going to the wrong speaker when two devices share a network name (by @marcelveldt in #8501)
- Keep the tracks you pick together when shuffle is on (by @marcelveldt in #8509)
- Fix empty Spotify playlists when Spotify leaves out the album of its songs (by @marcelveldt in #8513)
- Stop showing long descriptions as the album (by @marcelveldt in #8515)

### 🎨 Frontend Changes

- Pick the right plural form in background task schedule labels (by @OzGav in [#3372](https://github.com/music-assistant/frontend/pull/3372))
- Make the header of a provider's settings page compact on a phone (by @marcelveldt in [#3374](https://github.com/music-assistant/frontend/pull/3374))
- Add a troubleshooter for playback problems to a player's settings (by @marcelveldt in [#3389](https://github.com/music-assistant/frontend/pull/3389))
- Show "Add to the mix" when the queue plays a mix (by @marcelveldt in [#3388](https://github.com/music-assistant/frontend/pull/3388))
- Display disc subtitles in album track headings (by @tgorochowik in [#3375](https://github.com/music-assistant/frontend/pull/3375))
- Bump marked from 18.2.1 to 18.3.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3377](https://github.com/music-assistant/frontend/pull/3377))
- Bump dompurify from 3.4.17 to 3.5.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3381](https://github.com/music-assistant/frontend/pull/3381))
- Bump @vue/test-utils from 2.5.1 to 2.6.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3382](https://github.com/music-assistant/frontend/pull/3382))
- Bump vite from 8.3.8 to 8.4.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3384](https://github.com/music-assistant/frontend/pull/3384))
- Bump typescript-eslint from 8.73.0 to 8.74.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3379](https://github.com/music-assistant/frontend/pull/3379))
- Bump eslint from 10.15.0 to 10.16.0 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3383](https://github.com/music-assistant/frontend/pull/3383))
- Bump @tanstack/vue-form from 1.33.5 to 1.33.6 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3378](https://github.com/music-assistant/frontend/pull/3378))
- Bump vue-i18n from 11.4.23 to 11.4.24 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3386](https://github.com/music-assistant/frontend/pull/3386))
- Bump lint-staged from 17.6.1 to 17.6.2 (by @[dependabot[bot]](https://github.com/apps/dependabot) in [#3385](https://github.com/music-assistant/frontend/pull/3385))
- Make the header of a player's settings page compact on a phone (by @marcelveldt in [#3387](https://github.com/music-assistant/frontend/pull/3387))
- Show the crossfade button as unavailable when the player can not crossfade (by @marcelveldt in [#3404](https://github.com/music-assistant/frontend/pull/3404))
- Open Sendspin Sync from the troubleshooter's out of sync step (by @chrisuthe in [#3400](https://github.com/music-assistant/frontend/pull/3400))
- Set up the provider a provider needs first, and offer what builds on it (by @marcelveldt in [#3398](https://github.com/music-assistant/frontend/pull/3398))
- Add the Sendspin Sync page to line up speaker timing (by @chrisuthe in [#3277](https://github.com/music-assistant/frontend/pull/3277))
- Describe a problem in your own words in the troubleshooter (by @marcelveldt in [#3397](https://github.com/music-assistant/frontend/pull/3397))
- Show long player names as far as they fit (by @stvncode in [#3486](https://github.com/music-assistant/frontend/pull/3486))

### 🧰 Maintenance and dependency bumps

<details>
<summary>50 changes</summary>

- Stop using a podcast's website as its address (by @OzGav in #8274)
- Point DEVELOPMENT.md to the contributor docs (by @marcelveldt in #8297)
- Keep a library podcast's episode count up to date (by @OzGav in #8305)
- Tidy up method order in the player providers (by @OzGav in #8330)
- Tidy up method order in the remaining providers (by @OzGav in #8332)
- Play announcements to several speakers of one group at the same time (by @marcelveldt in #8384)
- Keep paused AirPlay speakers connected for the full pause timeout (by @marcelveldt in #8385)
- Wake the PR bot when someone writes to it (by @chrisuthe in #8387)
- Point developers to the end-to-end test lab (by @MarvinSchenkel in #8392)
- Split Pandora parsers into their own module (by @chrisuthe in #8405)
- Remember the exact length of every track once it has played (by @marcelveldt in #8411)
- Let a universal group go of a Cast speaker that another app took over (by @marcelveldt in #8413)
- Fix flaky Sonos hand-over test that timed the give-up on real time (by @MarvinSchenkel in #8424)
- Start a track at its beginning on WiiM and other LinkPlay speakers that play through DLNA (by @marcelveldt in #8429)
- Also read podcast episodes again when reading all local files again (by @marcelveldt in #8431)
- Keep the options of WebDAV and cloud file sources in line with Local files (by @marcelveldt in #8432)
- Add a second maintainer for nugs.net (by @marcelveldt in #8433)
- Let players declare their playback methods directly (by @marcelveldt in #8436)
- Show a storage location that went away as unavailable at once (by @marcelveldt in #8438)
- Tell the unmaintained providers about each server release (by @marcelveldt in #8439)
- Explain why the AI troubleshooter leaves out a suggested setting (by @marcelveldt in #8442)
- Bump the stable base image to 1.7.3 (by @MarvinSchenkel in #8444)
- Share the announcement mixing helpers of AirPlay with other players (by @marcelveldt in #8448)
- Start the next track from Music Assistant on players that play track by track (by @marcelveldt in #8452)
- Tell clients whether crossfade can be switched on for a queue (by @marcelveldt in #8455)
- Sendspin speakers remember the set they belong to (by @marcelveldt in #8457)
- Sendspin sets that were made elsewhere appear as one player (by @marcelveldt in #8458)
- Stop declaring an estimated length for a track stream (by @marcelveldt in #8460)
- Seek in every podcast episode of a queue, not only the first (by @marcelveldt in #8464)
- Send WAV to a Sonos speaker in 16 bit (by @marcelveldt in #8466)
- Ask for confirmation before resetting the library database (by @marcelveldt in #8470)
- Tidy the settings of sync and universal groups (by @marcelveldt in #8472)
- Declare the codecs, sample rates and bit depths of every player in one list (by @marcelveldt in #8474)
- Tidy the Playback settings (by @marcelveldt in #8479)
- Tidy up playing songs and albums from your other music services (by @marcelveldt in #8481)
- Use the new Home Assistant Link name (by @marcelveldt in #8482)
- Bose SoundTouch reports the track it plays from the start (by @marcelveldt in #8486)
- Keep a universal group playing when a speaker in it is paused on the device or goes offline (by @marcelveldt in #8487)
- Fix the remote access notice on the API docs page (by @marcelveldt in #8489)
- Fix flaky Sonos tests that depended on real time (by @marcelveldt in #8491)
- Test that an item no music service has is only looked up once a week (by @marcelveldt in #8492)
- Remember related audio for a better starting volume level (by @marcelveldt in #8495)
- Correct the volume level once while an item plays with Automatic normalization (by @marcelveldt in #8497)
- Faster starting volume estimate on large libraries (by @marcelveldt in #8498)
- Grey out the crossfade sample rate setting when it has no effect (by @marcelveldt in #8508)
- Update airplay-cli to v0.5.21 (by @musicassistant-bot[bot] in #8512)
- Measure AI Radio host loudness without the loudnorm filter (by @marcelveldt in #8516)
- Fix flaky stream slot reservation tests that depended on real time (by @marcelveldt in #8517)
- Run the pre-commit hooks in a worktree's own virtualenv (by @marcelveldt in #8518)
- Announce releases on Discord (by @marcelveldt in #8520)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@EspenOst, @JavanPoirier, @MarvinSchenkel, @OzGav, @bdunn44, @chrisuthe, @dmitryikh, @ivbeck, @jordiboehme, @kieranhogg, @marcelveldt, @maximmaxim345, @slukedev, @stvncode, @tanstack, @tgorochowik, @vue


# [2.11.0b14] - 30.11.2026

## 📦 Beta Release

_Changes since [2.11.0b13](https://github.com/music-assistant/server/releases/tag/2.11.0b13)_

### 🚀 Features and enhancements

- Keep a small playlist's share in a mixed queue once its songs were played this week (by @marcelveldt in #8378)

### 🐛 Bugfixes

- Keep the position and playing state steady while an announcement plays (by @acuntex in #8142)
- Fix Home Assistant sign-in when the External URL is not reachable from the add-on (by @marcelveldt in #8379)

### 🧰 Maintenance and dependency bumps

<details>
<summary>4 changes</summary>

- Stop two queue transfer tests from failing on a slow CI runner now and then (by @marcelveldt in #8374)
- Let a universal group go of a Sonos speaker that another app took over (by @marcelveldt in #8375)
- Use cached recommendations when refilling an Endless Mix (by @marcelveldt in #8376)
- Keep the end of a Spotify track with its own track on gapless albums (by @marcelveldt in #8381)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@acuntex, @marcelveldt


# [2.11.0b13] - 30.11.2026

## 📦 Beta Release

_Changes since [2.11.0b12](https://github.com/music-assistant/server/releases/tag/2.11.0b12)_

### 🚀 Features and enhancements

- Show the progress of each track on Google Cast devices in flow mode (by @marcelveldt in #8134)
- Connect Music Assistant to your AcoustID account (by @OzGav in #8181)
- Playback quality: show the setting on Snapcast players (by @marcelveldt in #8298)
- Playback quality: separate settings for radio and live sources (by @marcelveldt in #8299)
- Offer the lower slimproto sample rates to Squeezelite players below 44.1 kHz (by @shadow38 in #8300)
- Playback quality: a universal group follows the setting of each member (by @marcelveldt in #8301)
- Playback quality: Sendspin players use the setting instead of a preferred format (by @marcelveldt in #8302)
- Play DLNA speakers track by track when they support it (by @marcelveldt in #8303)
- Stop showing the output channel mode on a Sendspin bridge (by @marcelveldt in #8310)
- Playback quality: live sources lossless on Sonos (by @marcelveldt in #8314)
- Playback quality: universal group members lossless on Sonos (by @marcelveldt in #8320)
- Serve a track as a file with its exact length (by @marcelveldt in #8321)
- Give Spotify tracks their exact length on Cast speakers (by @marcelveldt in #8333)
- Remember the exact length of a track for the next time it plays (by @marcelveldt in #8337)
- Playback quality: WiiM players default to lossless, uncompressed (by @marcelveldt in #8340)
- Rename the Sendspin server when the server name changes (by @maximmaxim345 in #8347)

### 🐛 Bugfixes

- Keep a WiiM seek from jumping ahead by the previous stream's position (by @GoatsAndMonkeys in #7271)
- Show the episodes of CBC Listen shows that are only available in Canada (by @VerbalP in #8279)
- Sync OpenSubsonic library and album tracks without per-track lyrics fetches (by @jDmacD in #8286)
- Fix tracks that stop before their end on Google Cast speakers (by @marcelveldt in #8309)
- Fix a DLNA speaker playing an old next track after an announcement (by @marcelveldt in #8315)
- Fix a speaker that won't turn off while its sync group changes leader (by @marcelveldt in #8317)
- Fix Cast speakers playing tracks again after the queue has ended (by @marcelveldt in #8322)
- Discover Sendspin speakers on every local network (by @maximmaxim345 in #8346)
- Turn Smart Fades off on systems below its recommended hardware (by @marcelveldt in #8369)

### 🧰 Maintenance and dependency bumps

<details>
<summary>23 changes</summary>

- Bring the cache README and the throttler docstrings in line with the code (by @marcelveldt in #8283)
- Stop smart fades from speeding up a track when the next one has no beat to match (by @marcelveldt in #8304)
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

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@GoatsAndMonkeys, @MarvinSchenkel, @OzGav, @VerbalP, @jDmacD, @marcelveldt, @maximmaxim345, @shadow38
