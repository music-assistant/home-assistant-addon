# [2.11.0.dev2026120703] - 07.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026120603](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026120603)_

### 🚀 Features and enhancements

- squeezelite: show the current title and cover of a live stream on the player (by @PeterPablo in #7941)
- Hear a seek in the Spotify app right away on AirPlay speakers (by @LewisSmallwood in #8144)
- Add iHeartRadio playlists (by @OzGav in #8282)
- Add a party mode to Hue and LIFX Lights Sync (by @sonic1200 in #8288)
- Find a VRT MAX station by the names other directories use (by @bollewolle in #8627)
- Explain why explicit Apple Music tracks don't play (by @marcelveldt in #8699)

### 🐛 Bugfixes

- Retry provider loads after a connection failure without a traceback (by @balloob in #6567)
- Resume a single AirPlay speaker by itself when its stream drops (by @willowkap in #8053)
- Report an external streaming session on a WiiM as the active source (by @n-gras in #8233)
- Keep a sync group from pulling speakers back after its leader switches to TV (by @axsuul in #8290)
- Skip tracks with the Bose SoundTouch remote while Music Assistant plays (by @maprolim in #8469)
- Show the fallback cover when an image's source is not loaded (by @marcelveldt in #8613)
- Align the VRT MAX tracklist with the audio that is served (by @bollewolle in #8625)
- Serve the VRT MAX station logos at a rendition instead of full size (by @bollewolle in #8626)
- Yield to the event loop while listing podcast feed episodes (by @balloobbot in #8672)
- Parse podcast feeds in a worker thread (by @balloobbot in #8689)
- Fix Alexa failing the first play after an idle gap (by @marcelveldt in #8697)
- Show the release year of tracks in Music Assistant playlists (by @marcelveldt in #8702)
- A wrong ISRC or MusicBrainz id in a file's tags no longer mixes up tracks and artists (by @marcelveldt in #8704)
- Keep LinkPlay speakers playing in a group that uses AirPlay (by @marcelveldt in #8718)

### 🎨 Frontend Changes

- Warn Guess the Song players to send their guess before time runs out (by @stvncode in [#3583](https://github.com/music-assistant/frontend/pull/3583))
- Warn Music Timeline players to lock in before time runs out (by @stvncode in [#3568](https://github.com/music-assistant/frontend/pull/3568))
- Let screen readers use the interface language (by @marcelveldt in [#3586](https://github.com/music-assistant/frontend/pull/3586))
- Fit the Music Quiz finale podium on a phone held sideways (by @stvncode in [#3582](https://github.com/music-assistant/frontend/pull/3582))
- Make the Music Quiz award and stat icons easier to see in light mode (by @stvncode in [#3581](https://github.com/music-assistant/frontend/pull/3581))
- Fit the Music Quiz finale on 960x540 TVs and phones (by @stvncode in [#3575](https://github.com/music-assistant/frontend/pull/3575))
- Make the Music Quiz green ticks and points easier to read in light mode (by @stvncode in [#3572](https://github.com/music-assistant/frontend/pull/3572))
- Show covers in a queue that another user started (by @marcelveldt in [#3557](https://github.com/music-assistant/frontend/pull/3557))
- Let decimal setting sliders move in finer steps (by @marcelveldt in [#3580](https://github.com/music-assistant/frontend/pull/3580))
- Show only what a music source is set up for in its labels and on empty library pages (by @marcelveldt in [#3587](https://github.com/music-assistant/frontend/pull/3587))
- Give Tap & play its own page in your profile (by @marcelveldt in [#3585](https://github.com/music-assistant/frontend/pull/3585))
- Hide Troubleshoot for screens, lights and audio inputs (by @marcelveldt in [#3579](https://github.com/music-assistant/frontend/pull/3579))

### 🧰 Maintenance and dependency bumps

<details>
<summary>62 changes</summary>

- Bump torchaudio from 2.11.0 to 2.11.1 (by @dependabot[bot] in #7444)
- Pace live sources before ffmpeg, so a Spotify Connect skip plays sooner (by @andriyor in #8537)
- Bump astral-sh/setup-uv from 10.4.0 to 10.4.2 (by @dependabot[bot] in #8608)
- Bump alexapy from 1.37.0 to 1.40.0 (by @dependabot[bot] in #8609)
- Bump python-google-drive-api from 0.1.0 to 0.2.1 (by @dependabot[bot] in #8610)
- Bump chardet from 7.6.0 to 7.7.0 (by @dependabot[bot] in #8611)
- Select and release a live source in one place for every player (by @marcelveldt in #8615)
- Ignore playback buttons during announcements (by @marcelveldt in #8643)
- Prepare the stream of a queue item in one step (by @marcelveldt in #8654)
- Update the Hue Entertainment library to 0.6.1 (by @marcelveldt in #8657)
- Let the provider proxy answer MusicBrainz lookups in one go (by @marcelveldt in #8659)
- Send squeezelite players set to mono, left or right one channel in a group (by @marcelveldt in #8660)
- Ask to switch to Spotify Soloist when Spotify refuses an account on librespot (by @marcelveldt in #8666)
- Route TheAudioDB lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8667)
- Share the stream test helpers instead of importing them from other tests (by @marcelveldt in #8668)
- Route Last.fm recommendation lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8669)
- Route RadioBrowser lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8670)
- Split the stream of a queue item into small steps (by @marcelveldt in #8671)
- Route Internet Archive and Phish.in lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8673)
- Share the ffmpeg check and the encoder bypass of the stream tests (by @marcelveldt in #8674)
- Fix group tests that sometimes failed to start playing (by @marcelveldt in #8675)
- Keep playback smooth while large podcasts and library listings load (by @marcelveldt in #8676)
- Release Spotify Connect when a speaker that streams over HLS is stopped (by @marcelveldt in #8677)
- Route TuneIn searches and station details through the Music Assistant proxy (switched off) (by @marcelveldt in #8678)
- Route Tidal catalog lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8679)
- Let Home Assistant browse music as the person using it (by @balloobbot in #8680)
- No server error when a speaker asks for a live source that is gone (by @marcelveldt in #8681)
- Clearer names in the streams code for the streams of a queue (by @marcelveldt in #8682)
- Cover repeat one in the streams tests (by @marcelveldt in #8683)
- Make two sentences in the streams README exact (by @marcelveldt in #8684)
- Give a Sendspin speaker its own player again when it leaves a set during its setup (by @marcelveldt in #8685)
- Fix Sendspin and squeezelite tests that sometimes failed on a busy machine (by @marcelveldt in #8686)
- Run more of the real streams code in the stream route tests (by @marcelveldt in #8687)
- Keep playback smooth while large playlists are fetched from a music service (by @marcelveldt in #8688)
- Move Spotify Connect playback to the player that selects it, at its position (by @marcelveldt in #8690)
- Fix a MusicBrainz test that counted a repeated search (by @marcelveldt in #8691)
- Stop a live source right away, also while it plays no audio (by @marcelveldt in #8692)
- Ask MusicBrainz once per title when looking up a track by name (by @marcelveldt in #8693)
- Let go of Spotify Connect and line-in sooner when a speaker stops on its own (by @marcelveldt in #8694)
- Keep the cache when the library database is upgraded (by @marcelveldt in #8695)
- Remove unused code from audio streaming (by @marcelveldt in #8696)
- Clean up the old way live sources like Spotify Connect played from the queue (by @marcelveldt in #8698)
- Bump transformers from 5.23.0 to 5.25.1 (by @dependabot[bot] in #8700)
- Bump mypy from 2.3.0 to 2.4.1 (by @dependabot[bot] in #8701)
- Split the continuous stream of a queue into small steps (by @marcelveldt in #8703)
- End a continuous or live source stream cleanly when its encode fails (by @marcelveldt in #8706)
- Write each remaining crossfade rule once (by @marcelveldt in #8707)
- Move the choice how a queue item goes out into its own file (by @marcelveldt in #8708)
- Warn only once about a Sonos speaker that keeps running out of audio (by @marcelveldt in #8709)
- Let a user with limited music sources start a live source from Home Assistant (by @marcelveldt in #8710)
- Fix an AirPlay test that made other tests fail at random (by @marcelveldt in #8711)
- Show the right play time for radio on Sonos speakers (by @marcelveldt in #8712)
- Keep all user accounts when the login database can't be read at startup (by @marcelveldt in #8713)
- Make the playback owner lookup a public players method (by @marcelveldt in #8714)
- Pace Phish.in requests and let background lookups wait out a used-up proxy budget (by @marcelveldt in #8715)
- Tidy up the single-track stream code (by @marcelveldt in #8716)
- Pace RadioBrowser requests (by @marcelveldt in #8717)
- Keep Internet Archive lookups on the Music Assistant proxy after a download error (switched off) (by @marcelveldt in #8719)
- Steadier radio titles when a station repeats its title or reconnects (by @marcelveldt in #8722)
- Report crossfaded tracks to Qobuz, Deezer and Yandex Music only when they play (by @marcelveldt in #8723)
- Make the streaming tests check the real crossfade (by @marcelveldt in #8725)
- Add tests for three recent player fixes (by @marcelveldt in #8726)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@LewisSmallwood, @OzGav, @PeterPablo, @andriyor, @axsuul, @balloob, @balloobbot, @bollewolle, @maprolim, @marcelveldt, @n-gras, @sonic1200, @stvncode, @willowkap


# [2.11.0.dev2026120603] - 06.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026120517](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026120517)_

### 🚀 Features and enhancements

- Alexa: send the player id and track timing to the skill (by @arno0392 in #8252)
- Squeezelite: offer the mute to Music Assistant again and keep it (by @lawrence-jeff in #8528)
- Make what clicking an item does a personal setting (by @marcelveldt in #8635)

### 🐛 Bugfixes

- Use the saved streaming mode of an AirPlay speaker whose AirPlay 2 record arrives late (by @Kyzcreig in #8284)
- Fix center and rear channels of Sendspin line-ins with 3 or 4 channels (by @maximmaxim345 in #8547)
- Clear stale Chromecast playback after reconnect (by @StartupBros in #8590)
- Rank Spotify tracks as lossless when Spotify plays them lossless (by @marcelveldt in #8595)
- Crossfade the first songs from Spotify and YouTube Music on Sendspin players (by @marcelveldt in #8596)
- Reach an artist's older releases on Deezer by scrolling past the newest 100 (by @marcelveldt in #8634)
- Show dashboards again on Samsung TVs with Google Cast (by @marcelveldt in #8651)
- Keep Yandex Stations connected when they report an empty player state (by @marcelveldt in #8663)

### 🎨 Frontend Changes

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
- Let DSP filters be edited while DSP is off (by @marcelveldt in [#3556](https://github.com/music-assistant/frontend/pull/3556))
- Hide the playback and DSP settings for screens, lights and audio inputs (by @marcelveldt in [#3578](https://github.com/music-assistant/frontend/pull/3578))
- Hide the play button on live sources on touch, since a tap already plays them (by @marcelveldt in [#3577](https://github.com/music-assistant/frontend/pull/3577))
- Fix the group and volume panels opening on top of each other on phones (by @marcelveldt in [#3576](https://github.com/music-assistant/frontend/pull/3576))
- Make the cards on the settings page consistent (by @marcelveldt in [#3565](https://github.com/music-assistant/frontend/pull/3565))

### 🧰 Maintenance and dependency bumps

<details>
<summary>34 changes</summary>

- Resolve the playback owner of a player in one place (by @marcelveldt in #8591)
- TIDAL: Switch getting lyrics to TIDAL's official OpenAPI (by @danielrheinbay in #8594)
- Keep the numbers that pace a stream together in one place (by @marcelveldt in #8602)
- Fix crossfades ending up shorter than set on players that get one continuous stream (by @marcelveldt in #8603)
- Route Apple Music catalog lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8607)
- Move the choice of which copy of a track plays into its own file (by @marcelveldt in #8614)
- Give the list of kept streams its own file and names that fit (by @marcelveldt in #8616)
- Route Spotify catalog lookups through the Music Assistant proxy (switched off) (by @marcelveldt in #8618)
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
- Describe Plex by what it plays: music, audiobooks and podcasts (by @marcelveldt in #8662)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Kyzcreig, @StartupBros, @arno0392, @danielrheinbay, @lawrence-jeff, @marcelveldt, @maximmaxim345, @stvncode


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
