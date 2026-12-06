# [2.11.0rc3] - 06.12.2026

## 📦 RC Release

_Changes since [2.11.0rc2](https://github.com/music-assistant/server/releases/tag/2.11.0rc2)_

### 🚀 Features and enhancements

- Alexa: send the player id and track timing to the skill (by @arno0392 in #8252)
- Squeezelite: offer the mute to Music Assistant again and keep it (by @lawrence-jeff in #8528)
- Send Music Quiz end-of-game stats and awards from the server (by @stvncode in #8589)
- Tell clients when the server CPU is unsupported (by @MarvinSchenkel in #8600)
- Play tracks, radio stations and podcast episodes when you tap them (by @marcelveldt in #8601)
- Make what clicking an item does a personal setting (by @marcelveldt in #8635)

### 🐛 Bugfixes

- Show the group's now-playing metadata on bridged AirPlay players (by @malkstar in #7489)
- Use the saved streaming mode of an AirPlay speaker whose AirPlay 2 record arrives late (by @Kyzcreig in #8284)
- Stop the squeezelite queue from jumping back to the previous track after Next (by @MarvinSchenkel in #8372)
- Keep the Bose SoundTouch notification websocket open on latin-1 frames (by @maprolim in #8468)
- Fix Tidal tracks skipping a few seconds when a segment download fails (by @MarvinSchenkel in #8493)
- Bump `aiosendspin` to 12.1.1 to stop losing a sample when audio is resent (by @maximmaxim345 in #8503)
- Show the title of a radio stream when the listener hears it (by @jordiboehme in #8527)
- Fix center and rear channels of Sendspin line-ins with 3 or 4 channels (by @maximmaxim345 in #8547)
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
- Clear stale Chromecast playback after reconnect (by @StartupBros in #8590)
- Keep a fixed group playing while one of its speakers plays an announcement (by @marcelveldt in #8592)
- Rank Spotify tracks as lossless when Spotify plays them lossless (by @marcelveldt in #8595)
- Crossfade the first songs from Spotify and YouTube Music on Sendspin players (by @marcelveldt in #8596)
- Keep Music Assistant working on CPUs without x86-64-v2 (by @MarvinSchenkel in #8598)
- Faster playlist migration with Prefer local: skip streaming searches for songs found locally (by @marcelveldt in #8612)
- Show the current cover when a provider changes an album or track image (by @marcelveldt in #8617)
- Serve the VRT MAX station logos at a rendition instead of full size (by @bollewolle in #8626)
- Reach an artist's older releases on Deezer by scrolling past the newest 100 (by @marcelveldt in #8634)
- Show dashboards again on Samsung TVs with Google Cast (by @marcelveldt in #8651)
- Keep Yandex Stations connected when they report an empty player state (by @marcelveldt in #8663)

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
- Choose in your profile what clicking an item does (by @marcelveldt in [#3566](https://github.com/music-assistant/frontend/pull/3566))
- Use the right heading level on the Music Quiz status cards (by @stvncode in [#3573](https://github.com/music-assistant/frontend/pull/3573))
- Show the same Music Quiz round result on every screen, even when a player leaves (by @stvncode in [#3571](https://github.com/music-assistant/frontend/pull/3571))
- Run the Music Quiz from one compact control strip on the host page (by @stvncode in [#3563](https://github.com/music-assistant/frontend/pull/3563))
- Show the fastest answer, who's ready and end-of-game awards on the Music Quiz host screens (by @stvncode in [#3562](https://github.com/music-assistant/frontend/pull/3562))
- Show players their own stats at the end of a Music Quiz (by @stvncode in [#3545](https://github.com/music-assistant/frontend/pull/3545))
- Skip the Music Quiz confetti when nobody scored (by @stvncode in [#3574](https://github.com/music-assistant/frontend/pull/3574))
- Fit the Music Quiz TV finale on a 720p screen (by @stvncode in [#3570](https://github.com/music-assistant/frontend/pull/3570))
- Fix three accessibility gaps on the Music Quiz player screen (by @stvncode in [#3569](https://github.com/music-assistant/frontend/pull/3569))
- Show tied Music Quiz winners on the podium and hide it when nobody scored (by @stvncode in [#3567](https://github.com/music-assistant/frontend/pull/3567))
- Show a music service's releases newest first in the artist's see-all view (by @marcelveldt in [#3564](https://github.com/music-assistant/frontend/pull/3564))

### 🧰 Maintenance and dependency bumps

<details>
<summary>52 changes</summary>

- Close the source stream right away when a player stops listening (by @marcelveldt in #8545)
- Make the descriptions of ten more providers translatable (by @arno0392 in #8557)
- Ask Spotify for the account's country by name (by @marcelveldt in #8564)
- Announcements no longer turn up a receiver that handles a speaker's volume (by @marcelveldt in #8574)
- Let real Squeezebox players play 48 kHz and hi-res sources correctly (by @marcelveldt in #8576)
- Route LRCLIB and fanart.tv lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8587)
- Resolve the playback owner of a player in one place (by @marcelveldt in #8591)
- Follow the volume and playback of an Apple HomeView (by @marcelveldt in #8593)
- TIDAL: Switch getting lyrics to TIDAL's official OpenAPI (by @danielrheinbay in #8594)
- Mask the requested url in ffmpeg's verbose request log lines (by @marcelveldt in #8597)
- Fix missing or wrong labels on settings that reuse a shared text (by @marcelveldt in #8599)
- Keep the numbers that pace a stream together in one place (by @marcelveldt in #8602)
- Fix crossfades ending up shorter than set on players that get one continuous stream (by @marcelveldt in #8603)
- Add tests for a live source that plays as a queue item (by @marcelveldt in #8604)
- Keep a used-up proxy budget from holding back a provider's other requests (by @marcelveldt in #8606)
- Route Apple Music catalog lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8607)
- Move the choice of which copy of a track plays into its own file (by @marcelveldt in #8614)
- Select and release a live source in one place for every player (by @marcelveldt in #8615)
- Give the list of kept streams its own file and names that fit (by @marcelveldt in #8616)
- Route Spotify catalog lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8618)
- Mask decryption keys and cookies in ffmpeg's verbose log lines (by @marcelveldt in #8619)
- Explain the stream pacing and the other usage policy guards in the streams README (by @marcelveldt in #8620)
- Wake Bot-MArley's gate on pushes (by @chrisuthe in #8621)
- Play each Spotify track in its own Soloist run (by @marcelveldt in #8622)
- Move the radio station code into its own file (by @marcelveldt in #8623)
- One rule for crossfading a single track, for every player (by @marcelveldt in #8624)
- Share the crossfade size and mode rules between the two queue streams (by @marcelveldt in #8628)
- Show local files, cloud drives, WebDAV and Plex in the Marketplace filters (by @marcelveldt in #8629)
- Check a stream request for a queue in one shared step (by @marcelveldt in #8631)
- Split the volume normalization setup out of the queue item stream (by @marcelveldt in #8632)
- Make the radio title timing test independent of how fast it runs (by @marcelveldt in #8633)
- Keep a Music Quiz round's result and fastest answer fixed once it's revealed (by @stvncode in #8636)
- Only give the Music Quiz closest call award to real close calls (by @stvncode in #8637)
- Make the streams README easier to read (by @marcelveldt in #8638)
- Share the test rigs of the stream routes in one helper module (by @marcelveldt in #8639)
- Don't count the saved power and mute of a squeezelite player as a user setting (by @marcelveldt in #8640)
- Remove the unused lyrics parameter of the TIDAL track parser (by @marcelveldt in #8641)
- Add a README for the WiiM provider (by @marcelveldt in #8642)
- Ignore playback buttons during announcements (by @marcelveldt in #8643)
- Fix flaky stream tests that depended on real time (by @marcelveldt in #8644)
- Spotify lookups the proxy answers no longer wait their turn (by @marcelveldt in #8646)
- Explain the audio buffer and the audio handling in the streams README (by @marcelveldt in #8647)
- Remove the unused next-track hint for music providers (by @marcelveldt in #8648)
- Test the stream routes against the real streams controller (by @marcelveldt in #8649)
- Hide audio settings for screens, lights and audio inputs (by @marcelveldt in #8650)
- Mark the librespot Spotify engines as deprecated and warn when Spotify refuses them (by @marcelveldt in #8652)
- Don't set up a player for a device that went away while it waited (by @marcelveldt in #8653)
- Show why Apple Music refuses to play a song (by @marcelveldt in #8655)
- Update airplay-cli to v0.5.23 (by @musicassistant-bot[bot] in #8656)
- Update the Hue Entertainment library to 0.6.1 (by @marcelveldt in #8657)
- Describe Plex by what it plays: music, audiobooks and podcasts (by @marcelveldt in #8662)
- Only offer players that play audio in the player troubleshooter (by @marcelveldt in #8664)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Kyzcreig, @MarvinSchenkel, @OzGav, @StartupBros, @arno0392, @bollewolle, @chrisuthe, @danielrheinbay, @jordiboehme, @lawrence-jeff, @malkstar, @maprolim, @marcelveldt, @maximmaxim345, @pcc0x, @stvncode


# [2.11.0rc2] - 05.12.2026

## 📦 RC Release

_Changes since [2.11.0rc1](https://github.com/music-assistant/server/releases/tag/2.11.0rc1)_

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
<summary>33 changes</summary>

- Spotify no longer runs further and further ahead of the player (by @marcelveldt in #8500)
- Make three tests that failed on macOS pass there (by @marcelveldt in #8521)
- Leave the shared pre-commit hook alone when setup.sh runs in a worktree (by @marcelveldt in #8523)
- Fix flaky stream rig tests that depended on real time (by @marcelveldt in #8525)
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
