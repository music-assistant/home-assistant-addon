# [2.11.0.dev2026121503] - 15.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121403](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121403)_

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
<summary>10 changes</summary>

- Bump aiohttp from 3.14.4 to 3.14.5 (by @chemelli74 in #8912)
- Restore QQ Music provider to the server (by @duanyudan86 in #8921)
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

@BartoszKaszewczuk, @MarvinSchenkel, @OzGav, @balloobbot, @chemelli74, @duanyudan86, @marcelveldt, @mariusdkm, @maximmaxim345, @trudenboy


# [2.11.0.dev2026121403] - 14.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121303](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121303)_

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
