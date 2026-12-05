# [2.11.0.dev2026120517] - 05.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026120503](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026120503)_

### 🚀 Features and enhancements

- Send Music Quiz end-of-game stats and awards from the server (by @stvncode in #8589)
- Tell clients when the server CPU is unsupported (by @MarvinSchenkel in #8600)
- Play tracks, radio stations and podcast episodes when you tap them (by @marcelveldt in #8601)

### 🐛 Bugfixes

- Show the group's now-playing metadata on bridged AirPlay players (by @malkstar in #7489)
- Stop the squeezelite queue from jumping back to the previous track after Next (by @MarvinSchenkel in #8372)
- Keep the Bose SoundTouch notification websocket open on latin-1 frames (by @maprolim in #8468)
- Fix Tidal tracks skipping a few seconds when a segment download fails (by @MarvinSchenkel in #8493)
- Bump `aiosendspin` to 12.1.1 to stop losing a sample when audio is resent (by @maximmaxim345 in #8503)
- Show the title of a radio stream when the listener hears it (by @jordiboehme in #8527)
- Find the next playlist song from an album saved without an artist (by @OzGav in #8548)
- Fix some radio stations, like BBC from TuneIn, stopping after a few minutes (by @marcelveldt in #8575)
- Fix ARD Sounds podcasts failing to open from search (by @marcelveldt in #8578)
- Show the artwork of Apple Music that an iPhone AirPlays to a HomePod (by @marcelveldt in #8579)
- Let an admin sync a music source that is not shared with them (by @marcelveldt in #8580)
- Show the current tracks of a Tidal mix (by @marcelveldt in #8581)
- Fix play doing nothing on a paused Home Assistant media player (by @marcelveldt in #8582)
- Show the new state of DLNA players right after play, pause or stop (by @marcelveldt in #8583)
- Fix Sendspin groups staying on playing after their stream failed (by @marcelveldt in #8584)
- Stop offering Sendspin on a Cast speaker that can't start it (by @marcelveldt in #8585)
- Show the current image of library items in recently played lists (by @pcc0x in #8588)
- Keep a fixed group playing while one of its speakers plays an announcement (by @marcelveldt in #8592)
- Keep Music Assistant working on CPUs without x86-64-v2 (by @MarvinSchenkel in #8598)
- Faster playlist migration with Prefer local: skip streaming searches for songs found locally (by @marcelveldt in #8612)
- Show the current cover when a provider changes an album or track image (by @marcelveldt in #8617)

### 🎨 Frontend Changes

- Help new users fill an empty library page (by @marcelveldt in [#3561](https://github.com/music-assistant/frontend/pull/3561))
- Warn in Settings when the server CPU is unsupported (by @MarvinSchenkel in [#3558](https://github.com/music-assistant/frontend/pull/3558))
- Play a podcast episode when you tap it (by @marcelveldt in [#3559](https://github.com/music-assistant/frontend/pull/3559))
- Hide the play button in list rows on touch when a tap already plays the item (by @MarvinSchenkel in [#3554](https://github.com/music-assistant/frontend/pull/3554))
- Show Music Timeline bonus questions as lettered choices (by @stvncode in [#3555](https://github.com/music-assistant/frontend/pull/3555))
- Drag or tap to place the song in Music Timeline (by @stvncode in [#3550](https://github.com/music-assistant/frontend/pull/3550))
- Show a clear round result on the Music Quiz phone and drop the header cards (by @stvncode in [#3552](https://github.com/music-assistant/frontend/pull/3552))
- Set up a new Music Quiz game step by step (by @stvncode in [#3549](https://github.com/music-assistant/frontend/pull/3549))
- Switch to the remaining speaker when you take the selected one out of a paused group (by @marcelveldt in [#3560](https://github.com/music-assistant/frontend/pull/3560))

### 🧰 Maintenance and dependency bumps

<details>
<summary>14 changes</summary>

- Close the source stream right away when a player stops listening (by @marcelveldt in #8545)
- Make the descriptions of ten more providers translatable (by @arno0392 in #8557)
- Ask Spotify for the account's country by name (by @marcelveldt in #8564)
- Announcements no longer turn up a receiver that handles a speaker's volume (by @marcelveldt in #8574)
- Let real Squeezebox players play 48 kHz and hi-res sources correctly (by @marcelveldt in #8576)
- Route LRCLIB and fanart.tv lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8587)
- Follow the volume and playback of an Apple HomeView (by @marcelveldt in #8593)
- Mask the requested url in ffmpeg's verbose request log lines (by @marcelveldt in #8597)
- Fix missing or wrong labels on settings that reuse a shared text (by @marcelveldt in #8599)
- Add tests for a live source that plays as a queue item (by @marcelveldt in #8604)
- Keep a used-up proxy budget from holding back a provider's other requests (by @marcelveldt in #8606)
- Mask decryption keys and cookies in ffmpeg's verbose log lines (by @marcelveldt in #8619)
- Explain the stream pacing and the other usage policy guards in the streams README (by @marcelveldt in #8620)
- Wake Bot-MArley's gate on pushes (by @chrisuthe in #8621)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @arno0392, @chrisuthe, @jordiboehme, @malkstar, @maprolim, @marcelveldt, @maximmaxim345, @pcc0x, @stvncode


# [2.11.0.dev2026120503] - 05.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026120403](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026120403)_

### 🚀 Features and enhancements

- Show a live source by its own name, with its player on a line of its own (by @marcelveldt in #8556)
- Name the provider that holds the event loop (by @marcelveldt in #8569)

### 🐛 Bugfixes

- Fix Bluesound player going unavailable when mDNS announces only IPv6 (by @MarvinSchenkel in #8102)
- Remove replaced Tidal tracks from the collection under their original id (by @jozefKruszynski in #8426)
- Fix "Replace Pause with Stop" not stopping some DLNA players (by @MarvinSchenkel in #8485)
- Fix mDNS devices not found again after a provider reload (by @MarvinSchenkel in #8529)
- Spotify Connect no longer gets stuck without sound on Soloist 2.0 (by @andriyor in #8549)
- Fix missing Sonos artwork in the web app for playback started outside Music Assistant (by @MarvinSchenkel in #8550)
- Spotify plays again after a track change or a resume on Soloist 2.0 (by @MarvinSchenkel in #8554)
- Play albums from their linked streaming service when only the album was linked (by @marcelveldt in #8570)
- Show only working playback controls on AirPlay screens such as the HomeView, and make scrubbing and stop work there (by @marcelveldt in #8571)
- Keep Guess the Song wrong answers from unrelated search results (by @marcelveldt in #8573)
- Accept a pasted SSL certificate and key (by @marcelveldt in #8577)

### 🎨 Frontend Changes

- Show the running Music Quiz game's settings from the Settings button (by @stvncode in [#3551](https://github.com/music-assistant/frontend/pull/3551))
- Show the Music Quiz invite QR code in a popup (by @stvncode in [#3547](https://github.com/music-assistant/frontend/pull/3547))
- Show players they're in while they wait for the Music Quiz to start (by @stvncode in [#3543](https://github.com/music-assistant/frontend/pull/3543))
- Show bigger lettered answers on the phone and tick the one you picked (by @stvncode in [#3544](https://github.com/music-assistant/frontend/pull/3544))
- Ask Music Quiz players whether to play the music on their phone (by @stvncode in [#3546](https://github.com/music-assistant/frontend/pull/3546))
- Show a timer bar instead of the countdown ring in the Music Quiz (by @stvncode in [#3541](https://github.com/music-assistant/frontend/pull/3541))
- Show the player a source belongs to on a line of its own (by @marcelveldt in [#3534](https://github.com/music-assistant/frontend/pull/3534))
- Show settings slider labels above the slider on every screen (by @stvncode in [#3530](https://github.com/music-assistant/frontend/pull/3530))
- Stop underlining link buttons next to plain buttons (by @stvncode in [#3527](https://github.com/music-assistant/frontend/pull/3527))
- Centre the multi-select bar over the list instead of the window (by @stvncode in [#3531](https://github.com/music-assistant/frontend/pull/3531))
- Keep who can use a music source on one line in the list (by @stvncode in [#3519](https://github.com/music-assistant/frontend/pull/3519))
- Keep the equaliser buttons on one row when they fit (by @stvncode in [#3522](https://github.com/music-assistant/frontend/pull/3522))
- Show the full sort name in the list toolbar on wide windows (by @stvncode in [#3526](https://github.com/music-assistant/frontend/pull/3526))
- Match the width of library filter dropdowns to their field (by @stvncode in [#3532](https://github.com/music-assistant/frontend/pull/3532))
- Line up the close button of the disabled player banner (by @stvncode in [#3533](https://github.com/music-assistant/frontend/pull/3533))
- Line up the favourite heart with the other icons in list rows (by @stvncode in [#3525](https://github.com/music-assistant/frontend/pull/3525))
- Keep the row dividers on detail pages within the page edges (by @stvncode in [#3523](https://github.com/music-assistant/frontend/pull/3523))
- Give the player icon field the look of the other settings fields (by @stvncode in [#3518](https://github.com/music-assistant/frontend/pull/3518))
- Line up View all with the shelf titles on Discover (by @stvncode in [#3508](https://github.com/music-assistant/frontend/pull/3508))
- Use the shared settings cards on the Remote access page (by @stvncode in [#3512](https://github.com/music-assistant/frontend/pull/3512))

### 🧰 Maintenance and dependency bumps

<details>
<summary>32 changes</summary>

- Spotify no longer runs further and further ahead of the player (by @marcelveldt in #8500)
- Make three tests that failed on macOS pass there (by @marcelveldt in #8521)
- Leave the shared pre-commit hook alone when setup.sh runs in a worktree (by @marcelveldt in #8523)
- Fix a slow start and a failing seek of Spotify and YouTube Music tracks on Sonos (by @marcelveldt in #8526)
- Tidy up method order in the last providers (by @OzGav in #8530)
- Fix FLAC on radio and in continuous playback on Bluesound players (by @marcelveldt in #8531)
- Link the draft release blog as text in RC announcements (by @marcelveldt in #8532)
- Correct the facts in the streams controller README (by @marcelveldt in #8533)
- Remove unused code from audio streaming (by @marcelveldt in #8534)
- Keep HLS streams paced when a player asks for a segment again (by @marcelveldt in #8535)
- Correct outdated code comments and docstrings in the streaming code (by @marcelveldt in #8536)
- Tidy up the streams controller (by @marcelveldt in #8538)
- Add tests for untested parts of audio streaming (by @marcelveldt in #8539)
- Mask urls in ffmpeg's log lines (by @marcelveldt in #8540)
- Fewer false error messages in the log while streaming (by @marcelveldt in #8541)
- Encode audio for a player in one place in the streams controller (by @marcelveldt in #8542)
- Keep flow mode in step with the playback method (by @marcelveldt in #8543)
- Keep a busy or refused source from showing up as a broken stream (by @marcelveldt in #8544)
- Move the code that works out a track's length into its own file (by @marcelveldt in #8551)
- Move the item claims of the streams into their own class (by @marcelveldt in #8552)
- Keep Spotify and YouTube Music playing without dropouts after a seek on Sonos (by @marcelveldt in #8553)
- Keep a resumed track seekable on speakers that play files or HLS (by @marcelveldt in #8558)
- Name the player of an input of another player in source control errors (by @marcelveldt in #8559)
- Fix an HLS test that fails on some runs (by @marcelveldt in #8560)
- Use a secure connection for fanart.tv (by @marcelveldt in #8561)
- Send the TuneIn username only when loading your favourites (by @marcelveldt in #8562)
- Move TheAudioDB to its current API (by @marcelveldt in #8563)
- Keep a Sonos speaker playing at a crossfaded track change (by @marcelveldt in #8565)
- Keep two bits of streaming work from holding up the server (by @marcelveldt in #8566)
- Don't remember fanart.tv errors as missing artwork (by @marcelveldt in #8567)
- Prepare routing metadata requests through the Music Assistant proxy (switched off) (by @marcelveldt in #8568)
- Update airplay-cli to v0.5.22 (by @musicassistant-bot[bot] in #8572)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @OzGav, @andriyor, @jozefKruszynski, @marcelveldt, @stvncode


# [2.11.0.dev2026120403] - 04.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026120303](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026120303)_

### ⚠ Breaking Changes

- Guest accounts can no longer control players and queues (by @MarvinSchenkel in #8437)

### 🚀 Features and enhancements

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

- Fix a new sync group losing a speaker that leads a playing group (by @JavanPoirier in #8456)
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

- Show long player names as far as they fit (by @stvncode in [#3486](https://github.com/music-assistant/frontend/pull/3486))
- Make the label on warning buttons easier to read (by @stvncode in [#3478](https://github.com/music-assistant/frontend/pull/3478))
- Use the warning colour for warning messages (by @stvncode in [#3477](https://github.com/music-assistant/frontend/pull/3477))
- Line up the Artists and Genres labels in the main menu (by @stvncode in [#3469](https://github.com/music-assistant/frontend/pull/3469))
- Say where a problem report about a community provider goes (by @marcelveldt in [#3474](https://github.com/music-assistant/frontend/pull/3474))
- Line up the end of every control in settings forms (by @stvncode in [#3449](https://github.com/music-assistant/frontend/pull/3449))
- Use pill tabs for users and audiobooks (by @stvncode in [#3471](https://github.com/music-assistant/frontend/pull/3471))
- Give the provider's custom name dialog the same look as the other settings dialogs (by @stvncode in [#3447](https://github.com/music-assistant/frontend/pull/3447))
- Line up genre page rows with the rest of the page (by @stvncode in [#3444](https://github.com/music-assistant/frontend/pull/3444))
- Make the detail page back button match the buttons beside it (by @stvncode in [#3443](https://github.com/music-assistant/frontend/pull/3443))
- Style the album Tracks heading like the other sections of the page (by @stvncode in [#3442](https://github.com/music-assistant/frontend/pull/3442))
- Line up audiobook chapters with the rest of the page on a phone (by @stvncode in [#3441](https://github.com/music-assistant/frontend/pull/3441))
- Centre the empty Live sources message like the other lists (by @stvncode in [#3440](https://github.com/music-assistant/frontend/pull/3440))
- Give the Last played fields of a smart playlist rule the same height (by @stvncode in [#3439](https://github.com/music-assistant/frontend/pull/3439))
- Line up the shortcut drag handle with the other menu handles (by @stvncode in [#3437](https://github.com/music-assistant/frontend/pull/3437))
- Line up the page header the same way in every view (by @stvncode in [#3436](https://github.com/music-assistant/frontend/pull/3436))
- Match the Load more button to the rest of the app (by @stvncode in [#3430](https://github.com/music-assistant/frontend/pull/3430))
- Give every settings page the same side margins on a phone (by @stvncode in [#3428](https://github.com/music-assistant/frontend/pull/3428))
- Put the tags of a Marketplace card on its banner (by @stvncode in [#3409](https://github.com/music-assistant/frontend/pull/3409))
- Show links in the credits of a community provider (by @marcelveldt in [#3408](https://github.com/music-assistant/frontend/pull/3408))

### 🧰 Maintenance and dependency bumps

<details>
<summary>24 changes</summary>

- Sendspin speakers remember the set they belong to (by @marcelveldt in #8457)
- Sendspin sets that were made elsewhere appear as one player (by @marcelveldt in #8458)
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
- Let Claude write the highlights of release announcements (by @marcelveldt in #8524)
- Fix flaky stream rig tests that depended on real time (by @marcelveldt in #8525)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@JavanPoirier, @MarvinSchenkel, @OzGav, @marcelveldt, @stvncode
