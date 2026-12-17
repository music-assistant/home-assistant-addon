# [2.12.0.dev2026121703] - 17.12.2026

## 📦 Nightly Release

_Changes since [2.11.0.dev2026121614](https://github.com/music-assistant/server/releases/tag/2.11.0.dev2026121614)_

### 🚀 Features and enhancements

- Local files: look up albums in disc folders (CD1, CD2) on MusicBrainz (by @marcelveldt in #8887)
- Keep a playlist you add to an Endless Mix more than once coming back (by @marcelveldt in #9061)

### 🐛 Bugfixes

- Fix "(Unknown Album)" in Open Subsonic track titles (by @MarvinSchenkel in #9051)
- Start multipart audiobooks with many chapters faster (by @marcelveldt in #9056)
- Fix ListenBrainz scrobbler not loading when the Base URL includes the API path (by @marcelveldt in #9057)
- Clean up community providers that are now built into Music Assistant (by @marcelveldt in #9060)
- Resume multipart audiobooks faster (by @marcelveldt in #9062)

### 🎨 Frontend Changes

- Keep the music playing without asking when a playing speaker leaves its group (by @marcelveldt in [#3666](https://github.com/music-assistant/frontend/pull/3666))
- Switch to the remaining speaker at once when you take the selected one out of its group (by @marcelveldt in [#3663](https://github.com/music-assistant/frontend/pull/3663))

### 🧰 Maintenance and dependency bumps

<details>
<summary>7 changes</summary>

- Read the base image version from the Dockerfile in tests and releases (by @marcelveldt in #8910)
- Install Debian updates in the base image and never overwrite a base image version (by @marcelveldt in #8972)
- Keep songs found by their MusicBrainz recording id, as albums already are (by @marcelveldt in #9040)
- Keep a speaker that leaves a fixed group out until the group plays again (by @marcelveldt in #9050)
- Bump stages for various providers (by @MarvinSchenkel in #9052)
- Pull BuildKit from a Docker Hub mirror in image builds (by @marcelveldt in #9055)
- Look up a queue's player in one place in the queue controller (by @marcelveldt in #9063)

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @marcelveldt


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
