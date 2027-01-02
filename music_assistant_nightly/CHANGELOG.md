# [2.12.0.dev2027010203] - 02.01.2027

## 📦 Nightly Release

_Changes since [2.12.0.dev2027010103](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2027010103) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2027010103...2.12.0.dev2027010203)_

### 🚀 Features and enhancements

- Hide tracks from your statistics (by @dmoo500 in [#9576](https://github.com/music-assistant/server/pull/9576))
- Start an analysis worker and pair it with your server from its own page (by @marcelveldt in [#9669](https://github.com/music-assistant/server/pull/9669))
- Expose SoundCloud public playlists on artist pages (by @gegere in [#7643](https://github.com/music-assistant/server/pull/7643))
- Support word-level lyrics (by @Schnurzel700 in [#9263](https://github.com/music-assistant/server/pull/9263))
- Play an artist's top tracks in rank order (by @ryanmac8 in [#8896](https://github.com/music-assistant/server/pull/8896))
- Let AI Radio search the web through an OpenAI Compatible service (by @davidfi01 in [#9481](https://github.com/music-assistant/server/pull/9481))
- Choose radio-style transitions for smart crossfade (by @marcelveldt in [#9665](https://github.com/music-assistant/server/pull/9665))
- Keep the music going in a smart crossfade without analysis (by @marcelveldt in [#9681](https://github.com/music-assistant/server/pull/9681))
- Show Qobuz singles and EPs as such on an artist's page (by @marcelveldt in [#9697](https://github.com/music-assistant/server/pull/9697))

### 🐛 Bugfixes

- Fix sonic analysis failing for local files merged with a longer version of the song (by @MarvinSchenkel in [#9603](https://github.com/music-assistant/server/pull/9603))
- Keep the controls of a Snapcast client working after a stop or pause (by @marcelveldt in [#9667](https://github.com/music-assistant/server/pull/9667))
- Report Spotify audiobooks the account cannot play right away (by @chriguschneider in [#9673](https://github.com/music-assistant/server/pull/9673))
- Mark only the played episode of a Plex podcast as played (by @fmunkes in [#9674](https://github.com/music-assistant/server/pull/9674))
- Fix Roku players not playing any sound (by @marcelveldt in [#9675](https://github.com/music-assistant/server/pull/9675))
- Show the track on a Squeezebox display while Spotify Connect plays (by @marcelveldt in [#9680](https://github.com/music-assistant/server/pull/9680))
- Continue a series after an audiobook started from the library (by @fmunkes in [#9682](https://github.com/music-assistant/server/pull/9682))
- Keep Audiobookshelf items played that were marked during a sync (by @fmunkes in [#9689](https://github.com/music-assistant/server/pull/9689))
- Fix Home Assistant players staying unavailable after a Home Assistant restart (by @marcelveldt in [#9692](https://github.com/music-assistant/server/pull/9692))
- Fix a Tidal track that does not start after a long track (by @mmalina in [#9696](https://github.com/music-assistant/server/pull/9696))
- Fix AirPlay playback not starting while another device is still playing to the speaker (by @marcelveldt in [#9698](https://github.com/music-assistant/server/pull/9698))

### 🎨 Frontend Changes

- Hide tracks from your statistics (by @dmoo500 in [#3873](https://github.com/music-assistant/frontend/pull/3873))
- Render word-level lyrics when the player has a precise clock (by @Schnurzel700 in [#3677](https://github.com/music-assistant/frontend/pull/3677))
- Keep your place on album, track and other detail pages when you go back (by @marcelveldt in [#3894](https://github.com/music-assistant/frontend/pull/3894))
- Keep your place in Browse and other lists when you go back (by @marcelveldt in [#3893](https://github.com/music-assistant/frontend/pull/3893))
- Search finds the genres that have music (by @marcelveldt in [#3900](https://github.com/music-assistant/frontend/pull/3900))
- Search with Return after choosing a filter with the keyboard (by @marcelveldt in [#3896](https://github.com/music-assistant/frontend/pull/3896))
- Tell the page of a community plugin which player it watches (by @marcelveldt in [#3895](https://github.com/music-assistant/frontend/pull/3895))
- Stop repeating earlier changes in the release notes (by @marcelveldt in [#3892](https://github.com/music-assistant/frontend/pull/3892))

### 🧰 Maintenance and dependency bumps

<details>
<summary>18 changes</summary>

- Let an analysis provider load on a server that cannot analyse itself (by @marcelveldt in [#9659](https://github.com/music-assistant/server/pull/9659))
- Find every genre that has music in library search (by @iwismer in [#9662](https://github.com/music-assistant/server/pull/9662))
- Check the hardware for Sonic Analysis before loading its libraries (by @marcelveldt in [#9666](https://github.com/music-assistant/server/pull/9666))
- Let a Music Assistant run as an analysis worker (by @marcelveldt in [#9668](https://github.com/music-assistant/server/pull/9668))
- Let the test suite free a server once its test is over (by @marcelveldt in [#9671](https://github.com/music-assistant/server/pull/9671))
- Resolve the type hints of an API command once per method (by @marcelveldt in [#9672](https://github.com/music-assistant/server/pull/9672))
- Replace the series of an audiobook when its metadata is refreshed (by @fmunkes in [#9683](https://github.com/music-assistant/server/pull/9683))
- Use less memory when analysing a room correction measurement (by @marcelveldt in [#9686](https://github.com/music-assistant/server/pull/9686))
- Describe artist playlists as the playlists a source lists for an artist (by @marcelveldt in [#9688](https://github.com/music-assistant/server/pull/9688))
- Keep visualizers in step with the music after a skip or seek (by @marcelveldt in [#9693](https://github.com/music-assistant/server/pull/9693))
- Show quiet and loud tracks at the same level in visualizers (by @marcelveldt in [#9694](https://github.com/music-assistant/server/pull/9694))
- Show the right time on WiiM speakers after a track change (by @marcelveldt in [#9695](https://github.com/music-assistant/server/pull/9695))
- Let visualizers look ahead in a track (by @marcelveldt in [#9699](https://github.com/music-assistant/server/pull/9699))
- Let the last words of a song finish in the radio style crossfade (by @marcelveldt in [#9700](https://github.com/music-assistant/server/pull/9700))
- Name the analysis worker in the usage policy guards (by @marcelveldt in [#9701](https://github.com/music-assistant/server/pull/9701))
- Play a CUE sheet track for its own length (by @marcelveldt in [#9703](https://github.com/music-assistant/server/pull/9703))
- Keep the other sources of an audiobook or podcast when it is refreshed (by @marcelveldt in [#9705](https://github.com/music-assistant/server/pull/9705))
- Fix an analysis worker test that could fail on a thread that was still ending (by @marcelveldt in [#9707](https://github.com/music-assistant/server/pull/9707))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@MarvinSchenkel, @Schnurzel700, @chriguschneider, @davidfi01, @dmoo500, @fmunkes, @gegere, @iwismer, @marcelveldt, @mmalina, @ryanmac8


# [2.12.0.dev2027010103] - 01.01.2027

## 📦 Nightly Release

_Changes since [2.12.0.dev2026123103](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026123103) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026123103...2.12.0.dev2027010103)_

### 🚀 Features and enhancements

- Connect to Plex servers from the account's list, through Plex Relay i… (by @Breezyslasher in [#9058](https://github.com/music-assistant/server/pull/9058))
- Add listening time statistics for audiobooks and podcasts (by @fmunkes in [#9337](https://github.com/music-assistant/server/pull/9337))
- Scan the library for audio analysis faster when nothing plays (by @marcelveldt in [#9621](https://github.com/music-assistant/server/pull/9621))
- Play Dolby Atmos music from Tidal (by @marcelveldt in [#9624](https://github.com/music-assistant/server/pull/9624))
- Add Podcast feed login feature (by @OzGav in [#8894](https://github.com/music-assistant/server/pull/8894))
- Group Audible books by series across library accounts (by @ProjectProcrastinator in [#8922](https://github.com/music-assistant/server/pull/8922))
- Fill in missing descriptions and running times of Audible audiobooks (by @ProjectProcrastinator in [#8926](https://github.com/music-assistant/server/pull/8926))
- Upload a picture for an AI Radio station (by @OzGav in [#9249](https://github.com/music-assistant/server/pull/9249))
- Add listening time by weekday and hour, including radio (by @fmunkes in [#9338](https://github.com/music-assistant/server/pull/9338))
- Send scrobbler reports on track start and on stop, for now-playing updates (by @jnware in [#9577](https://github.com/music-assistant/server/pull/9577))
- Get artist biographies from Wikipedia through the provider proxy (by @marcelveldt in [#9620](https://github.com/music-assistant/server/pull/9620))
- Find LIFX lights on every local network (by @marcelveldt in [#9630](https://github.com/music-assistant/server/pull/9630))
- Let MilkDrop move along with radio, and share its data with plugins and apps (by @marcelveldt in [#9648](https://github.com/music-assistant/server/pull/9648))
- Update community providers automatically by default (by @marcelveldt in [#9649](https://github.com/music-assistant/server/pull/9649))
- Follow the real ending of a song when Smart Fades has no analysis of it yet (by @marcelveldt in [#9650](https://github.com/music-assistant/server/pull/9650))
- Let smart crossfade be chosen on every server (by @marcelveldt in [#9656](https://github.com/music-assistant/server/pull/9656))

### 🐛 Bugfixes

- Show a clear error when the Nugs.net subscription has lapsed (by @teancom in [#9564](https://github.com/music-assistant/server/pull/9564))
- Fix HLS radio playback when the primary playlist returns 404 (by @mikkelke in [#9567](https://github.com/music-assistant/server/pull/9567))
- Fix Yandex Music Connect staying silent after Yandex refuses a track (by @luismanuel001 in [#9628](https://github.com/music-assistant/server/pull/9628))
- Play long Deezer tracks to the end when the download is dropped (by @MarvinSchenkel in [#9629](https://github.com/music-assistant/server/pull/9629))
- Fix Plex audiobook resume after a chapter has played (by @luismanuel001 in [#9643](https://github.com/music-assistant/server/pull/9643))
- Fix hi-res tracks not starting on Bluesound players (by @marcelveldt in [#9644](https://github.com/music-assistant/server/pull/9644))
- Tell the apps when the grouping of a player is locked (by @marcelveldt in [#9646](https://github.com/music-assistant/server/pull/9646))

### 🎨 Frontend Changes

- Show audiobook and podcast listening time in the statistics (by @fmunkes in [#3753](https://github.com/music-assistant/frontend/pull/3753))
- Let the page of a community plugin draw along with the music (by @marcelveldt in [#3890](https://github.com/music-assistant/frontend/pull/3890))
- Show the top radio stations on the statistics page (by @fmunkes in [#3763](https://github.com/music-assistant/frontend/pull/3763))
- Show listening time instead of plays in the listening hour cards (by @fmunkes in [#3754](https://github.com/music-assistant/frontend/pull/3754))
- Upload a picture for an AI Radio show (by @OzGav in [#3726](https://github.com/music-assistant/frontend/pull/3726))
- Leave players with locked grouping out of the new group dialog (by @marcelveldt in [#3889](https://github.com/music-assistant/frontend/pull/3889))
- Say in the moved notice that updates install automatically (by @marcelveldt in [#3891](https://github.com/music-assistant/frontend/pull/3891))

### 🧰 Maintenance and dependency bumps

<details>
<summary>13 changes</summary>

- Prepare the audio for analysis in one place (by @marcelveldt in [#9618](https://github.com/music-assistant/server/pull/9618))
- Community providers get the audio of a track through the server (by @marcelveldt in [#9622](https://github.com/music-assistant/server/pull/9622))
- Let a provider choose the audio format of an item, and copy the user's own files (by @marcelveldt in [#9639](https://github.com/music-assistant/server/pull/9639))
- Play quiet multi-channel albums at their own level on the first listen (by @marcelveldt in [#9640](https://github.com/music-assistant/server/pull/9640))
- Use the new sound fingerprints for Similar Tracks after tracks are analysed again (by @marcelveldt in [#9641](https://github.com/music-assistant/server/pull/9641))
- Prepare the server for audio analysis on a second machine (by @marcelveldt in [#9642](https://github.com/music-assistant/server/pull/9642))
- Fix a stream pacing test that failed now and then (by @marcelveldt in [#9647](https://github.com/music-assistant/server/pull/9647))
- Let the server pair with an analysis worker (by @marcelveldt in [#9651](https://github.com/music-assistant/server/pull/9651))
- Show at most 100 tracks of a Tidal artist so big catalogues stay quick (by @marcelveldt in [#9652](https://github.com/music-assistant/server/pull/9652))
- Give a crossfade test more time on a busy test runner (by @marcelveldt in [#9655](https://github.com/music-assistant/server/pull/9655))
- Show the right time in the next song after seeking with crossfade on (by @marcelveldt in [#9657](https://github.com/music-assistant/server/pull/9657))
- Name the 100-track limit of an artist's track listing in the usage policy (by @marcelveldt in [#9658](https://github.com/music-assistant/server/pull/9658))
- Keep garbage collection short in long test runs (by @marcelveldt in [#9664](https://github.com/music-assistant/server/pull/9664))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@Breezyslasher, @MarvinSchenkel, @OzGav, @ProjectProcrastinator, @fmunkes, @jnware, @luismanuel001, @marcelveldt, @mikkelke, @teancom


# [2.12.0.dev2026123103] - 31.12.2026

## 📦 Nightly Release

_Changes since [2.12.0.dev2026123003](https://github.com/music-assistant/server/releases/tag/2.12.0.dev2026123003) · [See all commits](https://github.com/music-assistant/server/compare/2.12.0.dev2026123003...2.12.0.dev2026123103)_

### 🚀 Features and enhancements

- Let AI assistants sign in to the MCP server with OAuth (by @marcelveldt in [#9591](https://github.com/music-assistant/server/pull/9591))
- Add FIP Latines webradio to FIP provider (by @p0lycarpio in [#9444](https://github.com/music-assistant/server/pull/9444))
- Let an admin try pre-releases of a community provider (by @marcelveldt in [#9602](https://github.com/music-assistant/server/pull/9602))
- Let AI assistants that register themselves sign in to the MCP server (by @marcelveldt in [#9607](https://github.com/music-assistant/server/pull/9607))
- Find DLNA, Roku and Samsung speakers on every local network (by @marcelveldt in [#9608](https://github.com/music-assistant/server/pull/9608))
- One setting for the network of your players (by @marcelveldt in [#9612](https://github.com/music-assistant/server/pull/9612))
- Find Plex apps, Raumfeld and Sonos S1 on the right network (by @marcelveldt in [#9613](https://github.com/music-assistant/server/pull/9613))
- Load your own Spotify playlists faster (by @marcelveldt in [#9615](https://github.com/music-assistant/server/pull/9615))
- Fetch artwork and lyrics faster for what you open (by @marcelveldt in [#9616](https://github.com/music-assistant/server/pull/9616))
- Find missing artwork every hour in small batches (by @marcelveldt in [#9617](https://github.com/music-assistant/server/pull/9617))

### 🐛 Bugfixes

- Bandcamp: update bandcamp API library dependency to 0.4.1 (by @ALERTua in [#9511](https://github.com/music-assistant/server/pull/9511))
- Clear stale external media details on Home Assistant players (by @luismanuel001 in [#9520](https://github.com/music-assistant/server/pull/9520))
- Keep SiriusXM Xtra tracks playable after a queue refill (by @apophisnow in [#9522](https://github.com/music-assistant/server/pull/9522))
- Show genre names in the user's language in the statistics (by @stvncode in [#9532](https://github.com/music-assistant/server/pull/9532))
- Fix HiFi Rose streamers staying silent over DLNA (by @marcelveldt in [#9585](https://github.com/music-assistant/server/pull/9585))
- Replay Plex mixes from Recently Played after Plex drops them (by @bboe in [#9589](https://github.com/music-assistant/server/pull/9589))
- Exclude grouping-locked players from Universal Group member options and creation (by @klim-hh in [#9592](https://github.com/music-assistant/server/pull/9592))
- Fix missing speakers when moving music to another Sync Group (by @marcelveldt in [#9597](https://github.com/music-assistant/server/pull/9597))
- Fix the volume dropping on Samsung speakers when playback starts over AirPlay (by @marcelveldt in [#9598](https://github.com/music-assistant/server/pull/9598))
- Show the cover of a track that is played by its web address (by @marcelveldt in [#9600](https://github.com/music-assistant/server/pull/9600))
- Fix Sync Group falling apart when paused with an AirPlay speaker as leader (by @marcelveldt in [#9609](https://github.com/music-assistant/server/pull/9609))

### 🎨 Frontend Changes

- Show the Dolby Atmos mark in lists and on cards (by @marcelveldt in [#3880](https://github.com/music-assistant/frontend/pull/3880))
- Let an admin try pre-releases of a community provider (by @marcelveldt in [#3877](https://github.com/music-assistant/frontend/pull/3877))
- Show the Dolby Atmos logo in the quality details and track sources (by @marcelveldt in [#3876](https://github.com/music-assistant/frontend/pull/3876))
- Switch off Vuetify's utility classes (by @pierosavi in [#3875](https://github.com/music-assistant/frontend/pull/3875))

### 🧰 Maintenance and dependency bumps

<details>
<summary>16 changes</summary>

- Show the first track's artwork on SoundCloud playlists without their own (by @Rustam751 in [#9527](https://github.com/music-assistant/server/pull/9527))
- Stop giving Emby tracks without an album an album called "None" (by @Rustam751 in [#9528](https://github.com/music-assistant/server/pull/9528))
- Bring a speaker back into its Sync Group after it lost its connection (by @marcelveldt in [#9573](https://github.com/music-assistant/server/pull/9573))
- Announce Dolby Atmos in the stream of a passthrough track (by @marcelveldt in [#9582](https://github.com/music-assistant/server/pull/9582))
- Play a sync group over the output its leader prefers (by @marcelveldt in [#9587](https://github.com/music-assistant/server/pull/9587))
- Recognise Dolby Atmos in local files (by @marcelveldt in [#9595](https://github.com/music-assistant/server/pull/9595))
- Keep a return address as sent when the sign-in result is added to it (by @marcelveldt in [#9596](https://github.com/music-assistant/server/pull/9596))
- Correct the Sendspin README on a sync group opening its first surround item twice (by @marcelveldt in [#9599](https://github.com/music-assistant/server/pull/9599))
- Open playlists from plugins without fetching them twice (by @marcelveldt in [#9601](https://github.com/music-assistant/server/pull/9601))
- Keep a group's speakers together when a new speaker moves it to another output (by @marcelveldt in [#9604](https://github.com/music-assistant/server/pull/9604))
- Follow the Playback quality setting for Squeezelite speakers in a group (by @marcelveldt in [#9605](https://github.com/music-assistant/server/pull/9605))
- Let a provider pause and stop a player that its own player plays through (by @marcelveldt in [#9606](https://github.com/music-assistant/server/pull/9606))
- Handle an unreadable request body in the MCP sign-in like every other route (by @marcelveldt in [#9611](https://github.com/music-assistant/server/pull/9611))
- Stop unpacking compressed request bodies (by @marcelveldt in [#9614](https://github.com/music-assistant/server/pull/9614))
- Keep the stream take-over tests from failing on a busy machine (by @marcelveldt in [#9619](https://github.com/music-assistant/server/pull/9619))
- Let the mobile app sign in with a passkey over Remote Access (by @marcelveldt in [#9623](https://github.com/music-assistant/server/pull/9623))

</details>

## :bow: Thanks to our contributors

Special thanks to the following contributors who helped with this release:

@ALERTua, @Rustam751, @apophisnow, @bboe, @klim-hh, @luismanuel001, @marcelveldt, @p0lycarpio, @pierosavi, @stvncode
