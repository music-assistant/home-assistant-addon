# [2.11.0.dev2026121614] - 16.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121603](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121603)_

### 🐛 Bugfixes

- Keep 44.1 kHz Qobuz songs playable in migrated playlists (by @MarvinSchenkel in #8905)
- Don't log binary AirPlay metadata as text (by @mariusdkm in #9021)
- Show an error instead of playing an empty announcement when its file can't be loaded (by @marcelveldt in #9031)
- Keep combined Sendspin speakers muted after a volume change (by @maximmaxim345 in #9041)
- Fix the last lines of a process log getting lost after it exits (by @MarvinSchenkel in #9042)
- Stop a Sendspin track change from replacing another group's music (by @maximmaxim345 in #9043)
- Fix the end of playback being cut off on some Sendspin speakers (by @maximmaxim345 in #9044)
- Keep a Sendspin speaker's own output delay when it connects (by @maximmaxim345 in #9048)

### 🎨 Frontend Changes

- Redesign the Music Quiz TV dashboard (by @stvncode in [#3654](https://github.com/music-assistant/frontend/pull/3654))
- Hide the statistics row on Discover until there is a play (by @MarvinSchenkel in [#3660](https://github.com/music-assistant/frontend/pull/3660))

### 🧰 Maintenance and dependency bumps

<details>
<summary>5 changes</summary>

- Stop a group from taking back a speaker that left it by itself (by @marcelveldt in #9026)
- Move the AirPlay write buffer setting into the ffmpeg helper (by @marcelveldt in #9027)
- Read the provider proxy's token refusals by their reason code (by @marcelveldt in #9030)
- Move KION Music to the community catalog (by @MarvinSchenkel in #9038)
- Keep the provider proxy's aggregates on when it refuses one item (by @marcelveldt in #9045)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @marcelveldt, @mariusdkm, @maximmaxim345, @stvncode


# [2.11.0.dev2026121603] - 16.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121515](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121515)_

### 🐛 Bugfixes

- Bandcamp: update bandcamp API library dependency to 0.4.0 (by @ALERTua in #9019)
- Refuse to play media on a light, screen or controller (by @marcelveldt in #9022)
- Stop hiding lights, screens and controllers by default (by @marcelveldt in #9023)
- Fix Local files audiobook chapters playing Part 10 before Part 2 (by @marcelveldt in #9024)
- Fix finding Qobuz albums by their barcode (by @marcelveldt in #9028)
- Keep your settings when Music Assistant is open in more than one tab (by @marcelveldt in #9033)

### 🎨 Frontend Changes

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

### 🧰 Maintenance and dependency bumps

<details>
<summary>4 changes</summary>

- Add dark and monochrome icon variants for providers, audit and correct others (resolves backlog #158) (by @mnestrud in #6434)
- Require Home Assistant 2026.12 for the MCP server link (by @marcelveldt in #7486)
- Use the shared server context helper in Music Quiz and the demo player template (by @marcelveldt in #8958)
- Resume AirPlay speakers in a paused Sendspin group without reconnecting (by @marcelveldt in #9018)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@ALERTua, @balloobbot, @marcelveldt, @mnestrud, @stvncode


# [2.11.0.dev2026121515] - 15.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121503](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121503)_

### 🐛 Bugfixes

- Play Apple Music library songs whose catalog version was replaced (by @MarvinSchenkel in #8904)
- Fix live rewind for stations with different service IDs (by @kieranhogg in #9003)
- Fix AI DJ breaks airing too often after the queue changes (by @MarvinSchenkel in #9014)
- Remove the empty Plex Connect divider label from the translation source (by @anatosun in #9015)

### 🎨 Frontend Changes

- Stop the Music Quiz setup summary values competing with the Change buttons (by @stvncode in [#3649](https://github.com/music-assistant/frontend/pull/3649))
- Remove the rank numbers from an artist's top tracks (by @stvncode in [#3648](https://github.com/music-assistant/frontend/pull/3648))
- Show the queue's sources as a compact header row instead of pills (by @stvncode in [#3640](https://github.com/music-assistant/frontend/pull/3640))
- Open the buffered queue item info on tap (by @MarvinSchenkel in [#3645](https://github.com/music-assistant/frontend/pull/3645))
- Add a noteworthy-change label for the release blog post (by @MarvinSchenkel in [#3646](https://github.com/music-assistant/frontend/pull/3646))

### 🧰 Maintenance and dependency bumps

<details>
<summary>4 changes</summary>

- Bump actions/checkout from 7.0.0 to 7.0.1 (by @dependabot[bot] in #9001)
- Show the formats a DLNA speaker supports in the logs and diagnostics (by @marcelveldt in #9005)
- Bump ya-passport-auth to 2.2.1 and drop [ma] extra across Yandex providers (by @trudenboy in #9012)
- Add a noteworthy-change label for the release blog post (by @MarvinSchenkel in #9013)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @anatosun, @kieranhogg, @marcelveldt, @stvncode, @trudenboy
