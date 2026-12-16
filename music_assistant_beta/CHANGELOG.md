# [2.11.0rc11] - 16.12.2026

## 📦 RC Release

_Changes since [2.11.0rc10](https://github.com/music-assistant/server/releases/tag/2.11.0rc10)_

### 🐛 Bugfixes

- Play Apple Music library songs whose catalog version was replaced (by @MarvinSchenkel in #8904)
- Keep 44.1 kHz Qobuz songs playable in migrated playlists (by @MarvinSchenkel in #8905)
- Fix live rewind for stations with different service IDs (by @kieranhogg in #9003)
- Remove schedule item from Sounds menu (by @kieranhogg in #9009)
- Fix AI DJ breaks airing too often after the queue changes (by @MarvinSchenkel in #9014)
- Remove the empty Plex Connect divider label from the translation source (by @anatosun in #9015)
- Bandcamp: update bandcamp API library dependency to 0.4.0 (by @ALERTua in #9019)
- Don't log binary AirPlay metadata as text (by @mariusdkm in #9021)
- Refuse to play media on a light, screen or controller (by @marcelveldt in #9022)
- Stop hiding lights, screens and controllers by default (by @marcelveldt in #9023)
- Fix Local files audiobook chapters playing Part 10 before Part 2 (by @marcelveldt in #9024)
- Fix finding Qobuz albums by their barcode (by @marcelveldt in #9028)
- Show an error instead of playing an empty announcement when its file can't be loaded (by @marcelveldt in #9031)
- Keep your settings when Music Assistant is open in more than one tab (by @marcelveldt in #9033)
- Keep combined Sendspin speakers muted after a volume change (by @maximmaxim345 in #9041)
- Fix the last lines of a process log getting lost after it exits (by @MarvinSchenkel in #9042)
- Stop a Sendspin track change from replacing another group's music (by @maximmaxim345 in #9043)
- Fix the end of playback being cut off on some Sendspin speakers (by @maximmaxim345 in #9044)
- Keep a Sendspin speaker's own output delay when it connects (by @maximmaxim345 in #9048)

### 🎨 Frontend Changes

- Stop the Music Quiz setup summary values competing with the Change buttons (by @stvncode in [#3649](https://github.com/music-assistant/frontend/pull/3649))
- Remove the rank numbers from an artist's top tracks (by @stvncode in [#3648](https://github.com/music-assistant/frontend/pull/3648))
- Show the queue's sources as a compact header row instead of pills (by @stvncode in [#3640](https://github.com/music-assistant/frontend/pull/3640))
- Open the buffered queue item info on tap (by @MarvinSchenkel in [#3645](https://github.com/music-assistant/frontend/pull/3645))
- Add a noteworthy-change label for the release blog post (by @MarvinSchenkel in [#3646](https://github.com/music-assistant/frontend/pull/3646))
- Show discography releases your music services have in colour (by @marcelveldt in [#3628](https://github.com/music-assistant/frontend/pull/3628))
- Make the move or join offer stand out and close it for now only (by @stvncode in [#3650](https://github.com/music-assistant/frontend/pull/3650))
- Add a podcast by its URL from the Podcasts page (by @balloobbot in [#3652](https://github.com/music-assistant/frontend/pull/3652))
- Give the Music Quiz leaderboard more room when playing along (by @stvncode in [#3651](https://github.com/music-assistant/frontend/pull/3651))
- Remember the chosen tab of the statistics top items (by @marcelveldt in [#3659](https://github.com/music-assistant/frontend/pull/3659))
- Keep your settings when Music Assistant is open in more than one tab (by @marcelveldt in [#3658](https://github.com/music-assistant/frontend/pull/3658))
- Keep lights, screens and controllers out of the player list (by @marcelveldt in [#3657](https://github.com/music-assistant/frontend/pull/3657))
- Keep the now-playing equalizer still when reduced motion is on (by @stvncode in [#3655](https://github.com/music-assistant/frontend/pull/3655))
- Show the ghost-outline button's outline at full strength (by @stvncode in [#3656](https://github.com/music-assistant/frontend/pull/3656))
- Show the Title Reveal round on the Music Quiz TV dashboard (by @stvncode in [#3653](https://github.com/music-assistant/frontend/pull/3653))
- Redesign the Music Quiz TV dashboard (by @stvncode in [#3654](https://github.com/music-assistant/frontend/pull/3654))
- Hide the statistics row on Discover until there is a play (by @MarvinSchenkel in [#3660](https://github.com/music-assistant/frontend/pull/3660))

### 🧰 Maintenance and dependency bumps

<details>
<summary>12 changes</summary>

- Add dark and monochrome icon variants for providers, audit and correct others (resolves backlog #158) (by @mnestrud in #6434)
- Require Home Assistant 2026.12 for the MCP server link (by @marcelveldt in #7486)
- Use the shared server context helper in Music Quiz and the demo player template (by @marcelveldt in #8958)
- Bump actions/checkout from 7.0.0 to 7.0.1 (by @dependabot[bot] in #9001)
- Show the formats a DLNA speaker supports in the logs and diagnostics (by @marcelveldt in #9005)
- Bump ya-passport-auth to 2.2.1 and drop [ma] extra across Yandex providers (by @trudenboy in #9012)
- Add a noteworthy-change label for the release blog post (by @MarvinSchenkel in #9013)
- Resume AirPlay speakers in a paused Sendspin group without reconnecting (by @marcelveldt in #9018)
- Stop a group from taking back a speaker that left it by itself (by @marcelveldt in #9026)
- Move the AirPlay write buffer setting into the ffmpeg helper (by @marcelveldt in #9027)
- Move KION Music to the community catalog (by @MarvinSchenkel in #9038)
- Keep the provider proxy's aggregates on when it refuses one item (by @marcelveldt in #9045)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@ALERTua, @MarvinSchenkel, @anatosun, @balloobbot, @kieranhogg, @marcelveldt, @mariusdkm, @maximmaxim345, @mnestrud, @stvncode, @trudenboy


# [2.11.0rc10] - 15.12.2026

## 📦 RC Release

_Changes since [2.11.0rc9](https://github.com/music-assistant/server/releases/tag/2.11.0rc9)_

### 🚀 Features and enhancements

- Update Yandex Music provider to v3.9.1: My Waves and Music Catalog browse hubs (by @trudenboy in #8911)

### 🐛 Bugfixes

- Update Yandex Music Connect (Ynison) provider to v4.6.7: fix repeated wave tracks and reuse Rotor batches (by @trudenboy in #8907)
- Don't add this server's own AirPlay Receiver as a player while the host's addresses change (by @mariusdkm in #8961)
- Play every track of an album that is not in your library (by @OzGav in #8993)
- Fix rejected Airplay mDNS updates on Class B networks (by @BartoszKaszewczuk in #8996)
- Show the track version in the title sent to speakers (by @marcelveldt in #8997)
- Count the last track of a queue as played in flow mode (by @MarvinSchenkel in #8999)
- Keep a playlist in the Endless Mix header while its songs are still coming (by @marcelveldt in #9006)
- Start a radio station on Sonos without opening it twice (by @marcelveldt in #9007)
- Fix multi-file audiobooks in Local files showing up more than once (by @marcelveldt in #9008)

### 🎨 Frontend Changes

- Show what's new in the Marketplace details of a community provider (by @marcelveldt in [#3638](https://github.com/music-assistant/frontend/pull/3638))
- Move music to another player straight from the player list (by @marcelveldt in [#3637](https://github.com/music-assistant/frontend/pull/3637))
- Offer to move or join the music playing on another player (by @marcelveldt in [#3636](https://github.com/music-assistant/frontend/pull/3636))
- Reload an outdated tab when a page no longer loads after an update (by @balloobbot in [#3610](https://github.com/music-assistant/frontend/pull/3610))
- Keep toasts above the player bar on desktop (by @marcelveldt in [#3641](https://github.com/music-assistant/frontend/pull/3641))
- Show the track version in the queue (by @marcelveldt in [#3635](https://github.com/music-assistant/frontend/pull/3635))
- Use one rule for who can join a player's group (by @marcelveldt in [#3639](https://github.com/music-assistant/frontend/pull/3639))

### 🧰 Maintenance and dependency bumps

<details>
<summary>9 changes</summary>

- Bump aiohttp from 3.14.4 to 3.14.5 (by @chemelli74 in #8912)
- Bump yoto-api from 4.6.0 to 4.6.1 (by @dependabot[bot] in #8967)
- Bump mashumaro from 3.22 to 3.23 (by @dependabot[bot] in #8968)
- Bump alexapy from 1.40.0 to 1.40.1 (by @dependabot[bot] in #8969)
- Bump async-upnp-client from 0.49.0 to 0.49.1 (by @dependabot[bot] in #8970)
- Pin the remote access library to a fixed commit (by @marcelveldt in #8995)
- Fix playing on an Apple TV right after Music Assistant starts (by @marcelveldt in #8998)
- Reduce CPU use during Sendspin group playback (by @maximmaxim345 in #9000)
- Test that a Sendspin device's buttons are not handled as the user who connected it (by @marcelveldt in #9002)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@BartoszKaszewczuk, @MarvinSchenkel, @OzGav, @balloobbot, @chemelli74, @marcelveldt, @mariusdkm, @maximmaxim345, @trudenboy


# [2.11.0rc9] - 14.12.2026

## 📦 RC Release

_Changes since [2.11.0rc8](https://github.com/music-assistant/server/releases/tag/2.11.0rc8)_

### 🚀 Features and enhancements

- Leave bootlegs and other unfindable releases out of the artist discography (by @marcelveldt in #8965)
- Show discography releases you opened before as available (by @marcelveldt in #8966)
- Show discography releases that are on your music services as available (by @marcelveldt in #8975)
- Show the release notes of a community provider update (by @marcelveldt in #8990)

### 🐛 Bugfixes

- Transferring an empty queue no longer clears the other player's queue (by @marcelveldt in #8948)
- Show a speaker in a Google Cast group as playing while the group plays (by @marcelveldt in #8953)
- Refresh item downloads the feed of an RSS podcast again (by @balloobbot in #8962)
- Show new podcast episodes right after a refresh or library sync (by @marcelveldt in #8979)
- Keep AirPlay groups in sync after resume when a speaker has a sync adjust (by @marcelveldt in #8983)
- Fix Sonos restarting a repeating track after a seek or resume with crossfade on (by @marcelveldt in #8988)
- Sleep timer stops at the end of the track without playing the next one (by @marcelveldt in #8989)

### 🎨 Frontend Changes

- Show what's new in a community provider update (by @marcelveldt in [#3633](https://github.com/music-assistant/frontend/pull/3633))
- Show the player name when nothing is playing (by @marcelveldt in [#3632](https://github.com/music-assistant/frontend/pull/3632))
- Option to show grouped players in the player list (by @marcelveldt in [#3626](https://github.com/music-assistant/frontend/pull/3626))
- Hidden players are no longer offered in the group controls (by @marcelveldt in [#3627](https://github.com/music-assistant/frontend/pull/3627))
- Ask before a browser becomes a player (by @marcelveldt in [#3625](https://github.com/music-assistant/frontend/pull/3625))
- Refresh the podcast episode list on the refresh button (by @marcelveldt in [#3629](https://github.com/music-assistant/frontend/pull/3629))
- Hide grouped players by default (by @marcelveldt in [#3634](https://github.com/music-assistant/frontend/pull/3634))
- Clearer and corrected settings texts (by @marcelveldt in [#3630](https://github.com/music-assistant/frontend/pull/3630))
- Show settings that can't be changed as fixed values (by @marcelveldt in [#3624](https://github.com/music-assistant/frontend/pull/3624))

### 🧰 Maintenance and dependency bumps

<details>
<summary>13 changes</summary>

- Shorter garbage collection pauses on slow hosts (by @marcelveldt in #8957)
- Fix WiiM volume jumping back when it plays over Squeezelite (by @marcelveldt in #8959)
- Update airplay-cli to v0.5.29 (by @musicassistant-bot[bot] in #8960)
- Use one shared check for which output handles a player's volume (by @marcelveldt in #8963)
- Add a second maintainer for Jellyfin (by @marcelveldt in #8964)
- Grey out track by track again on Samsung WAM speakers (by @marcelveldt in #8971)
- Fix the documentation link of five providers (by @marcelveldt in #8974)
- Mark Audible as unmaintained (by @marcelveldt in #8976)
- Fix WiiM volume going up a step when AirPlay starts (by @marcelveldt in #8977)
- Keep an issue that lists the unmaintained providers and when they move (by @marcelveldt in #8978)
- Clearer and corrected setting help texts (by @marcelveldt in #8980)
- Ask the provider only once when refreshing an item (by @marcelveldt in #8984)
- Say when the Home Assistant plugin is not connected at a Home Assistant sign-in (by @marcelveldt in #8987)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@balloobbot, @marcelveldt
